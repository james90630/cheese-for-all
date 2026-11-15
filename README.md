# 🧀 Cheese for All

**One prompt that builds Cheese Shop**, a free CNC CAM program in a single HTML file, with any
recent Claude, on any machine.

Cheese Shop takes your stock, your bits and a list of operations (pockets, profiles, drilling,
engraving, V-carving, image reliefs, box panels, phone and speaker stands, speaker cabinets…),
shows the toolpaths in a simulated cut, and writes G-code for GRBL, FluidNC or LinuxCNC. It needs
no installation: the toolpath library is Python running in the browser.

## Get the full Cheese Shop

If you just want the finished app, it's on GitHub: **https://github.com/james90630**. Open
the **[cheeseshop](https://github.com/james90630/cheeseshop)** repo and download
`cheeseshop.html`. That's the whole program; double-click it.

This repo is for people who would rather **build their own** from a spec, adapt it, or learn how
it works.

## Use the prompt

1. Open [`PROMPT.md`](PROMPT.md) and copy all of it.
2. Paste it into Claude. The prompt works best with an agentic setup that can write files and
   run code: **Claude Code** in an empty folder ("Build this:" + the prompt), or claude.ai with
   code execution. It also works in chat, building piece by piece.
3. Let it work through the build order in §9 of the prompt. It's a big app (thousands of lines),
   so expect several rounds. If it stops partway, say "continue with the next step of §9".
4. Open the `cheeseshop.html` it produces in Edge, Chrome or Firefox. The first load fetches
   Python (Pyodide) from its CDN; after that the browser caches it.

Tips:

- On a smaller or faster model, ask it to "finish and test each section of §9 before starting
  the next", and do §6 (the big generators) one at a time.
- Want only part of it? Name the sections: "build §1–§5 and §8 only" gives the core app with the
  standard operations.
- Change anything: the spec is plain English. Add your own op by describing it in the style of §5.

## Before you cut wood

Whatever builds it, **you** run it on your machine. Read the warnings, look at the **Sim** view
(red marks a rapid through wood), check the G-code, and air-cut a new job first (zero Z above
the stock). The built-in **Self-test** (§8) checks every op for the basic safety rules. Run it
after any change.

## What's in the prompt

| § | Covers |
| --- | --- |
| 1 | Deliverable and the safety rules every toolpath must keep |
| 2 | Python architecture: toolpath IR, parameter schema, op registry, job builder, posts, preview analysis, API |
| 3 | Shared toolpath helpers: depth passes, ramps, helixes, tabs, ring pockets, nesting |
| 4 | The page: look, layout, the Stock → Tools → Operations flow, preview and simulated cut |
| 5 | The standard operations (facing, pockets, profile, slots, holes, grills, engraving, dome) |
| 6 | The generators: V-carve and ornaments, scroll frame, image relief, box panels, V-bit mitre box, phone stand, landscape speaker stand (with an acoustic horn model), speaker enclosure |
| 7 | Data: phone sizes, op icons |
| 8 | Built-in self-test |
| 9 | Build order and acceptance checklist |

## License

[MIT](LICENSE). Use it, change it, share it. Cheese for all.
