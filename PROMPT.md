# Build Cheese Shop: a one-file CNC CAM page

You are building **Cheese Shop**, a free, offline-capable CAM program in one HTML file. The person
picks their stock, their bits and a list of parametric operations, and gets G-code for a hobby
CNC router (GRBL, FluidNC, LinuxCNC). The toolpath library is **Python running in the browser**
(Pyodide), and the page around it is plain HTML/CSS/JS.

This spec is complete: build everything in it. Work in the order of **§9 Build order** and
finish each part (with its checks passing) before starting the next. Where the spec gives a
formula, constant or default, use it exactly; where it leaves a detail open, choose the simplest
thing that keeps the machine safe. **This program's output moves a spinning cutter through real
wood: correctness of the G-code beats everything else.**

---

## 1. Deliverable and hard rules

- One file, `cheeseshop.html`, that works by double-clicking it (file://) and from any web server.
  No build step and no npm. The only network fetches allowed are Pyodide (pin an exact version
  from `https://cdn.jsdelivr.net/pyodide/v<x.y.z>/full/pyodide.js`; the original used 0.29.5) and,
  optionally, Google Fonts (Barlow, Barlow Condensed, JetBrains Mono) with system-font fallbacks.
- The Python package `cheeseshop` lives in the page as `<script type="text/x-python"
  data-path="cheeseshop/…/x.py">` blocks. At start-up they are written into Pyodide's file system
  under `/home/pyodide/` and imported. You may `loadPackage(["numpy", "shapely"])` (both ship
  with Pyodide) for the §6 generators: numpy for heightmaps, shapely for polygon
  union/offset/difference. The core and §5 need neither, so start up without them.
- Python runs in a **Web Worker** built at run time from the page's own text (a Blob URL that
  `importScripts` Pyodide). Within 4 s the worker must post `{type:"alive"}`. If it doesn't (some
  browsers lock down workers on file://), or the Worker constructor throws, run the same host
  code on the page instead.
- Units: **units switch only the post's header (G20/G21) and number format**. Every number in
  the job, including all the defaults in this spec (which are mm), is taken in the job's units.
  That is a hazard, so make it loud: the Units help says "inches: every number, including the
  defaults, is read as inches; check each field", and an inch job always shows the warning "inch
  job: the defaults are millimetre values; check every depth and size".
- G-code conventions: absolute (G90), XY plane (G17), feed per minute (G94). **Z0 = top of the
  stock**, cutting is negative Z. X0 Y0 = the work zero chosen in the Stock step. Climb milling is
  defined for an M3 (clockwise) spindle.
- **Safety invariants** (hold for every operation; §8's self-test checks them):
  1. Never rapid (G0) into material: a rapid may only go as low as a small margin above the
     material at that spot (the stock top, or the floor already cut there). Approaches rapid to
     top + clearance (the drill ops: to their retract height above the top), then feed down.
     Hopping over a holding tab whose top is already cut flat is allowed.
  2. Every feed move has F > 0. No NaN, no Infinity, no `-0` anywhere in the output.
  3. Every op starts and ends at safe Z. Tool changes retract to safe Z first.
  4. Depth passes never take more than the op's max stepdown.
  5. Arcs (G2/G3) never sweep more than 180° in one move (avoids ambiguous arcs) and use I/J
     relative to the start point.
  6. A tool not marked centre-cutting is never plunged straight down by an `auto` entry:
     ramp or helix instead.

---

## 2. Python architecture

```text
cheeseshop/
  __init__.py      __version__
  api.py           JSON in / JSON out entry points (what the page calls)
  core/  context.py ir.py schema.py job.py paths.py
  ops/   __init__.py (registry) _common.py _contour.py _nest.py _through.py  + one module per op
  post/  __init__.py base.py grbl.py fluidnc.py linuxcnc.py
  sim/   analyze.py
```

Pipeline: **params → op.generate() → Toolpath IR → post-processor → G-code**, and IR → analysis
(preview segments, bounds, time). Ops never write G-code text.

### 2.1 IR (`core/ir.py`)
Dataclasses with a class attribute `kind`: `Rapid(x,y,z)`, `Feed(x,y,z,f)`, `Arc(x,y,z,i,j,cw,f)`
(XY arc, optional Z change = helix; i,j = centre offset from the start), `Dwell(seconds)`,
`ToolChange(number,name,diameter,first,shape,angle)` (shape = bit type, for the Sim preview),
`Spindle(rpm)` (≤0 = off), `Comment(text)`. An axis value of `None` means "unchanged".

`Toolpath` keeps `moves` and the current `x,y,z`:
- `rapid(x,y,z)` / `feed(x,y,z,f)` resolve `None` axes from the current position and **skip a
  move that goes nowhere**. `feed` raises if f ≤ 0.
- Vertical-rapid merging: a vertical rapid that comes straight after another vertical rapid at
  the same XY replaces it (up-then-up becomes one move, up-then-back-down-to-the-start vanishes).
- `arc(x,y,i,j,cw,f,z=None)`, `dwell`, `comment`, `tool_change`, `spindle`, `extend(other)`
  (appends and tracks position), `to_list()`.

### 2.2 Context (`core/context.py`)
`Tool(number, name, diameter, rpm, center_cut=True, kind="flat"|"ball"|"vbit"|"drill",
angle=0 (V included angle), feed=1000, plunge=300)` with `.radius`.
`Ctx(tool, units, safe_z, clearance, top=0.0, direction="climb", warnings=[], prev=[], notes=[])`
with `warn(msg)` (deduplicated) and `note(msg)`. `prev` lists the areas earlier steps cut:
`{"step", "name", "box": (x0,y0,x1,y1)}`, widened by their tool radius.

### 2.3 Parameter schema (`core/schema.py`)
Each op declares `PARAMS = {key: spec}`. A spec has `type`, `label`, `default`, optional `min`,
`max`, `help`, `options` (choice), `accept` (file), `when` and `stock`.
- Types: numeric `length feed rpm number percent angle time` (floats), `int`, `bool`, `choice`,
  `points` ("x,y; x,y" or newline separated, or a list of pairs), `text`, `longtext`, `file`
  (`{name, text, shapes?}`), `image` (`{name, w, h, data}`: base64 of 8-bit grey, row 0 at the top).
- `validate(schema, raw)` fills missing or "" from the default, coerces types, enforces min/max,
  and raises `ParamError` with the label ("Depth must be at least 0.001").
- `when: {other_key: [values…]}`: the field only shows while every named field has one of those
  values (the UI's job; validation still fills defaults).
- `stock: True` marks an op's own stock-thickness field. The job overrides it with the Stock
  thickness when that is set.

### 2.4 Op registry (`ops/__init__.py`)
Any module in `ops/` not starting with `_` and having `META`, `PARAMS` and `generate(p, ctx) ->
Toolpath` is an op. `META = {id, name, category, description}`. Optional module attributes:
`THICKNESS = "<param key>"` (filled from the stock thickness) and `USES_PREV = True` (re-run when
the steps above change). On discovery every op gets **injected** at the front of its PARAMS:
- `place` (choice "Origin": `as set, centre, bottom-left, bottom-right, top-left, top-right,
  bottom-centre, top-centre, left-centre, right-centre`; default "as set"), `place_x`, `place_y`
  (length, shown when place ≠ "as set"). Meaning: move the finished toolpath so that point of its
  cut outline (cutting-move extent widened by the tool radius) lands on (Place X, Place Y).
- Only fields whose **key** is `feed` or `plunge` (and of type feed) become default 0, min 0,
  flagged `tool_feed`, with help "0 = the tool's". At build time a flagged field left at 0 takes
  the tool's plunge if its label contains "plunge" (e.g. Drill holes' `feed` is labelled "Plunge
  feed"), else the tool's feed. Other feed fields (`rbFeed`, `fFeed`…) keep their own defaults.
  So the feed/plunge numbers given per op in §5/§6 are only the original's typical values. In
  the app those two fields start at 0 = the tool's.

Shared param blocks (`ops/_common.py`):
`depth(d)` → `depth` (length, d, min .001) + `stepdown` ("Max stepdown", 1.5, min .01);
`feeds(f,pl)`; `stepover(d,max)` → percent of tool Ø, min 5; `DIRECTION` → choice `auto|climb|
conventional` (auto = the job's); `RAMP` → `ramp_angle` 3° (0–30); `FINISH` → `finish` allowance 0
("roughs this far from the wall, then one light wall pass"); `entry(*opts)` → choice
`auto,…opts` ("auto = plunge only if the tool is center-cutting").
`climb(p,ctx)` resolves auto. `pick_entry(p,ctx,prefer,safe)`: auto → prefer, unless prefer is
plunge and the tool can't plunge (then safe); warn when "plunge" is forced on a non-centre-cutting
tool. Each op's (prefer, safe): pocket.rect (ramp, ramp), profile.rect (ramp, ramp),
pocket.circle and counterbore (helix, helix), slot.line (plunge, ramp), path.arc (plunge, ramp).
**Ramps and helixes run at the cutting feed**; straight plunges at the plunge feed.

Through-stock block (`ops/_through.py`), on the drilling ops (drill points, drill grid, bolt circle,
grill: they share the drill fields) and the rectangle profile: `through` (bool "Through stock") and
`breakthrough` (0.5, shown when through). The op's depth field shows only while through is off.
When through is on, the job sets depth = stock thickness + breakthrough, errors if no stock
thickness is set, and notes "through stock: D deep (B past the bottom)".

### 2.5 Job model and `build(job)` (`core/job.py`)
Job JSON:
```json
{"name": "Untitled job", "units": "mm", "post": "grbl", "direction": "climb",
 "safe_z": 5, "clearance": 1, "spinup": 2, "rapid_rate": 3000,
 "stock_w": 0, "stock_d": 0, "stock_t": 0, "zero": "front-left",
 "tools": {"1": {"name": "1/4 flat end mill", "diameter": 6.35, "rpm": 18000, "center_cut": true,
                 "type": "flat", "angle": 0, "feed": 1000, "plunge": 300}},
 "steps": [{"op": "pocket.rect", "tool": 1, "enabled": true, "params": {}}]}
```
`build` returns `(Toolpath, warnings)` or raises `JobError("step 2 (Rectangular pocket): …")`:
1. Validate the tools: type in flat/ball/vbit/drill, diameter > 0, rpm > 0, tool feed and plunge
   > 0, and a V-bit needs 0 < angle < 180. Validate the job: clearance > 0 and safe Z ≥
   clearance. No tools: "the job has no tools". No enabled steps: "add an operation to generate
   G-code".
2. Rapid to safe Z. Then for each enabled step: look up the op and tool, then validate the params.
   Fill tool feeds for 0 fields, the stock thickness into `THICKNESS`, and the through-stock depth.
3. On a tool change: spindle off (if one was running), safe Z, `ToolChange(first=…)`, spindle on
   at the tool's rpm, dwell `spinup` s.
4. `Comment("n: Op name with Tn")`, generate with a fresh `Ctx(prev=areas so far)`, apply Origin
   placement, retract to safe Z.
5. **Cache** each generated step in a dict (max 48 entries, FIFO). The key is the hash of the JSON
   of [op id, params, tool fields, safe_z, clearance, direction, and `areas` only if the op has
   USES_PREV]. An edit to one step regenerates only that step.
6. **Bit check**: warn "`label`: Tn is a V-bit; this operation expects a flat end mill" when the
   tool type isn't allowed. Allowed types: V-carve, Scroll frame, V-bit mitre box: vbit. V-carve
   inlay: vbit/flat. Image relief: flat/ball/vbit. Dome, Landscape stand, Electric guitar:
   flat/ball. Bezel, Ruler, Test pattern: any. Arc, Slot: flat/ball/vbit. Drill ops: flat/drill.
   Everything else: flat.
7. **Overlap check**: rasterise each step's cutting moves (tool-centre lines below top − 0.05)
   into 2 mm cells.
   If two steps of *different* ops share > 20 cells and > 2 % of the smaller one's cells, or ≥ 3
   cells and ≥ 50 % of it, warn "`label` cuts where `other label` already cut (about N mm²): check
   the positions if that isn't meant".
8. After the last step: spindle off. **Work zero**: unless zero is front-left, shift every XY by
   the zero point on the stock (centre / back-left / front-right / back-right; this needs stock
   W and D, otherwise error "work zero 'centre' needs the stock width and depth"). Op coordinates
   are always measured from the stock's front-left corner; the zero only moves the G-code.
9. Attach `tp.notes` (the steps' notes, prefixed with the step number) and `tp.spans` (for each step,
   its cache key and move range), so the post and the analysis can cache per step too.

### 2.6 Post-processors (`post/`)
`Post(units, safe_z)`: numbers with 3 decimals (mm) or 4 (in), trailing zeros stripped, never
"-0". Comments in parentheses, with any ( ) inside the text turned into [ ].
- Header: `(title)`, `(post: Label, units: mm)`, `G90 G94 G17`, `G21` or `G20`.
- Moves: modal suppression. Only changed axes are written. A move with no changed axis is
  dropped. F is written only when it changes. Arcs always write X Y (and Z if it changed), I J.
- Every line that moves writes its G0/G1/G2/G3 word (no modal G-word suppression).
- First tool: `(Load tool T1 name D6.35)`. Later tools: `M5`, `G0 Z<safe>`, `(Change to T2 …, then
  resume)`, `M0`, and forget the known Z (the operator may touch off). An extra M5 next to the
  job's own spindle-off is harmless; don't bother removing it.
- Spindle `M3 S<rpm>` / `M5`. Dwell `G4 P<s>`. Footer `M5`, `G0 Z<safe>`, program end.
- Dialects: **grbl** (GRBL 1.1, M2), **fluidnc** (same), **fluidnc_m6** (every tool change,
  the first included, = comment + `Tn M6`, no M0), **linuxcnc** (`%` first and last, `G40 G49
  G80` after the header, every tool = comment + `Tn M6` + `G43 Hn`, no M0, `M30`).
- With a cache and `tp.spans`, emit each step from a fresh modal state and keep its text, so an
  unchanged step's G-code is reused.

### 2.7 Analysis (`sim/analyze.py`)
Walk the IR from an unknown start position. Moves before X, Y and Z are all known are skipped.
Arcs become points every 6°, with Z interpolated. Output:
`segments: [{k: "r"|"f", t: [tool Ø, type, angle], p: [x,y,z,x,y,z,…]}]` (a new segment
whenever the kind or tool changes; points rounded to 4 dp), `bounds` (all moves), `cut_bounds`
(all feed moves, so it includes the short feed from the clearance plane to the top; that's
fine), `time_s` = (3-D feed distance / F + 3-D rapid distance / rapid_rate) · 60 + dwells,
`feed_distance`. Cache per step like the post.

### 2.8 API (`api.py`)
- `list_ops_json()` → `{version, ops: [{…META, params}], posts: [{name, label}]}`, with ops
  sorted by category then id.
- `run_job_json(job_json, post)`: if the input equals the last call's, return the last answer.
  Otherwise build, post and analyse, and add the **stock warnings** below. Return
  `{ok, gcode, lines, warnings, notes, segments, bounds, cut_bounds, time_s, feed_distance}` or
  `{ok:false, error}`.
- **Stock warnings** (silent while the size or thickness isn't set). The stock rectangle in machine
  coordinates is (−zx, −zy, W−zx, D−zy). Warn "cuts run up to N mm off the W x D stock (X a to
  b, Y c to d): check the positions or the stock size" when the cut_bounds pass it by more than
  (largest tool radius + 1.5 mm); outlines and facing run a radius plus 1 mm past an edge on
  purpose. Warn "cuts reach Z−z, N mm below the T mm stock: into the spoilboard" when the deepest
  feed is more than T + 2 below the top.
- `selftest_op_json(op_id)` for §8 (the checker itself lives in `sim/check.py`).

---

## 3. Shared toolpath helpers (`core/paths.py`, `ops/_contour.py`, `ops/_nest.py`)

- `z_levels(top, depth, stepdown)`: n = ceil(depth/stepdown) **equal** passes ending exactly at
  top − depth. depth ≤ 0 → ParamError.
- `approach(tp, ctx, x, y, plunge)`: safe Z → over XY → top + clearance (rapid) → feed to top.
- `ramp_entry(tp, a, b, z_from, z_to, angle, feed, plunge)`: zig-zag between a and b, dropping
  L·tan(angle) per traverse, and end back at a. With angle 0 or no length, plunge (warn "no room to
  ramp; plunging (needs a center-cutting end mill)" when a ramp was wanted).
- `relocate(tp, ctx, x, y, floor, plunge)`: move over a floor already cut to `floor`: up 0.5 above
  it (no higher than the clearance plane), rapid across, then feed back down. Pockets use it to
  return to their entry point between levels instead of feeding through cleared air.
- `rect_corners(x0,y0,x1,y1, ccw)`: closed corner list (ccw: BL→BR→TR→TL→BL; else BL→TL→TR→BR).
- `full_circle` = two half arcs starting at (cx+r, cy), optional helix Z. `arc_by_angle(cx,cy,r,
  a0, sweep, f, z_end)`: pieces of ≤ 180°, + = CCW, with Z evenly descending when z_end is given.
  `helix_down(cx,cy,rh,z_from,z_to,angle,cw,f)`: pitch = 2π·rh·tan(max(angle, 0.5°)), whole
  turns down, then one flat turn.
- `engrave_segments(tp, ctx, segs, depth, stepdown, feed, plunge)`: for each line, go to its start,
  rapid to the clearance plane, feed to the top, then for each level plunge and cut, alternating
  direction. Lift to the clearance plane between lines.
- Closed shapes (`_contour.py`, chords ≤ 0.6 mm): `circle`, `ellipse(cx,cy,a,b,off)` (a normal
  offset, so it is the tool-centre path), `rrect(x0,y0,x1,y1,rc)`. `Loop(pts)` walks a closed
  polyline by arc length.
- `cut_loop(tp, ctx, pts, depth, stepdown, feed, plunge, ramp=4°, tabs=0, tab_w, tab_h,
  floor=0, feed_in=False)`: cuts a closed tool-centre path from a surface already at `floor` below
  the top. It rapids to floor + clearance, then feeds to the floor; with `feed_in` (the floor was
  cut by another step or job, which may have been skipped) it rapids only to top + clearance and
  comes down to the floor at the plunge feed.
  Each level ramps down over the first rl = min(L/3, step/tan(ramp)) of the loop (which also
  clears the last level's wedge), then runs the rest of the lap. Tabs are spread evenly over L − rl,
  each (tab_w + tool Ø) long on the path. On levels below the tab top, feed up onto the tab, and
  once the tab top has been cut flat, hop over it with a rapid. End by re-running the ramp
  stretch flat.
- `ring_pocket(tp, ctx, path_at(d), r_in, r_out, depth, stepdown, step, …)`: clears the band
  between two offsets of a shape. On each level: a helical drop round the inner ring, a flat lap,
  then rings outward at most `step` apart.
- `peck(tp, ctx, pts, depth, peck, plunge, retract=1)`.
- `nest(panels, sheetW, sheetH, margin, gap, kerf)` (**MaxRects**, best short-side fit,
  quarter turns allowed, biggest first). Each panel takes its size + 2·kerf + gap. Split the
  free rectangles each placement overlaps and drop any contained in another. Raise "the panels
  don't all fit on the W x H sheet (no room for the X panel, a x b): use a bigger sheet or cut
  fewer panels per job". Then `travel_order` (nearest panel first from the origin).
- `reverse_loops(tp, plunge, top)`: run every closed lap the other way (climb ↔ conventional),
  for generators that only cut one way. A *lap* is a run of rapids/feeds that leaves a point and
  comes back to the same X, Y and Z without rising above the stock top (hops over tabs stay below
  it). Open paths (spirals, rasters) are left alone. Reversed, a rapid that would now go *down*
  (stepping off a tab) becomes a plunge feed.
- Nesting margins: the usable sheet is margin…size − margin. Each panel's slot is its size + 2·kerf
  + gap, and the trailing gap may hang past the usable edge (the free area starts as size − 2·margin
  + gap).

---

## 4. The page (HTML/CSS/JS)

### 4.1 Look
Black and gold. Tokens:
`--bg #050505; --panel #0b0b0b; --field #111; --line rgba(214,170,74,.22); --line-strong
rgba(214,170,74,.5); --gold #d9ab4a; --gold-hi #f6e08a; --gold-lo #9c7224; --gold-grad
linear-gradient(135deg,#f6e08a,#d9ab4a 38%,#f1d27a 62%,#9c7224); --run #2ecc8f; --stop #e5484d;
--text #e4e4e4; --muted #8c8c8c`. UI font Barlow 15 px, labels Barlow Condensed (uppercase section
heads in gold), numbers and G-code JetBrains Mono. A 🧀 emoji favicon (SVG data URI). Icons are
small inline SVG strokes (24×24 viewBox, 1.8 stroke, round caps), one per op.

### 4.2 Layout
A header bar: "Cheese Shop" in the gold gradient, icon buttons New / Import (.json) / Export
(.json), and a status dot + text on the right (gold pulsing "Loading Python" → green "Ready",
"Working…" while a run is in flight, red "Python failed to load").
Main grid (container queries on the shell):
- ≥ 900 px: a 400 px Job pane on the left, Preview (3fr) over G-code (2fr) on the right.
- 600–899 px: a 76 px icon rail (Job / Preview / G-code) + one pane.
- < 600 px: bottom tab bar + one pane. Respect safe-area insets.

### 4.3 Job pane: a three-step flow
A row of four tab buttons: **1 Stock**, **2 Tools N**, **3 Operations N**, and a small gear button
(no label, tooltip "Machine: …"). A job with no steps opens on Stock, one with steps on
Operations. New job (after a "Start a new job? The current job is replaced." confirm; only step
deletion goes without one) → Stock. An imported job uses the same rule.

**1 Stock** (the first thing the user does): a one-line explanation ("The block you are cutting.
Its size places the work zero, draws the stock in the preview and warns when a cut runs off it;
its thickness fills every operation that asks for one."), Job name, Width (X), Depth (Y),
Thickness (0 = not set), Work zero (segmented: Front-left, Centre, Back-left, Front-right,
Back-right), "Z0 = the top of the stock.", and a gold **Next: tools →** button.

**2 Tools**: one row per tool: `T#`, name, Ø, rpm, a centre-cutting toggle ("can plunge"), and
delete (refused with a message if a step uses it). A second row: type (Flat / Ball / V-bit / Drill),
the V angle (only for V-bit), F and Fz (used by ops whose feed is 0). "Add tool" (next number, 3.175
mm flat). **Next: operations →**.

**3 Operations**: a 3-column grid of op buttons (icon + name, description as tooltip). If the stock
size isn't set, show a hint line with a small **Stock** button. Then the steps, each a
collapsible card. Header: number, op icon, name, a tool picker (T1 T2…), and buttons: skip/include
(eye), up, down, duplicate, reset to defaults, delete ✕. **The ✕ deletes the step immediately,
with no confirmation dialog.** Clicking the header toggles the body. A newly added step opens,
and others close. The body is the op's fields in a 3-column grid, rendered from the schema:
- numbers: `<input type=number step=any|1 min max inputmode=decimal>`, with a muted unit after the
  label (mm or in, mm/min or in/min, rpm, %, °, s);
- bool: an On/Off segmented pair; choice: segmented buttons, or a `<select>` when there are more
  than 8 options; points/longtext: a textarea; text: an input;
- file/image: a Load button + name/size info + remove ✕. A file is stored as `{name, text}`; an SVG
  file is also parsed **on the page** into shapes (`shapes`), since a worker has no DOMParser. An
  image is drawn onto white, scaled to at most 600 px on its longer side, turned into
  luminance (0.2126 R + 0.7152 G + 0.0722 B) and stored as base64 grey.
- fields whose `when` isn't met are hidden. Re-render when a select changes.
- `stock: true` fields show the Stock thickness when it is set, labelled "(Stock)", and editing
  them edits the job's stock thickness.
- Labels that don't fit are cut off with "…"; the full label and the help text are in the
  field's tooltip.
- An imported SVG's `shapes` = `{paths: [{pts: [[x,y],…], closed: bool}], groove: bool}` in mm,
  Y up. `groove` is true when the art is all strokes (no fills), for V-carve's "auto". Use the
  same structure for DXF files, parsed in Python.

Editing: focusing a field selects its text. Clearing it and leaving restores the old value; Esc
restores it; Enter commits. **Per-op memory**: the last params and tool used for each op are kept
in localStorage (`cheeseshop.opmem.v1`, without file/image fields), and a new step starts from
them. Reset to defaults clears them.

**Machine (gear)**: post (segmented GRBL / FluidNC / FluidNC M6 / LinuxCNC), Units (mm / in), Cut
direction (Climb / Conventional, with the tooltip "Climb: better finish, needs a rigid machine
with no backlash. Conventional: safer on belt-driven or loose machines."), Safe Z, Clearance
("above stock top"), Rapid ("for time estimates").

### 4.4 Running
Every edit saves the job to localStorage (`cheeseshop.job.v1`; if that fails, show "This job is
too big for the browser to keep (or storage is off): use Export to save it"). It then schedules a
run after max(200 ms, 1.5 × the last run time) capped at 1500 ms. Only one run is in flight at a
time: an edit during a run is queued, and only the newest result is shown. A result that is
already stale (a newer run is queued) is dropped. The worker returns
segment points as **Float32Array**s, transferred rather than copied.

### 4.5 Output
- Messages under the preview: notes (muted), warnings (gold), error (red, and the canvas is
  dimmed). Stats: Lines, Cycle time (~3m 20s), X / Y / Z cut ranges.
- G-code pane: copy (clipboard, or select the text as a fallback) and a gold **.nc** download
  named from the job. Downloads (the .nc and job export) save into one folder the user picks on the
  first save, remembered in IndexedDB (File System Access `showDirectoryPicker`, re-asking permission
  once a session if needed); browsers without it fall back to a normal download. It shows the first 6000 lines ("(… N more lines in the download)").
  Comments are greyed and `M0` lines gold.
- Preview canvas (HiDPI). Modes **Top / Side / Sim**, zoom −, +, Fit (also on double-click), wheel
  zoom at the cursor, drag to pan, pinch zoom. Auto-fit until the user moves the view. Draw: a
  faint grid at a "nice" step labelled bottom-left; origin axes X/Y (or X/Z in Side); the
  **stock** as a dashed gold rectangle with a faint fill and a label "stock 200 × 100 × 19" (Top),
  or its thickness band 0…−T (Side). Fit includes the stock. Rapids are drawn dashed and dim,
  as one path. Feeds use 8 depth bands, deeper = brighter gold, one path per band. A
  feed with no XY movement that goes from at or above the top to below it draws a small circle
  (a drilled hole). The entry feed from the clearance plane down to the top doesn't.
- **Sim** mode: a heightmap over the cut bounds (+ the largest tool radius + 2 mm), cell =
  max(0.08 mm, span/700). Stamp every feed sample (every 0.8 cell) with its tool's shape: flat
  0, ball R − √(R² − r²), V r / tan(angle/2). Shade it with a top-left light and darker for
  depth, in wood tones (214, 170, 106). Mark in red every rapid whose **tool-centre point**
  passes more than 0.05 mm below the surface already cut there ("N rapid gouges (red)"). Caption: "simulated cut · deepest D mm".

### 4.6 G-code scanner (JavaScript, `GScan.scan(text, opts)`)
A **Scan** button in the header swaps the Job pane for a scanner of G-code from any CAM; Preview
and G-code show the corrected file. It is plain JavaScript loaded into the same worker as the
engines (it works before Pyodide loads), and the same page built with `SCAN_ONLY = true` (no
Python, no other engines) is a standalone "G-code Scanner". Both open with **no file loaded**;
the example file is loaded only when the person asks for it.
- **Read**: a modal interpreter in mm with Z from the stock top (a "Z0 on spoilboard" file is
  shifted by the stock thickness): comments `( )` / `;` (nested, unclosed and stray parentheses
  flagged), words, G20/21, G90/91, G90.1/91.1, G17/18/19 arcs (IJK or R, helical, P turns),
  G93/94, F, S, T, M3/4/5, M6, G4, G92/G92.1, G10 L20, G28/G30, G53, G54-59, probes, and the
  drilling cycles G73/81/82/83/85/89 with G98/G99 (G91 forms too). Unknown positions stay unknown
  (start, after G28/G53, after a tool change, which may re-zero Z).
- **Cut maps** in 1 mm cells: the deepest Z of the bit centre (for depth per pass) and of the whole
  bit, stamped with its shape at 0.9 R (for "is this rapid in air"). A rapid below Z0 is an error
  only where the bit-footprint map hasn't been cut below it.
- **Checks** (id, severity, fix, fix on by default): rapids through the stock (error; lift to safe
  Z, move, rapid to clearance, plunge at the plunge feed), rapid plunges (error; rapid to clearance
  then feed), XY moves with Z unknown (warn; lift first), rapids < 0.5 mm over uncut stock (warn;
  lift to clearance), travel below safe Z (note; off), cutting with the spindle off / S0 (error;
  M3 S + G4), no spin-up pause after M3 (warn; G4 P), M4 (warn; M3), rpm out of range (warn; off),
  feed moves before any F (error; add one), plunging > 1.25 × the plunge advice (warn; slower F),
  feeds over the top feed (note; off), G1 in the air and straight G1 retracts (notes; rapid, off),
  arcs whose end radius differs (GRBL's rule: > 0.005 mm and > 0.5 mm or 0.1 %; error; move the
  centre to the nearest point on the bisector), R arcs too short for their chord (error; R = half
  chord), full circles with R (error), drilling cycles on GRBL/FluidNC (error; written out as moves,
  pecks from the R plane), M6 on GRBL (error) or FluidNC without M6 (warn) → M5, lift, comment,
  M0, tool change / pause / program end with the bit low (warn; lift), no M2/M30 (note; M5, lift,
  M30), unknown G/M codes (error; remove the harmless ones: G64, G61.1, G15, G97, G98/99, G43 + H,
  M7, M48-53), G41/42 (error, no fix), letters O/H/D/Q/E… (error; remove), A/B/C (warn), malformed
  lines (error), broken comments (error; repair), non-ASCII (error on GRBL/FluidNC, naming the
  real-time command each UTF-8 byte would trigger: 0x84 safety door, 0x85 jog cancel, 0x90-0x9D
  overrides, 0x9E spindle stop, 0xA0/A1 coolant; replace with ASCII), no G20/21 (warn; G21 unless
  the sizes look like inches), no G90 (warn), wrong-looking units, cuts into the spoilboard, nothing
  below Z0, G92 (warn; G92.1 at the end, off), G28 with positions, G53, work offsets, G4 P > 60.
- **Writing the copy**: edits are queued per line (insert before/after, replace, change words, new
  feed) and the writer keeps the original's modal state around them: it tracks the motion mode,
  G90/91 and F of what it has written and puts back G1/G2/G91/F on the next original line that
  relied on them. Inserted lines use the file's units, offsets and distance mode. The copy is read
  again: the counts left after the fixes, and the preview, come from it. A warning or error that
  appears only in the copy (made by a fix; there should be none) is listed too, marked "after the
  fixes" with no Fix toggle; notes that appear only in the copy (about the fixes' own moves) are
  not listed.
- **Feeds and speeds** per tool (diameter, flutes, type, angle from your settings, then the file's
  comments: Fusion `D=6.35 … TAPER=45deg`, `Ø`, `D6.35`, `1/4"`, `6 mm`; then the job's tools,
  then 6.35 flat 2-flute). Chip-load ranges in inch/tooth at 1/8, 1/4, 3/8, 1/2": softwood .003-.005,
  .009-.011, .015-.018, .019-.021; hardwood .002-.004, .008-.010, .013-.015, .016-.018; plywood
  .003-.006, .010-.012, .015-.017, .019-.021; MDF .004-.007, .013-.016, .020-.023, .024-.027;
  acrylic .002-.004, .006-.008, .008-.010, .010-.012; HDPE .003-.006, .007-.010, .010-.012,
  .012-.016; aluminium .0005-.001, .001-.002, .002-.003, .003-.004 (smaller bits scale linearly).
  V-bits and balls use the diameter they cut with at their depth. Advice: feed = rpm × flutes ×
  low end; over the top feed → lower rpm (within the spindle range); plunge = feed × .33 (hardwood,
  acrylic .25, aluminium .2), at most top feed / 3; depth per pass for flat bits 1.0/0.5/0.75/1.0/
  0.5/0.75/0.2 × D (halved under 3 mm). The file's time-weighted median cutting feed and most-used
  rpm (if the tool never cuts sideways, the last S in effect while it ran) give its chip load: < half the low end "rubbing", < low "light", ≤ 1.15 × high "good", else
  "heavy". A bit with no sideways cutting feed, only plunges (a drill, or Cheese Shop's own drill
  ops), is judged on its time-weighted median **plunge** feed against **half** the chip-load range
  (drilling takes about half the side-cutting chip); its advised feed and plunge are both rpm ×
  flutes × that halved low end, at most top feed / 3, and its card notes "This bit only plunges:
  its chip load is worked out from the plunge feed (half the side-cutting chip suits drilling)."
  in place of the fast-plunge note. **Apply** rewrites S and scales every cutting feed of that tool by one factor (so slower
  finishing passes stay slower), capped by the top feed.
- **UI**: Load G-code (or drop a file anywhere on the page) and the file's name and line count
  ("no file loaded" before one). With no file: an **Example** button (tooltip "Load an example
  file with the usual mistakes, to see what the scanner does") and, where the results go, "Load a
  G-code file, or drop one anywhere on the page. It is read in this browser and never uploaded.
  No file at hand? **Example** loads one with the usual mistakes." Once a file is loaded, Example
  gives way to a **clear (×)** button ("Clear: unload this file") that empties the scanner: no
  file, the per-file tool edits forgotten, Preview and G-code blank. Then a summary (errors · warnings, what is left after
  the fixes, Save the fixed file `name-fixed.nc`, Copy); the problems with their line numbers (click:
  the G-code pane jumps to that line of the copy and flashes it), each with a Fix/Fixed toggle; the
  tool cards (editable size, flutes, type; file vs suggested rpm, feed, plunge, chip load; Apply);
  "Machine and stock": controller, Z0 on stock top / spoilboard, spindle by G-code / by hand, stock
  thickness, safe Z, clearance, top feed, spindle min/max, spin-up. Settings are kept in
  localStorage (`cheeseshop.scan.v1`). Changed lines are highlighted in the G-code pane.

---

## 5. Operations: the standard library

Positions are on the stock (front-left = 0,0). Defaults are mm. Fields not given a default here
default to 0 (positions) or, for blocks named in §2.4, to that block's default (stepdown 1.5,
ramp 3°, finish 0, entry auto, direction auto). An engraving op's stepdown defaults to its depth.
The feed/plunge pairs listed are typical values (in the app they start at 0 = the tool's). The
`place` fields are added by the registry.

**facing.zigzag** (Facing): x 0, y 0, width 100, length 60, depth 0.5, stepdown 1.5, pattern
zigzag|one-way, direction, stepover 60 %, feeds 1500/400. Rows from y to y + length, n =
ceil(L/s)+1 evenly spaced. X runs from x − r − 1 to x + w + r + 1 (starts and ends off the stock).
Zigzag cuts both ways. One-way cuts every row the same way (climb = −X, since the rows step +Y)
and lifts to the clearance plane to return.

**pocket.rect** (Rectangular pocket): x, y, width 60, length 40, depth 5, stepdown 1.5, pattern
offset|spiral|zigzag, stepover 45 % (max 70), feeds 1000/300, direction, entry auto|plunge|ramp|
helix, ramp_angle 3, finish 0. The tool-centre wall rect is inset by r. The roughing rect is inset
by finish more. Loops are k·s in from it, for k = 0, 1, … while the loop still exists (the
innermost may collapse to a line or a point); cut innermost first. The entry segment a→b runs along
the long-axis centre line of the innermost loop. It is cut at full depth on every level, which
also clears the middle the loops can't reach. Zigzag uses the same a→b for its entry. Between
levels, `relocate` back to the entry point over the cleared floor. Entry auto = ramp. Helix uses rh = min(r/2, half the roughing
size) and falls back to ramp ("no room for a helix") when rh < 0.1r. Offset: closed loops,
CCW when climbing. Spiral: each loop except the last left open, running on to the next. Zigzag:
rows then one wall loop. With finish > 0, after all roughing: go down the levels again from the
top, one wall lap per level. Errors:
"pocket is smaller than the D tool", "finish allowance is too big for this pocket".

**pocket.circle** (Circular pocket / bore): cx, cy, diameter 20, depth 5, pattern rings|spiral,
stepover 40 %, feeds 800/300, direction, entry auto|plunge|helix, ramp 3, finish. Rw = D/2 − r
(error if negative), R = Rw − finish. Climb inside a hole is CCW (G3). Entry auto = helix at r0 =
min(R, r/2). When R < 0.25·r (a hole within half a radius of the tool size), a helix would need
dozens of turns per level, so plunge straight down instead. Do this only if the tool can
centre-cut; otherwise helix anyway and warn "hole is close to tool size: slow helix". Between
levels, `relocate` back to (cx + r0, cy). Rings: circles stepping s out. **Spiral**: one
continuous path of half-turn arcs. A half turn from rc (+X side) to rn (−X side) is an exact
semicircle centred (rc − rn)/2 from the hole centre, with rn = rc + s/2. Finish with a true circle
at R. With finish > 0, after all levels: one lap at Rw per level, top down.

**profile.rect** (Rectangle profile): x, y, width 80, length 50, side outside|inside|on, depth 6,
feeds 1000/300, direction, entry auto|plunge|ramp, ramp_angle 5, finish, tabs_per_side 0 (0–10),
tab_width 8, tab_height 2, + the through-stock block. Offset = ±r (outside +, inside −, on 0).
Outside climb runs CW, inside climb CCW; "on" runs CW for climb, CCW for conventional. Ramp along
the first edge, and on tabbed levels stop the ramp at the first tab's start. Tabs are centred at
E·(i+1)/(n+1) on each edge of the path being cut (so the rough and finish laps each place their
own), each (tab_width/2 + r) half-long (merge any that overlap). Tab top = bottom + tab_height,
where bottom = top − depth (with through-stock, depth includes the breakthrough). On levels
below the tab top: feed to the tab start at depth, feed up (plunge feed) to the tab top, cross,
then feed back down with the plunge feed. That is a single stepdown into wood the level above
left, the same as a plunge entry. With finish: rough at offset ± finish, then a finish lap with
tabs. "tab height is not less than depth; tabs ignored".

**slot.line** (Straight slot): x0,y0 → x1,y1 (0,0 → 50,0), depth 3, feeds 800/250, entry
auto|plunge|ramp (auto: plunge if it can, else ramp), ramp 3. Go back and forth, one level per
traverse. A zero-length slot is a plunge at the start (ramp needs length: warn and plunge).

**path.arc** (Arc / circle groove): cx, cy 50,50, diameter 40 (of the tool centre), start 0,
sweep 90 (−360…360), depth 2, feeds 800/250, entry. A sweep of 0 cuts nothing. A ramp entry
descends along the whole arc: there is no ramp angle; the slope is stepdown / arc length. For a
partial arc, ramp there and come back flat, then ramp again from that end. A full ring ramps
one lap down, then does one flat lap.

**drill.points** (Drill holes): points "10,10; 50,10; 90,10", through-stock block, "Total depth"
10, peck 0 (0 = none), retract 2 (above the top), dwell 0, feed 150 (plunge feed), travel between
holes "safe Z" | "retract height" (quicker, "only if no clamps or screws stand above the work"),
order "shortest path" (default: nearest neighbour from the hole nearest the origin, then 2-opt)
| "as listed". Pecks rapid back to the retract height, then down to 0.5 above the last depth.
Plain G0/G1, no canned cycles, so it runs on GRBL.

**drill.grid** (Drill grid): area corner x,y, width 100, length 100, spacing_x 20, spacing_y 20,
margin 10, align centred|from corner, the drill fields, route rows|columns|shortest path
(serpentine rows or columns). Error "the margins are larger than the area".

**drill.boltcircle** (Bolt circle): cx, cy 50,50, circle Ø 60, count 6, start 0, span 360. A full
circle has n gaps, an arc has n − 1 gaps with both ends drilled.

**drill.grill** (Grill / vent holes): cx, cy 50,50, outline circle|ellipse|rectangle, width 60 (the circle's
Ø), length 40, pitch 6 (centre to centre), layout rings|sunflower|hex|square, hole Ø 3 (keeps
hole edges inside), drill fields. Semi-axes a, b = size/2 − hole/2.
- Rings: n = floor(min(a,b)/s). Rings are evenly spaced d = min/n ≥ s from the outline in to the
  centre. Each ring's holes are evenly spaced by arc length with every chord ≥ s; odd rings get a
  half-step phase. A rectangle ring is its corners plus evenly divided sides. Drill each ring
  starting nearest the last hole.
- Sunflower: one ring on the outline, and inside it (inset by s) a Vogel spiral (r =
  R·√((k+.5)/N), angle k·137.508°) over a covering disk, clipped. Pick the N in 0.5–1.3× (area/s²)
  that keeps the most holes while thinning removes ≤ 5 %. Drill nearest-first.
- Hex/square grids in serpentine rows (hex rows offset s/2, row pitch s·√3/2).
- Always thin out holes closer than s (hash grid). Warn if pitch ≤ hole. "no holes fit; reduce
  the hole spacing".
- Drilling never rapids lower than the retract height, and the approach to each hole follows
  "travel between holes".
- Edge cases: rings with n = 0 → one row of holes along the long axis (evenly spaced ≥ s). A ring
  that collapses to a line → holes along it; to a point → one hole. Sunflower's covering disk
  radius = a for a circle, max(a,b) for an ellipse, √(a²+b²) for a rectangle. N steps by
  max(1, est/120). "Thinning ≤ 5 %" compares the holes kept with the holes inside the outline
  before thinning. Ring and sunflower layouts are drilled nearest-first.

**pocket.counterbore** (Counterbore): points "20,20; 60,20", cb Ø 11, cb depth 6.5, hole Ø 6.6, total
depth 15, stepdown 1.5, pattern spiral, stepover 40 %, feeds 600/200, direction, entry auto,
ramp 3, finish 0 (M6 socket head defaults; no through-stock block). At each point: a circular pocket for the counterbore, then the hole as a circular
pocket from the counterbore floor. Errors if hole ≥ cb or total ≤ cb depth.

**engrave.bezel** (Dial / bezel ticks): cx, cy 50,50, inner radius 30, start 90, sweep −360 (negative =
clockwise), divisions 60, long tick every 5, short 3, long 6, outward on, depth 0.3, stepdown 0.3,
feeds 600/150. An open scale gets a mark at both ends. Alternate the cut direction tick to tick.

**engrave.ruler** (Ruler scale): x, y 10,10, length 100, spacing 1 (0.0625 for 1/16"), axis X|Y,
mid tick every 5 (0 = none), long every 10, short/mid/long tick lengths 2.5 / 4 / 6, baseline
off, depth 0.3, stepdown 0.3. Ticks hang toward +Y (or +X).

**test.grid** (Test pattern): x, y, width 100, length 100, pattern grid|rings|spider, spacing 10,
spokes 8, depth 0.2, stepdown 0.2, feeds 1000/200. Grid lines alternate direction. Rings are
concentric full circles round the area's centre, radius s, 2s, … up to min(width, length)/2 −
s. Spider is rings + spokes from the centre to min(width, length)/2.

**surface.dome** (Dome / dish): cx, cy 50,50, diameter 60, height 3 (centre vs edge), shape
dome|dish, tip flat|ball, stepdown 1.5, rough stepover 40 %, finish stepover 8 %, allowance 0.3,
feeds 1200/300, direction. The `tip` field (not the tool's type) decides the geometry. If it
says ball but the step's tool isn't a ball, use flat and warn ("Bit end is ball but Tn is a flat
end mill: computed as flat"), because the other way round gouges. Sphere radius Rs = (a² + h²)/(2h). The tool-tip height z(ρ) at
tool-centre radius ρ must be gouge-free:
- dome, ball: √((Rs+r)² − ρ²) − Rs − r; dome, flat: zs(max(0, ρ − r)); tool reach a − r.
- dish, ball: Rs − h − √((Rs−r)² − ρ²) − r, kept clear of the rim edge, reach min(a − r, a(Rs−r)/Rs),
  and error if Rs ≤ r; dish, flat: zs(min(a, ρ + r)).

Roughing: one spiral per layer, never below the layer or the surface + allowance. Finishing: a fine
spiral on the surface. A spiral is a chain of half-turn semicircles (as in the circular pocket),
each cut in 12 pieces of 15° with Z taken from each piece end's true radius, so the bit never
drops ahead of the surface. A dome starts at the centre and works out (no plunge); a dish starts
at the edge and works in, warning if the tool can't centre-cut.

---

## 6. Operations: the generators

These are larger. Each one writes notes (shown above the G-code) explaining what it designed.

### 6.1 V-carve (`vcarve.design`, Engraving) and its engine
Params: source file|volute|cscroll|sscroll|acanthus|heart|corner|fleur|rosette; file (SVG/DXF);
cx, cy 100,100; fit width 0 (= natural size); rotate; mirror; ornament size 100, weight 1 (0.4–2.5),
curl 1 (0.5–1.6), count 0 (lobes/petals); mode auto|vcarve|engrave (auto: art made only of strokes
is engraved on the line, filled shapes are V-carved); angle 0 (= the tool's; error "set the V-bit
angle here, or make Tn a V-bit"); tip flat Ø 0; max depth 5; pass depth 0 (= one pass); line
engrave depth 1; clear flat areas off; clearing stepover 10 %; path resolution 0.1; feeds 1500/500.

**Engine** (tanH = tan(angle/2), tipR = tip/2, depth(r) = −(r − tipR)/tanH for r > tipR else 0,
rmax = tipR + maxDepth·tanH):
1. Region = union of the closed rings (even-odd within a source, nonzero across sources). Orient
   outer rings CCW and holes CW.
2. For every boundary sample (segments split ≤ res), shoot along the inward normal and find the
   radius of the **largest inscribed circle tangent there**, clipped to rmax. Use a uniform-grid
   segment index, and test each nearby segment's interior (the tangent-circle formula) and its
   start vertex (r = |w|²/(2 w·n)). At reflex vertices sweep the normal through the corner. The
   tool point is P + r·n with Z = depth(r): the tool follows the medial axis and rises into
   corners.
3. Split a ring's path wherever a straight move between neighbouring centres would leave the
   region (check midpoints against the distance to the boundary, tolerance 0.01 + 0.03r).
4. Open paths and engrave lines become grooves at the groove depth. With flat clearing, add
   inward offsets of the region at max depth (from rmax + k·step).
5. Order the cuts by greedy nearest neighbour (open ones may run reversed). Expand pass depths:
   each cut takes successive passes floored at −k·pass before moving on. Simplify within 0.005
   mm. Use the plunge feed for steep down moves.
6. Warn when the bit's full-depth width 2·rmax is wider than the step tool. Note "name: W x H mm,
   mode, deepest D mm, N paths".

**SVG import**: path (M L H V C S Q T A Z, relative and absolute), rect (rounded), circle,
ellipse, line, polyline, polygon, use, nested g with transforms (matrix, translate, scale,
rotate, skewX, skewY), units (mm, cm, in, pt, pc, px = 1/96 in). A shape with fill none and a
stroke is an open/engrave line. Y is flipped to Y-up. **DXF**: LINE, LWPOLYLINE/POLYLINE (bulge
arcs), CIRCLE, ARC, ELLIPSE, SPLINE (B-spline eval), INSERT of blocks; closed-ness from flags.

**Ornaments** (unit size, then unioned, centred and scaled so the larger side = size):
- `volute(c, R0, turns, q, dir, phase)`: a log spiral, r = R0·q^(θ/2π).
- `stroke(centreline, widths)`: a variable-width outline + round caps.
- `scroll`: a tapered Bézier stem into a volute ending in an "eye" disc; width ∝ the volute
  radius, clamped to 0.85 × the local curvature diameter.
- `doubleScroll`: two volutes joined by a bulging stem (C and S scrolls).
- `leaf(len, width, lobes, bend, vein, skew, full)`: half-width W/2·sin(π u^skew)^full, with
  lobes cut by 1 − depth·(1−frac)^2.2, minus a tapering vein and side veins.

Catalogue (curl c, weight w):
- C-scroll: volutes at (∓0.36, 0), R0 0.2, 1.3c turns, q 0.42, wMax 0.075w, bulge 0.35.
- S-scroll: volutes at (−.42, −.1) / (.42, .1), phases ±π/2, bulge 0.45.
- Volute scroll: from (−.7, −.05) into a volute at (.3, .12), R0 .3, 1.6c turns, wMax .11w.
- Acanthus: a lobed leaf (width .42√w, 5 lobes) + a curled tip scroll.
- Heart: a scroll and its mirror + a drop leaf.
- Corner flourish: an arm scroll + a sub-scroll, mirrored about y = x, + a small acanthus at
  −45° + a dot.
- Fleur-de-lis: a centre leaf, side scrolls (mirrored), low scrolls, a band, a tail.
- Rosette: n petals (default 8) at radius .3, rings at .25/.19, a centre dot .11.

### 6.2 Scroll frame (`frame.scroll`, Engraving, USES_PREV)
A carved border round the step above (its `ctx.prev` box), round everything above, or round a
typed rectangle. Params: around step above|all steps above|rectangle (+x, y, width 150, height
100), margin 6, band 20, motif greek key|guilloche|running dog|vine|egg and dart|bead and
reel|rope|S-scroll chain|lines only, corner flourish|fleur|rosette|block|none, lines
both|inner|outer|none, repeat size 100 % (40–250), corner size 100 % of the band, cut
V-carve|engrave, angle, max depth 3, engrave depth 0.6, stroke weight 0 (auto ≈ 7 % of the
motif height), line weight 0 (auto 6 % of band), ornament weight 100 %, tip, pass depth, res 0.1,
feeds 1500/500.

Each side is a strip (u along the side, v across from the inner edge to the outer). The four strips
run anticlockwise, so motifs read the same way round. Every side gets a **whole number** of
repeats, n = round(L / (ratio·h·scale)), stretched to fit. Motifs return centre lines (thickened
by the weight) and filled shapes:
- greek key: a 4×3 running key, ratio 4/3.
- guilloche: two interlaced cosines with over-under gaps and eye dots, ratio 1.8.
- running dog: Vitruvian waves curling into spirals, ratio 1.5.
- vine: a sine stem + tendril spirals + lens leaves, ratio 2.
- egg and dart: ellipses in U shells + darts, ratio 1.
- bead and reel: ratio 1.25.
- rope: slanted ovals clipped to the strip, ratio 0.4.
- S-scroll chain: alternating mirrored S-scrolls, ratio 2.2.

Clip the motifs to the strip so nothing enters the corner blocks. Corners are built for the
bottom-left and mirrored into place (even-odd union). Edge lines are single grooves, as deep as
the line is wide. V-carve everything with the 6.1 engine (or engrave the centre lines). Note the
outside size and the repeats per side.

### 6.3 Image relief (`relief.image`, Surfacing)
Params: image; x, y; origin bottom-left|centre; width 150 (height follows the picture); depth 6;
res 0.2; invert; denoise 60, tone 50, detail 25, relief 50, tool smooth 60 (0 = off); gamma 1;
terraces 0; pass roughing|finishing; finishing bit tool|ball|flat|vbit (tool = the step tool's
type) + V angle; finishing bit Ø (for a roughing step's smoothing) 3.175; fStep 10 %, raster
x|y|xy, feeds 2000/500; rStep 40 %, rDown 1.5, rAllow 0.4, feeds 1500/400. Use one step to rough
and one to finish, each with its own tool.

Picture → heightmap (1 = stock top, 0 = deepest), detail radii tuned at 600 px (scale = max(w,h)/600):
1. Invert if asked.
2. Denoise: bilateral filter, σs = 1 + 2s, σr = 0.04 + 0.16s.
3. Tone: levels clipping 0.5 % at both ends, then CLAHE (8 tiles across, clip 1.5 + 4s), blended
   by 0.3 + 0.7s.
4. Detail: unsharp mask, v + 3s(v − gauss(max(1.5, 2·scale))).
5. Relief: low = gauss(0.04·max(w,h)); v' = low·(1 − .75s) + (v − low)·(1 + 2s), normalised.
6. Tool smooth: gauss(0.5·s·tool radius in px), normalised.
7. Gamma, then terraces (round to n − 1 levels).

Model: a grid at `res` (raised so the grid stays ≤ 2 M points, with a warning), bilinear from the
picture (row 0 = top), z = (v − 1)·depth.

**Drop-cutter tip surface**: for each grid point, the lowest tip Z that keeps the whole cutter
above the model. Flat: the max over a disc of radius R + res/2, done as row-wise sliding maxima.
Ball/V: footprint offsets sorted by lift, with early exit. Points beyond the edge repeat the edge.
- **Finishing**: one continuous zig-zag over the tip surface along X and/or Y, line step =
  round(stepover/res) cells, with the link moves along the edge. Simplify each run without ever
  going below a skipped point (keep within +0.01).
- **Roughing** (flat bit): tip surface + allowance. Layers every rDown down to its minimum, X
  rows. On each layer cut only where the layer above couldn't reach. Link rows through cleared
  cells, otherwise start a new pass and rapid down to the previous layer + 1 mm.

Warn if the V cone is shallower than the depth, or the rough stepover is > 60 %. Note the carving
size, the depth, where X0Y0 is, and the layers or stepover.

### 6.4 Box panels (`box.panels`, Projects; THICKNESS stockT)
The six panels of a box from its **outside** size, nested on a sheet, with rabbet or butt joints and
holding tabs, profiles cut to the exact finished size. Params: sheet corner x, y; "This step cuts"
everything | rabbets (bit 1) | profiles (bit 2); sheet 700 × 600 × 12; box L 300, W 200, H 150; cut
top/bottom/front/back/left/right (bools); margin 5; gap 6; allow rotation; rabbet joints on;
rabbet width 12; rabbet stepover 55 %; shoulder finish pass on, allowance 0.3, depth per pass
3; tabs on, length 6, height 1.5; profile bit Ø 3.175 (planned for by a rabbets step); rabbet bit Ø
6.35 (planned for by a profiles step); profile depth per pass 1; rabbet depth per pass 1;
cut-through 0.2; direction; feeds (profile 600/200, rabbet 800/200).
- Inset k = T/2 with rabbets, T for butt joints. Sizes: top/bottom (L−2k)×(W−2k); front/back
  L×H with rabbets on all 4 edges; left/right (W−2k)×H with rabbets on top and bottom. Rabbets
  are T/2 deep and `rabbet width` wide.
- Footprint = panel + one profile-bit Ø on every side. Nest by first-fit-decreasing shelf
  packing, trying rows and columns × landscape/portrait/as-is orientation × sort by
  height/area/width, and keep the first layout that places everything (rotating a panel moves its
  rabbet edges).
- Rabbets: centre-out rectangular spirals (rings joined by a slanted fourth side). A panel with
  4 rabbets is cleared as one band round the raised centre. Clear from the outer edge of the
  profile slot in to the shoulder, minus the finish allowance. Then the profile bit finishes the
  shoulder walls as climb passes and cleans the corner stubs a big rabbet bit leaves. The rabbet
  bit's radius may be at most (2 + √2) × the profile Ø.
- Profiles: a CW (climb) loop per panel. Tabs per edge = min(floor(len/(3·zone)), max(1,
  round(len/150))) with zone = tab length + Ø; tab tops at T − tab height. On rabbeted edges the
  profile skips down to the rabbet floor. Depth T + cut-through.
- Two-bit jobs: two steps with different tools; the "rabbets" step plans for the profile bit Ø
  and vice versa. Conventional reverses each lap.

### 6.5 V-bit mitre box (`box.vmitre`, Projects; THICKNESS stockT)
Every panel is its face's full outside size, with a 45° mitre on all four edges, grooved round
each panel with a **90° V-bit** from the sheet top (the box's inside face). Params: sheet 600 × 400
× 6; cube (W, H follow L); box 120³; the six panels; margin 5, gap 4, rotation; hold skin|tabs|none;
skin 0.3; tab length 5, height 1; cut-through 0.2 (tabs/none); bit tip flat 0; step-down 1;
spring pass on; feeds 800/200.
- Tip depth D = T + cut-through (or T − skin). Groove centreline offset outward off = D − T +
  flat/2, so the part-side 45° flank passes exactly through the outside edge at the sheet bottom.
- A bit smaller than the groove steps the waste out in loops at each depth (step-down capped at
  the cone height), finishing on the mitre line.
- Over a tab, the bit rises by `lift` **and** moves inward by the same amount (sliding along its
  part-side flank), so the mitre face stays exact.
- Nest as plain rectangles. Rapid to 1 mm above the sheet before each first plunge. Warn if the
  tool's V angle isn't 90°.

### 6.6 Phone stand (`stand.phone`, Projects; THICKNESS tTop)
A base with a slot that holds the phone's bottom end, an optional speaker horn and an optional
USB-C cable channel, portrait or landscape. A horn or a portrait cable makes it two pieces, cut
side by side from one board and glued.
- Params: x, y; style speaker horn|no horn; orientation portrait|landscape; phone (the list in
  §7.1 + "Custom size" with H 147.6 × W 71.6 × T 7.8); landscape horn: chamber end right|left,
  chamber length 12; case adds 2; slot auto on (lean 18°, screen hidden 3, fit 2) or manual
  (clearance 2, slot depth 8, front step 0); end clearance 4; speaker side auto|right|left|front;
  cable none|straight|90° (+ plug length 0 = typical); base W 0 (fit), base D 100, corner R 8;
  tTop 19, tBot 12, part gap 15; slot from front 25; port width 6, horn mouth 0 (as wide as fits),
  horn depth 8; dowels on (6.35, inset 12, depth 8); tabs on (6 × 2); depth per pass 1; stepover
  40 %; cut-through 0.3; direction; feeds 800/250.
- Phone with case: t, w, h = phone + caseAdd. The **lean** θ of a phone in a vertical-walled
  slot of width w and back-wall height s: solve w·cosθ − s·sinθ + t·sin²θ = t by bisection.
  Auto sizing: hf = t·sinθ + hide·cosθ (lip height), slot width for a depth d = (t·cos²θ +
  d·sinθ)/cosθ, d = (w·cosθ − t·cos²θ)/sinθ. Start at w = t + fit; if d < hf, deepen to hf
  (widening). A landscape horn needs d ≥ 12. Keep d ≤ tTop − 2 (then snug, min fit 0.6). Front
  step = d − hf.
- Slot length = (portrait: w, landscape: h) + end clearance, centred, at "slot from front". The
  base width auto = slot (+ chamber) + 20. Checks: walls ≥ 3 mm, lean 6–30° (warn), lip grips ≥
  1 mm, the base reaches ≥ 15 mm behind the centre of mass.
- Horn: a port (stadium) under the speaker side of the phone's bottom edge, from 7 mm beside the
  middle to 6 mm short of the side, through the top piece. In the bottom piece (faced down to tBot),
  a straight flare from a throat (port length + 2) to the mouth at the front edge, run R + 1 past
  it, cleared with zig-zag rows + a climb lap. Landscape: the slot runs on into a narrower
  speaker chamber at one end, and the port is its floor.
- Cable (portrait): a pocket for the leaning plug through the top piece, and a well + channel out
  the back in the bottom piece, deep enough for the plug body (straight 12.5 × 7 × 16, cable Ø 4;
  90°: 11 long).
- Pockets: centre-out rectangular spirals. Outlines: rounded rects with tabs every ~100 mm. All
  inside features first, outlines last. Notes: lean, slot size, lip, step, piece positions,
  and the glue-up order.

### 6.7 Landscape speaker stand (`stand.landscape`, Projects; THICKNESS t)
A small block of **two glued layers** standing upright at the phone's speaker end. It holds the
phone in landscape with the volume buttons on top, its lower long edge on the table (so no button
is pressed), hides at most 3 mm of the screen, and carries the bottom speaker's sound through a
horn to the front. **Be honest in the notes: a phone speaker can't make deep bass; the horn lifts
the upper bass (300–800 Hz).** Two steps: "cut + rough" with a flat end mill (≤ 3.2 mm, so it can
cut the port), then "horn finish" with a ball nose.

- Params: x, y; pass; phone (§7.1) + custom H/W/T; volume buttons auto|left|right (auto: left
  for iPhone and OnePlus); speaker side auto|right|left; case on, adds 2; socket clearance 0.4;
  clearance at top 1.5; lean 15 (5–30); grip 12 (4–15); screen cover 2.5 (0.5–3); t 19 (both
  layers); block size auto (best bass for the wood)|smallest|custom (+ depth 80, height 95);
  horn route auto|direct|rise|dive|fold|zig; profile exponential|bass chamber|conical; throat 24
  mm² (8–80); aspect 1.2 (width/depth); mouth roll-over 4; corner R 4; tabs 4 (6 × 2); depth per
  pass 2; stepover 40 %; cut-through 0.3; direction; feeds 1200/300; horn res 0.2; rough
  stepover 40 %, stepdown 2, allowance 0.3; finish stepover 10 %, raster x|y|xy; board 400 × 140,
  margin 10, gap 10.
- Constants: walls 3 (outside), 1.5 (between horn runs), 6 (top), 6 (back), 4 (front), floor 4;
  port 3.2 wide; collector half-width 2.6; grille from 7 mm beside the middle to 6 mm short of the
  side; horn runs 3 mm past the front face; wall growth ≤ 0.6 mm/mm; mouths tried 8, 16, 30 ×
  throat; auto sizes step 15 mm (4 depths × 3 heights).
- Geometry in the block face (y back from the front, z up from the table). The phone frame leans
  θ back. The socket is the shape of the phone's end (thickness ± clearance, width + end
  clearance), `grip` deep and open to the table. In front of it, the face is stepped down so the
  wall over the screen stands `cover`. A port through the socket floor runs under the grille.
- The horn is a **D-section channel** (half an ellipse: half-width a in the face, depth d ≤ t − 3)
  carved into the horn layer's face and closed by the grip layer's flat back. It runs from a
  collector groove under the port to a mouth on the front face, along a filleted route: direct,
  rise/dive (a level run up/down), fold (3 or 5 stacked level runs), or zig (1–3 up-and-down runs).
  The area follows the profile (exponential S0·(Sm/S0)^t; conical; bass chamber = a neck, a 5×S0
  chamber, then a flare), limited by the room to the faces and the other runs, and smoothed. The
  mouth rolls out over a quarter circle of radius `lip`.
- **Sound model** (estimate ±3 dB): a chain of lossy duct transfer matrices (Webster horn with
  viscous/thermal wall losses: α = √(ωη/2ρ)·(1 + (γ−1)/√Pr)/(r_h·c)), ended by the radiation
  impedance of a baffled piston of the mouth's area (J1 and Struve H1 by power series). Source: a
  micro speaker (Sd 1 cm², Mms 0.07 g, f0 850 Hz, Q 1.3) behind its grille (open area = length × 1
  mm × 0.45, 1 mm thick). Gain = mouth sound power / bare-grille sound power, from 200 Hz to 8 kHz
  in 1/6 octaves. Score = ½·mean(300–800) + ½·mean(800–6000) − 0.3·σ. Search routes × mouths
  coarsely per block size, then refine the best. Auto size keeps the **smallest block within 1 dB
  of the best upper bass**.
- Machining: the grip layer (step pocket, then the socket as scan lines started outside the block,
  then the port, cut through) and the horn layer (the horn roughed with the layered raster of 6.3
  on a model of the D-channel; finished with a ball-nose zig-zag only where the cutter goes below
  the face). Both outlines get tabs. The two layers are nested on the board, and mirrored when
  the phone's end is on the right.
- Notes: block size and wood used; the predicted gain at 250/500/1k/2k/4k Hz and the upper-bass
  band; the sizes tried; the layout; glue-up (edges flush, keep glue out of the horn, felt round
  the port, soft woods need sharp bits).

### 6.8 Speaker enclosure (`box.speaker`, Projects; THICKNESS t)
Designs a sealed or ported box for a driver, then cuts all its panels from a sheet.
- Drivers (shape, cutout, frame, screw circle or oval inset, screws, Sd cm², displacement L,
  mounting depth mm):
  - 2" round: 46, 56, 52, 4, 13, .02, 30
  - 3" round: 72, 85, 78, 4, 28, .05, 40
  - 3" square frame: 72, 80, 96, 4, 28, .05, 40
  - 4": 93, 108, 100, 4, 50, .10, 50
  - 5.25": 118, 140, 128, 4, 88, .2, 60
  - 6.5": 144, 168, 156, 4, 132, .4, 70
  - 8": 183, 210, 195, 8, 220, .8, 90
  - 10": 232, 262, 246, 8, 330, 1.4, 120
  - 12": 282, 312, 296, 8, 480, 2.2, 135
  - 15": 352, 390, 370, 8, 855, 3.5, 165
  - 18": 425, 465, 445, 8, 1210, 5, 190
  - ovals: 4x6 (96×142, 104×154, inset 6, 4, 70, .15, 50), 5x7 (112×163, 128×182, 7, 4, 100, .25,
    60), 6x8 (125×178, 150×200, 8, 4, 125, .35, 65), 6x9 (146×222, 160×235, 7, 4, 165, .5, 80),
    4x10 (95×232, 105×255, 6, 4, 110, .3, 55).
- Typical Thiele-Small values (fs Hz, Qts, Vas L, Xmax mm):
  - full-range: 2" 150/.8/.3/1.5; 3" 110/.7/1/2; 4" 90/.55/3/2.5; 5.25" 70/.45/8/3; 6.5" 60/.45/18/3.5;
    8" 50/.4/40/4; 4x6 90/.7/3/2.5; 5x7 75/.6/6/3; 6x8 70/.6/9/3.5; 6x9 60/.55/22/4.5; 4x10 80/.6/6/3.
  - woofer: 4" 70/.4/4/3; 5.25" 55/.38/12/4; 6.5" 45/.38/25/5; 8" 38/.35/50/6; 10" 30/.35/90/7;
    12" 28/.35/140/8; 15" 25/.35/250/8; 6x9 45/.45/30/5.
  - subwoofer: 8" 35/.45/20/10; 10" 28/.45/40/12; 12" 25/.45/60/13; 15" 22/.45/110/14;
    18" 20/.4/200/15.
  - or "my driver" (fs, Qts, Vas, Xmax, Sd, mounting depth).
- Box auto: ported if Qts < 0.45. **Sealed**: Vb = Vas/((Qtc/Qts)² − 1), Qtc 0.707 by default (if
  Qtc ≤ 1.05·Qts warn and use 1.2·Qts), fc = fs·Qtc/Qts, f3 = fc·√(a + √(a²+1)) with a =
  1/(2Qtc²) − 1. **Ported** (warn if Qts > 0.55): Vb = 15·Qts^2.87·Vas, Fb = 0.42·fs·Qts^−0.9,
  f3 = 0.26·Qts^−1.4·fs. Round tube: the smallest standard tube (38, 51, 64, 76, 102, 127, 152
  mm) that keeps port air below 17 m/s at Xmax (v = Sd·Xmax·ω/(n·area)). Length (cm) =
  23562.5·D²·n/(Fb²·Vb) − 0.732·D. Slot port: area from the same speed limit, length (cm) =
  30000·Sp/(Fb²·Vb) − 0.826·√Sp, formed by a shelf panel along the bottom of the front. Warn on
  ports < 10 mm long.
- Stuffing none|light|full acts as a bigger box (sealed +10 %/+20 %; ported lining only, +5 %).
  Gross volume = net/(1+k) + driver + port tube (+ wall) + bracing.
- Inside proportions (depth : width : height) golden 0.62:1:1.62 | 1:1.26:1.59 | cube. Nudge to
  the minimums (frame + 30 − 2t wide; driver + port height; magnet depth + 15; port length if
  "deepen box", otherwise a 90° elbow note) while keeping the volume.
- Panels (butt joints): front/back W×H overlap everything, top/bottom W×depth span the width,
  sides depth×h fit between, + a slot shelf. Cut: all six | front + back | top, bottom, sides |
  front only. MaxRects nesting (§3) with spacing, then per panel in travel order:
  - driver cutout (circle/oval/square, with holding tabs in big cutouts) + optional flush-mount
    rebate (ring pocket) + screw pilots (mark 1 mm | drill | none);
  - ports and terminal cup Ø 60 on the back;
  - the outline last, on tabs, climb.
- Notes: box type, volume, tuning, f3, port size and air speed, outside/inside size, magnet
  clearance, panel list.

### 6.9 Rudder angle sensor (`marine.rudder_sensor`, Projects; THICKNESS stockT)
A housing for an AS5600 magnetic angle module, cut from the **top** of one sheet of HDPE
(StarBoard) or acetal: a base, a bearing cap, an input arm and a magnet jig. The shaft is a 316
stainless hex bolt with a diametric magnet glued to its head; the arm turns the bolt, the chip
reads the magnet.
- Fields (defaults, mm): sheet corner x/y 0; sheet thickness stockT 12.7 (min 8); board W × L
  23 × 23 and fit 0.15 a side; chip offset dX/dY 0 (chip centre from board centre); board
  thickness 1.6; chip height 1.5 (SOIC-8 ≤ 1.75); epoxy over chip 0.6; magnet-to-chip gap 1.5
  (0.5–3); bolt Ø 6, head height 4, head across corners 11.05; magnet Ø 6 × 2.5; cable Ø 4.5;
  cap size 44; flange 14 (base beyond the cap each side); mounting hole Ø 5.5 (#10/M5); cap
  screw hole Ø 4.5 (#8); arm length 50 (shaft to outer link hole), arm width 18; link hole Ø 5.2
  (M5 ball-joint stud), link holes 3 at pitch 10 (outer one at arm length, then inward); magnet
  jig on; gap between parts 12; tabs on (W 5, H 1.5, shown only when tabs are on); cut-through
  0.3; depth per pass 1.5; stepover; direction; feed 1000; plunge 300.
- Sizes: pocket = board + 2·fit, depth = board + chip + epoxy cover. Cap Sc = cap size, base Sb =
  Sc + 2·flange. Cap screws sit on the diagonals at s = max(pocket W, L)/2 + max chip offset +
  screw Ø/2 + 2; error "cap is too small for the board: make it at least N" if s + screw Ø/2 + 2 >
  Sc/2. Mounting holes at Sb/2 − max(mount Ø/2 + 3, flange/2). Magnet chamber Ø = max(head AC,
  magnet Ø) + 2, depth from the cap's mating face = gap − cover + head height + magnet thickness,
  so the gap doesn't depend on the sheet; error if that leaves under 3 mm of cap. Shaft bore =
  bolt + 0.2. Cable channel width = max(cable + 0.5, bit), depth min(T − 2, cable + cover).
- Errors: any hole (bore, link, magnet, cap screw, mounting) smaller than bit + 0.05 → "use a
  smaller bit"; bit radius < 0.3. Warn when the bit is over 3.6: the cap screw pilots are
  bit-sized, so drill 3.2 by hand.
- Layout left to right: base | cap | arm, the jig above the cap, parts `gap + bit` apart.
- Cut order, everything from the top, outlines last:
  - **base**: the board pocket (offset pattern), placed so the **chip** sits on the base centre
    (shift by −chip offset); bit-radius peck holes in its four corners so a square-cornered board
    drops in; the cable channel from the pocket out past the front edge (zigzag); four cap screw
    pilots pecked through at bit size; four mounting holes through;
  - **cap** (its machined face is the mating face; fit it upside down): magnet chamber pocket,
    shaft bore through, four screw clearance holes through;
  - **arm**: hub bore (bore + 0.1) and the link holes through; a link hole that would run into the
    hub is left out with a warning;
  - **jig** (if on): head socket Ø head AC + 0.15, depth min(3, T − 3), and a magnet hole Ø
    magnet + 0.1 through;
  - outlines through on tabs: base (rounded rect, corner 6, 4 tabs), cap (corner 5, 3 tabs), arm
    (slot shape, round ends, 2 tabs), jig (circle Ø chamber + 9, 2 tabs).
- Notes: sheet used (W × H); board pocket depth; magnet chamber depth and Ø; "magnet to chip N mm
  with the bolt head drawn up to the chamber roof"; hardware: M6 316 hex bolt ~T + 25 long, 2 nuts
  + nylon washer, 4 #8 316 pan-head self-tappers whose length is the first of 3/4", 1", 1-1/4",
  1-1/2", 1-3/4", 2" that is at least 1.5·T (through the cap and half a sheet of base), 4 #10
  mounting screws, M5 rod with 2 ball joints.
- Self-test and samples run it with a 3.175 flat (its M6 bore needs a bit under 6.2).

### 6.10 Shape cutout (`profile.shape`, Profiles)
Cuts every closed shape of an SVG or DXF out of the sheet, on the outside, the inside or the
line, with a ramp on every pass and holding tabs. Read the file with the §6.1 importers (an SVG
arrives already parsed by the page as `shapes`); offsets are polygon offsets with round joins
(shapely, or Clipper with an arc tolerance of 0.02 mm).
- Params: file (SVG/DXF); cx, cy 100,100; fit width 0 and fit height 0 (0 = the file's size;
  with both set, scale to fit inside both, keeping the proportions); rotate 0; mirror off; tool
  side auto|outside|inside|on ("auto = outer outlines outside (parts), shapes inside them inside
  (holes)"); the through-stock block (§2.4: depth 6 shown only while through is off, breakthrough
  0.5); stepdown 1.5; feeds 1000/300; direction; ramp angle 4 (0.5–30); tabs per shape 4 (0–40,
  0 = none); tab spacing 0 (0 = tabs per shape, otherwise one tab about every this far round each
  outline); tab width 8; tab height 2; tabs on holes on ("off = holes are cut free (small slugs
  can be thrown)").
- Shapes: keep paths that are closed, have ≥ 3 points and an area over 1e-6 mm². Errors: no file
  "load an SVG or DXF file with the shapes to cut out"; only open lines "no closed shapes in NAME:
  it has only open lines, and a cutout needs closed outlines"; nothing usable "no usable shapes in
  NAME". Open lines alongside closed shapes are skipped with the warning "N open line(s) in NAME
  skipped: a cutout needs closed outlines (join the ends in your drawing program)".
- Placement: centre the closed shapes' bounding box on the origin, scale (fit), mirror X, rotate,
  then move to (cx, cy). Every ring is made anticlockwise.
- Nesting depth of a shape = how many larger shapes contain its first point. With side auto an
  odd depth is a hole (cut inside), an even one a part (cut outside); any other side applies to
  all. Tool-centre loops: outside = offset +r (keep the loops with positive area), inside =
  offset −r (if nothing is left, the hole is smaller than the bit: skip it and count it), on = the
  line itself.
- Narrow spots: for an outside cut, the wood the bit can't reach = offset(loops, −r) minus the
  shape; for an inside cut = the shape minus offset(loops, +r). Drop hair-thin strips (shrink by
  0.05 then grow by 0.05). A piece counts when its bounding-box diagonal is over 1.6 r or it
  survives an inward offset of 0.35 r. Warnings (with the first one's position "near X.x Y.y"):
  "N hole(s) smaller than the D mm tool and not cut", "N spot(s) narrower than the D mm tool
  (slots or sharp inside corners) and left uncut". If every shape is too small: error "every
  shape in NAME is smaller than the D mm tool". Square corners and round holes give no warning.
- Cutting (Python): if tabs are on (tabs > 0 or spacing > 0) and tab height ≥ depth, warn "tab
  height is not less than the depth; tabs left out". Cut the deepest-nested loops first, so a part
  is cut free last; within one depth, take the loop with a vertex nearest the tool next, and start
  it at that vertex. Climb (M3) runs outside and on-the-line loops clockwise and inside loops
  anticlockwise; conventional the other way. Tabs go on outside loops, and on holes too when
  "tabs on holes" is on: n = max(1, round(L / spacing)) with a spacing, else tabs per shape, but
  never more than floor(0.5·L / (tab width + 2r)) (tabs take at most half the loop; note "N
  outline(s) too short for the tabs asked for; fewer tabs there (narrower tabs fit more)"). Each
  loop is a `cut_loop` (§3) with the ramp angle and tabs. Nothing cut: error "nothing to cut".
- Notes: "NAME: W x H mm; N shapes cut outside, N cut inside, N cut on the line", plus the
  through-stock note.
- Checks (an 80 × 50 plate with a Ø16 hole at 20,25, a Ø4 hole at 60,25 and a stray line, centred
  on 100,100, through 12 mm stock, 6.35 bit): cut bounds X 56.825…143.175, Y 71.825…128.175, Z
  −12.5; warnings for 1 open line and 1 hole smaller than the tool; the Ø16 hole is cut before the
  plate; no straight plunge anywhere (every pass ramps); 4 tabs on the plate + 1 on the hole on
  the last passes; tabs 0 = none; sides outside/inside/on put the tool centre +r/−r/0 from the line;
  climb runs the plate clockwise; a 4 mm wide slot is warned; a file of only open lines and no file
  are refused.

### 6.11 V-carve inlay (`vcarve.inlay`, Engraving)
A matching pocket and plug from one SVG or DXF drawing, cut with the same V-bit, one step per
part. The pocket is V-carved into the base board; the plug is the mirror image, V-carved upside
down in the inlay wood with a **start depth**, so glued in face down it seats on its walls with a
glue gap under its face and its backing a saw-off gap above the surface. Optional flat-bit steps
clear the wide floors first. Uses the §6.1 importers, placement and engine.
- Params: part pocket|plug|pocket clearing|plug clearing ("one step per part, same settings in
  each; clearing = a flat bit before the V-bit step"); file; cx, cy 100,100; fit width 0; rotate;
  mirror ("flips the design; the plug is always the mirror of the pocket"); V-bit angle 0 (0–175,
  0 = the tool's; on a clearing step, the angle of the V-bit that cuts the walls); tip flat Ø 0;
  pocket depth 5 (min 0.1); glue gap 1; saw-off gap 2.5 (min 0.1); plug border 6 (min 0.5, plug
  parts only); depth per pass 2 (0 = one pass); clear flat areas on (V parts only; "off when a
  flat-bit clearing step did it"); clearing stepover 10 % of the V-bit's width at full depth (V
  parts, when clearing is on); flat bit stepover 40 % (5–50, clearing parts); path resolution 0.1
  (V parts); ramp angle 3 (clearing parts); feeds 1500/500. No direction field: the job's applies.
- Angle: the field, else the tool's if it is a V-bit; otherwise error "set the V-bit angle here,
  or make Tn a V-bit with its angle (Tools)" (on a clearing step: "set the V-bit angle here: the
  angle of the V-bit that cuts the walls in the other step"). It must be 0 < a < 180. Warn when a
  pocket/plug step has no V-bit ("the pocket walls need a V-bit; Tn is not one (a flat bit belongs
  in a clearing step)") and when a clearing step has one.
- Sizes: tanH = tan(a/2), tipR = tip/2, S = pocket depth − glue gap (error unless S > 0: "the glue
  gap (g mm) must be less than the pocket depth (D mm)"), H = S + saw-off gap.
- Placement as the shape cutout but with fit width only; closed shapes only (the same open-line
  warning and errors, "an inlay needs closed outlines"). The plug parts mirror every ring about x
  = cx. The region is built as in §6.1 step 1.
- Carved area and depth: vDepth = D (pocket parts) or the saw-off gap (plug parts), rmax = tipR +
  vDepth·tanH. Pocket: the shapes. Plug: the border must be at least ceil((rmax + 1)·10)/10 (the wall plus 1 mm of floor),
  else warn "plug border raised from B to N mm so the plug walls and some floor fit inside it" and
  use it; the area is offset(shapes, border) minus the shapes. Deepest cut: D (pocket) or H (plug).
- **Pocket**: the §6.1 engine on the shapes with max depth D, the pass depth, flat clearing = the
  field. **Plug**: the engine on the border area with max depth = saw-off gap and no passes, then
  every point pushed down by S (so its walls below S are the pocket's walls turned over), then
  split into passes: n = ceil(deepest / pass) passes, pass k floored at −k·pass (the last not
  floored), each cut finished before the next, open cuts reversed every pass, the earlier passes
  simplified within 0.004.
- **Clearing parts** (flat bit radius R): flat = offset(area, −rmax); empty → error "nothing for a flat bit to clear: the V-bit reaches full depth only along
  lines here, so the pocket/plug step does it all". Loops = offsets of flat by −(R + k·step), step
  = flat stepover × 2R (≥ 0.05), while any remain (none → error "the D mm bit is wider than every
  flat area here: leave the clearing to the V-bit step"); cut innermost first. Unreached spots
  (flat minus its opening by R, cleaned ±0.1, pieces over 0.5 mm²) warn "N spot(s) of the flat
  area narrower than the D mm bit and left for the V-bit step (keep Clear flat areas on there[, or
  widen the plug border])". Each loop (anticlockwise round floors, clockwise round islands = climb;
  reversed for conventional) is a `cut_loop` to the deepest cut, stepdown = depth per pass (or the
  whole depth), with the ramp angle, no tabs. Nothing cut: error "nothing to clear".
- Warnings: with clear flat areas on, ridge = max(0, stepR/2 − tipR)/tanH where stepR =
  stepover × 2·rmax; if ridge ≥ the glue gap (pocket) or saw-off gap (plug): "the clearing
  stepover leaves ridges N mm high on the pocket floor, as much as the g mm glue gap (they would
  hold the plug off); use a smaller clearing stepover". A tip flat: "the T mm tip flat leaves the
  pocket tipR/tanH mm shallower than the plug in narrow parts, which can hold the plug off its walls
  there; a pointed V-bit fits exactly". When 2·(tipR + deepest·tanH) is wider than the step's tool
  Ø, say so.
- Notes: pocket "inlay pocket from NAME, W x H mm: D mm deep; the plug seats S mm in, leaving a g mm
  glue gap under it"; plug "inlay plug from NAME, mirrored, W x H mm: start depth S mm, background
  cleared to H mm for B mm round the shapes. Trim the plug blank inside that border, glue it in face
  down, then saw through the g mm gap above the surface and plane flush"; clearing "inlay PART from
  NAME, …: flat floor at N mm, N loops; the V-bit step then cuts the walls".
- Checks (a 40 × 24 plate with a Ø10 island at 12,12, centred on 100,100, 60° V-bit): the pocket is
  5 deep inside X 80…120; the plug is cleared to 6.5 out to the 6 mm border (min X 74, max Y 118),
  mirrored (its island hole at X 108); no warnings with the defaults; **simulated fit**: turn the
  plug over, sink it S into the pocket and compare the two carved surfaces along cross sections:
  nowhere into the wood (> −0.03), walls touching (median gap < 0.05), 1 mm over the floor. Glue gap
  = pocket depth is refused; a 40 % clearing stepover warns about ridges; border 2 is raised to 2.5;
  a tip flat is warned; a flat-bit pocket clearing stays off the V walls, ramps every pass and warns
  about narrow spots.

### 6.12 Electric guitar (`guitar.electric`, Projects; THICKNESS stockT)
A solid body for a bolt-on neck, the neck (maple, with a separate glued fretboard) and the
fretboard, each cut on its **own blank**. One op with a **Work** choice, so a guitar is a few steps
that differ only in Work (duplicate a step, change Work; every size stays the same). The fit is the
common bolt-on standard; **the body and headstock outlines are original shapes** (use the points
below, not a copy of any maker's).
- **Coordinates**: u runs along the neck from the nut (u = 0) toward the bridge (u = scale at the
  saddle line), v across it, + = bass side. A `Frame(x0, u0, sx, yc, sy)` maps X = x0 + sx·(u − u0),
  Y = yc + sy·v. A blank is flipped over its long centreline (the X axis through its middle) for
  the back, onto dowel pins in holes cut with the front.
- Work: body top, body back, body outline, neck front, neck back rough, neck back finish, neck
  outline, board radius, board slots, board dots, board outline.
- Fields (defaults, mm; fields show only for the Works they serve): blank corner x/y 0; blank
  thickness stockT 0 ("0 = the part's own": body / neck / fretboard thickness; warn when a set value
  differs); blank margin 20 (min 10). Fit: scale 647.7 (500–800; 25-1/2"); frets 22 (18–24); width
  at nut 42; heel width 55.56 (2-3/16"); nut to heel end 466.1 (18.35"); heel length 76.2 (3",
  the pocket length); heel corner radius 12.7 (0 = square); pocket depth 15.88 (5/8"); pocket fit
  0.1 a side; body thickness 44.45; neck blank 19.05; fretboard 6.35. Body: pickups HH|H
  (bridge)|none; bridge pickup 41 and neck pickup 150 from the saddles (to the pickup centre);
  route 71 across the strings × 40; route with ears 87 (0 = none) × ear width 14; route depth
  19.05; neck screw hole Ø 4.75; bridge marks off; control cavity 140 × 70; cover 156 × 86 (0 = no
  recess) × 2.5 deep; wood over the controls 6.35; pots 3 (0–5); pot hole Ø 9.53; 3-way toggle on,
  Ø 12.7. Neck: depth at 1st fret 21.59 and 12th 22.61 (with the fretboard); shape C|D (full)|V
  (soft); side height 2.5 (1–6); headstock 13.71; nut transition 30; heel transition 30; tuner
  hole Ø 10; tuner spread 119.06 (6 in line, 1st to 6th post); nut to 1st post 50.8; truss rod
  length 457.2; channel 6.35 wide × 9.52 deep; adjuster behind nut 12; adjuster access 20 (0 =
  none) × 7.5 deep; back already carved on (neck outline). Fretboard: radius 241.3 (0 = flat);
  slot depth 2.3; dot Ø 6.35 × 3 deep; slot depth per pass 0.5. Cutting: flip pin Ø 6.35, pins
  into the spoilboard 6 (body top, neck front); holding tabs on, tabs 8 (2–20), 8 wide, 1.5 high,
  cut-through 0.3 (outlines); depth per pass 3; stepover 40 % (5–70); finish stepover 10 % and
  rough allowance 0.5 (carves); trench round the part 10 (min 4; neck back and outline); direction;
  feeds 1500/400.
- **Spec**: fret n at S·(1 − 2^(−n/12)). heelStart = heelEnd − heelLen (where the neck leaves the
  body). boardEnd = max(heelEnd, last fret + 4.5). Half width at u = (nutW + (heelW − nutW)·t)/2
  with t = clamp(u, 0, heelStart)/heelStart. Errors: last fret + 2 > heelEnd + 15 ("N frets end
  … too far past the heel end …: fewer frets or a longer nut-to-heel"); heelEnd > S − 60 ("the heel
  end is too close to the bridge for this scale").
- **Curves**: centripetal Catmull-Rom splines, chords ≤ 0.6 mm. Offsets of these smooth outlines
  by mitred vertex normals (mitre factor ≤ 4). Body outline control points (a, v), a = distance
  toward the neck from the design's saddle line: (−197,0) (−186,−70) (−152,−125) (−96,−156)
  (−30,−162) (30,−150) (80,−135) (140,−127) (210,−127) (255,−116) (285,−100) (303,−86) (307,−72)
  (298,−59) (280,−49) (266,−40) (260,−30) (259.6,−15) (260,0) (259.6,15) (260,30) (267,40) (285,50)
  (311,61) (331,74) (337,88) (329,102) (305,114) (268,126) (215,139) (145,137) (80,144) (20,156)
  (−40,166) (−100,160) (−150,130) (−184,76), closed; u = heelStart + (257.8 − a) (257.8 = the
  design's neck joint, so any scale keeps the joint where the heel leaves the body).
  Neck outline (anticlockwise): the treble edge (u, −half) from u 20 to heelEnd − R, the heel end
  with corners of R = min(heelR, half(heelEnd) − 0.5), the bass edge back to u 20, then the
  headstock: an open spline through (40, half(40)) (20, half(20)) (0, half(0)) (−14,22.4) (−40,25.5)
  (−100,26.2) (−160,25.6) (−188,22.5) (−202,13) (−205,0) (−199,−14) (−182,−25) (−145,−33) (−100,−35)
  (−60,−31.5) (−28,−24.5) (−12,−22.2) (0, −half(0)) (20, −half(20)) (40, −half(40)), keeping the part
  at u ≤ 20. Fretboard outline: the same edges from u 0 to boardEnd with a square end. Tuner posts
  at u = −(firstPost + k·spread/5), k = 0…5, v = 12.5.
- Pockets: rounded rectangles (centre, length along u, width along v, corner radius) cleared with
  `ring_pocket` (§3) from the middle out; error "NAME (W wide) is narrower than the D bit". Holes
  and pins are §5 circular pockets with this op's stepdown, stepover, feeds and direction. A hole
  from a pocket floor uses a context whose top is lowered by that depth. A hole smaller than bit +
  0.05: error "NAME ØD is smaller than the B bit: use a smaller bit".
- **Body** (frame: x0 = x, u0 = the blank's far u, sx = −1, so the neck points to +X; yc = y +
  W/2; sy = −1 for top and outline, +1 for the back): pins at u = max outline u + pin/2 + 10 (tail)
  and heelStart − 25 (between the horns), v 0; blank from min u − margin to max(max u + margin, tail
  pin + pin/2 + 3), W = 2·(max |v| + margin); error "a flip pin lands on the body: make Blank margin
  bigger" if a pin is inside or within pin/2 + 2 of the edge. Note "body blank L x W x T mm; the
  centreline runs along X through the blank's middle".
  - **body top**: neck pocket from heelStart − (heelR + 8) (open past the body edge) to heelEnd +
    fit, width heelW + 2·fit, corner heelR, depth pocketD; warn if under 6 mm of wood beside it at
    heelStart + 12/30/50. Neck screw holes at heelEnd − heelLen/2 ± 25.4, v ± 19.05, from the pocket
    floor, depth T − pocketD + cut-through + 0.2; when the hole is under bit + 0.05, peck 2 mm spots
    instead and warn "neck screw holes are 4.75, under the B bit: spotted only, drill 3/16" through".
    Pickup routes at u = S − distance: route routeW (along u) × routeL, corner 3, then the ears
    earW × earL, corner 2 (when earL > routeL), both routeD deep; errors when a route reaches the
    fretboard end (u − routeW/2 < boardEnd + 2 or < heelEnd + 4) or two routes overlap (neckPU −
    bridgePU < routeW + 6). Bridge marks: 0.3 deep ticks from v ±42 to ±52 at u = S and along v 0
    from S + 55 to S + 70. Flip pins through T + pins-into-spoilboard. Notes: "saddle line (scale S)
    is N mm from the pocket's heel end; set a hardtail bridge with its saddles ~3/4 forward and the
    high-E saddle there"; "fretboard top sits N mm above the body (neck + board − pocket)"; "neck
    screws: 4 x #8 x 1-3/4" with a 2" x 2-1/2" plate; clamp the neck in the pocket and drill 1/8"
    pilots into the heel through the body holes".
  - **body back**: control cavity centred u = S + 40, v = −95 (treble lower bout), depth T − wood
    over the controls (error if ≤ cover depth + 2). Error "the control cavity doesn't fit the body
    with 6 mm of wood round it" unless the larger of cavity and cover (corner 20) sits inside the
    outline with 6 mm to spare. Cover recess (corner 25, cover depth), then the cavity (corner 19).
    Holes through the wood left over it (depth wood + cut-through + 0.2, from the cavity floor):
    toggle first, then the pots, along u centred on the cavity at pitch min(38, (cavL − 2·largest
    Ø − 10)/(n − 1)). Note the cavity depth, long-shaft pots, and that wire and jack holes are
    drilled by hand.
  - **body outline**: error if r > (the tightest concave radius of the outline, from 3-point
    circles over ~3 mm) − 0.3 ("the cutaways curve at N mm radius: the bit must be under N mm");
    warn "the outline is N deep: the bit needs that much cutting length" when T + cut-through >
    2.2·Ø + 10. Offset the outline by +r, climb = clockwise, `cut_loop` to T + cut-through with the
    tabs. Note the uncut arm/belly contours and round-over.
  - Every body Work notes the order: "body top (pins drilled) -> flip over the centreline onto the
    pins -> body back -> flip back -> body outline".
- **Neck** (frame: x0 = x, u0 = lowest u, sx = +1, yc = y + W/2, sy = +1 for the front, −1 for the
  back Works and the outline): pins at min u − pin/2 − 10 and max u + pin/2 + 10; the blank
  covers the outline and the pins (+ pin/2 + 2) plus margin, W = 2·(max |v| + margin). Errors: the
  headstock or the neck (t12 − board) thicker than T; with carved on, tab height > side height −
  0.3 on the outline. Note "neck blank L x W x T mm (maple, quartersawn if you can); centreline
  along X".
  - **neck front**: truss rod channel (stepdown at most 2): from ua = −rodBehind to ub = ua + rodLen
    + 1.5 (error if past heelEnd − 8), rodW wide, rodD deep, square corners; the first 101.6 deepened
    to rodD + 0.8; an adjuster housing 54 long × rodW + 3.18 wide, rodD + 0.8 deep from ua; the access
    slot from ua − access to ua + 2, 11.1 wide, corner 5.55, accessD deep. Tuner holes through (T +
    cut-through + 0.2) at the posts; error if a post is off the headstock or within Ø/2 + 6 of its
    edge. Flip pins. Notes: the channel's span from the nut and the adjuster access; "tuner posts N
    mm apart, low E nearest the nut; flat headstock: fit string trees for B/E".
  - **Neck heights** (above the fretboard glue face): d(u) = clamp(d1 + (u − f1)(d12 − d1)/(f12 − f1),
    s + 1, T) with d1 = t1 − board, d12 = t12 − board, f1/f12 the 1st/12th fret. Across: a = |v|/
    half(u); a ≥ 1 → s (the side height); else s + (d − s)·(1 − aⁿ)^(1/n) with n = 2 (C), 2.6 (D),
    1.45 (V). Along: hsT for u < −nut transition; a smoothstep blend (3t² − 2t³) from hsT to the
    profile over the nut transition; the profile; a smoothstep blend to T over the heel transition
    before heelStart; T (the heel, full thickness) beyond.
  - **neck back rough / finish**: refuses a V-bit; finishing without a ball nose warns. Height
    field over a band = outline offset by the trench (error unless trench > bit + 1): neck heights
    inside the outline grown by dv + 0.1, the side height s in the trench, T elsewhere. Rough with
    levels evenly from T down to s + allowance (count = ceil((T − s − allowance)/stepdown)), each
    held to surface + allowance; finish in one pass on the surface. Note "neck t1 deep at the 1st
    fret and t12 at the 12th (with a B board), SHAPE shape; headstock H; heel left full T".
  - **neck outline**: cut from the back. Offset +r, `cut_loop` to T + cut-through with tabs, from a
    floor of T − s − 0.3 when carved (the trench; 0 if the trench is narrower than 2r + 0.5), with
    **feed_in** (§3). Notes: order "neck front (truss rod, tuners, pins) -> flip over the
    centreline onto the pins -> neck back rough -> finish (ball nose) -> neck outline".
- **Drop-cutter raster** (neck carve, fretboard radius): heights sampled on lines across the part
  (constant u) every du along u and dv = min(0.5, r/3) across, with du = stepover/q and q =
  ceil(stepover/0.5), cutting every q-th line (so the footprint is sampled at ≤ 0.5 mm). The tip
  height at a point = max over the tool's disc offsets of (height + lift), lift 0 for flat and
  √(r² − d²) − r for a ball (roughing treats every bit as flat); beyond the field the height is T.
  Skip a neighbour line no higher than this one (within 0.01). Zig-zag along the lines; link line
  to line along the last line to the next start column, then across the lines in between at that
  column, each point at its own drop height (never dipping below what the tool may cut); the first
  line rapids to safe Z, over, to the clearance plane, then plunges at the plunge feed. Simplify
  each line within 0.003 in height. Roughing levels cut only where the target is below the level
  above; lift to the clearance plane after each level. Must stay within 0.15 mm of the target
  surface.
- **Fretboard** (frame not mirrored, nut end at X = x + margin): sag(v) = R − √(R² − v²); error
  if the sag at the board's edge > T − 2. Note "fretboard blank L x W x T mm; nut end at X N; F frets,
  board N long".
  - **board radius**: error if R = 0; warn without a ball nose. Height T − sag(v) over the outline
    offset by r + 2. If the edge sag > stepdown, rough in levels (allowance 0.3) first, then finish.
  - **board slots**: warn when the bit is over 0.7 ("fret slots come out D wide: frets want 0.58
    (0.023"); use a 0.6 mm bit or saw them, using these as marks"). Each fret: a line across at u =
    fret position, v from −(half + r + 1) to +, in max(2, ceil(2w)) pieces, each point at top −
    sag(v) − depth; levels of slotD/ceil(slotD/slot step), alternating direction; safe Z between
    slots. Note the depth and the 1st and 12th positions.
  - **board dots**: at frets 3, 5, 7, 9, 12, 15, 17, 19, 21, 24 (up to the fret count), halfway
    between fret n − 1 and n; one at v 0, or two at v = ±half/2 at 12 and 24; each from the radius
    surface (top lowered by sag(v)), dot depth deep.
  - **board outline**: offset +r, `cut_loop` to T + cut-through with tabs. Notes: order "board radius
    (ball nose) -> board slots (0.6 mm bit) -> board dots -> board outline; glue it to the neck with
    its nut end at the neck's nut line".
- Bit too small (radius < 0.05) is an error except for slots.
- Checks: 12th fret at S/2, 21st at 455.14 on 647.7; body top: pocket floor 15.88 deep and 55.76
  wide, routes 19.05 deep, pins down to −50.45, note "181.6 mm from the pocket's heel end"; body
  outline to −44.75 with the cutting-length warning; body back holes to −44.95; a 260 cavity, 70
  neck pickup distance and a 40 mm bit are refused; neck front channel at −9.52 and −10.32 and six
  tuner bores (−19.55) at the posts; neck finish 21.59/22.61 deep (with the board) at the 1st/12th
  fret on the centreline, generated in under 20 s; neck outline starts at −16.25; neck carve
  refuses a V-bit; 22 slots at the fret positions with a 0.6 bit, a 6.35 bit warned; the 9-1/2"
  radius is 0 at the centre and −sag at the board's edge 5 mm from its end; dots build with a 3.175
  bit. Default blanks: body 574 × 372, neck 748 × 110, fretboard 510 × 96.

---

## 7. Data

### 7.1 Phones (bare phone H × W × T mm; speaker right of the USB-C port unless "F" = front-firing)
Apple: iPhone 17 Pro Max 163.4×78.0×8.75, 17 Pro 150.0×71.9×8.75, Air 156.2×74.7×5.64, 17
149.6×71.5×7.95, 16 Pro Max 163.0×77.6×8.25, 16 Pro 149.6×71.5×8.25, 16 Plus 160.9×77.8×7.8, 16
147.6×71.6×7.8, 16e 146.7×71.5×7.8, 15 Pro Max 159.9×76.7×8.25, 15 Pro 146.6×70.6×8.25, 15 Plus
160.9×77.8×7.8, 15 147.6×71.6×7.8.
Samsung S: S25 Ultra 162.8×77.6×8.2, S25+ 158.4×75.8×7.3, S25 146.9×70.5×7.2, S24 Ultra
162.3×79.0×8.6, S24+ 158.5×75.9×7.7, S24 147.0×70.6×7.6.
Samsung A: A56 5G 162.2×77.5×7.4, A36 5G 162.9×78.2×7.4, A26 5G 164.0×77.5×7.7, A17 164.4×77.9×7.5,
A07 167.4×77.4×7.6, A55 161.1×77.4×8.2, A35 161.7×78.0×8.2, A25 5G 161.0×76.5×8.3, A16 5G and A16
164.4×77.9×7.9, A15 5G and A15 160.1×76.8×8.4, A06 167.3×77.3×8.0, A54 5G 158.2×76.7×8.2, A34 5G
161.3×78.1×8.2, A24 162.1×77.6×8.3, A14 5G and A14 167.7×78.0×9.1, A05s 168.0×77.8×8.8, A05
168.8×78.2×8.8.
Google: Pixel 10 Pro XL 162.8×76.6×8.5, 10 Pro and 10 152.8×72.0×8.6, 9 Pro XL 162.8×76.6×8.5, 9
Pro and 9 152.8×72.0×8.5, 9a 154.7×73.3×8.9, 8 Pro 162.6×76.5×8.8, 8 150.5×70.8×8.9, 8a
152.1×72.7×8.9, 7 Pro 162.9×76.6×8.9, 7 155.6×73.2×8.7, 7a 152.0×72.9×9.0, 6 Pro 163.9×75.9×8.9, 6
158.6×74.8×8.9, 6a 152.2×71.8×8.9, 3 XL 158.0×76.7×7.9 F, 3 145.6×68.2×7.9 F.
OnePlus: 13 162.9×76.5×8.9, 12 164.3×75.8×9.15.
Show these as a drop-down grouped by maker, with "Custom size" first. Help text: "spec-sheet sizes;
check against your phone".

### 7.2 Op icons (24×24, stroke)
Give every op its own small pictogram (stacked lines for facing, a nested rect for pocket, a
dashed rect for profile, three dots for drill holes, a dotted circle for bolt circle, a dome
curve, a ruler, a tick dial, a V for V-carve, a framed rect for scroll frame, a box for box panels,
a phone on a base, a speaker cabinet, a sensor box with an arm for the rudder sensor, a star
with a hole for the shape cutout, a V pocket over its plug for the inlay, a guitar body, …).

---

## 8. Self-test (built into the page)

Add a **Self-test** button in the Machine (gear) section. The checker lives in `sim/check.py`,
called through `api.selftest_op_json(op_id)`. It runs every op with its defaults (and a demo
picture / built-in ornament where an op needs one) on a scratch job, using a suitable tool (V-bit
60° for V ops and the inlay and 90° for the mitre box, ball for relief finishing, 3.175 flat for
the stands, a 3.175 flat for the rudder sensor, a 6.35 flat for everything else including the dome),
and reports pass/fail per op. The shape cutout runs through 12 mm stock and the inlay as its plug,
both on a built-in DXF plate (80 × 50 with a Ø16 hole at 20,25). The guitar runs every Work, each with
its bit: 6.35 ball for neck back finish and board radius, 0.6 flat (feeds 400/50) for board slots,
3.175 flat for board dots, 6.35 flat for the rest:
1. `ok` and non-empty G-code, no `NaN`/`Infinity`/`-0`.
2. The G-code parses back into moves. Every G1/G2/G3 has an F in effect, and no arc is over
   180°. No G0 goes into material: keep a 0.5 mm grid of the deepest Z cut so far, stamping each
   feed with the **tool's footprint** (radius − 0.5 mm, so a plunge clears the cells round it).
   A rapid ending below top + 0.05 mm must end above what that grid says is cut there (+0.05).
3. Starts and ends at safe Z. For ops with a plain `depth` field, the deepest feed is within
   0.01 mm of top − depth (through-stock: stock + breakthrough).
4. A step deleted with ✕ is gone with no dialog. New job → the Stock tab is active. Run this UI
   check on a saved copy of the user's job, and put their job back afterwards.

Also check by hand: the Sim view shows no red gouges for any op's defaults.

---

## 9. Build order and acceptance checklist

1. Core: IR, schema, registry, job builder, posts, analysis, api. Test with a pure-Python harness
   (a job JSON in, G-code out).
2. The page shell, the worker + fallback, the status, and the three-step Job pane with
   schema-driven forms, autosave, import/export, op memory.
3. Preview (Top/Side, stock drawing, bands), G-code pane, Sim.
4. The standard library (§5), then the self-test.
5. The generators (§6) in this order: speaker enclosure, V-carve (+ SVG/DXF), scroll frame, image
   relief, box panels, V-bit mitre box, phone stand, landscape stand, rudder angle sensor, shape
   cutout, V-carve inlay, electric guitar.
6. The G-code scanner (§4.6): its checks on small files with one mistake each, then every op's own
   G-code must scan without errors or warnings.
7. A final pass: every op runs with its defaults, the self-test is all green, the layout works
   at 360 px wide, there are no console errors, and the file opens from file:// with the network
   on (Pyodide) and then offline after the first load.

Done means: the user opens `cheeseshop.html`, sets the stock, adds tools, adds operations, sees
the toolpaths in Top/Side/Sim, reads any warnings, and downloads G-code that their machine can
run safely.
