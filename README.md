# 🧀 Cheese for All

**Cheese Shop** is a free program for CNC wood routers. You tell it the size of your wood, which
bits you have, and what you want to cut. It shows you the cut on screen and makes the file
(G-code) your machine runs. It works in your web browser and needs no installation.

You can get it two ways. Pick one.

---

## Way 1: just download it (easiest)

1. Go to **https://github.com/james90630/cheeseshop**
2. Click the file named **cheeseshop.html**, then click the **download** button (the arrow
   pointing down, top right of the file).
3. Double-click the downloaded file. It opens in your web browser. That's it.

The first time, it needs the internet for about a minute while it loads. After that it works
offline too.

---

## Way 2: have Claude build it for you

1. Open Claude: the Claude app, claude.ai, or Claude Code.
2. Copy everything in the box below. (On GitHub, the copy button is at the box's top right.)
3. Paste it into Claude and press Enter.

```text
Please build me "Cheese Shop", a free woodworking CNC program that runs in a web browser.

The complete building instructions are here:
https://raw.githubusercontent.com/james90630/cheese-for-all/main/PROMPT.md

1. Read those instructions all the way through and follow them. Build everything they describe.
2. I am not a programmer. Don't ask me technical questions; make sensible choices yourself.
   Talk to me in plain, everyday words.
3. This is a big job. Keep working until it is finished and tested. If you have to stop
   partway, tell me to type "keep going" and carry on from where you left off.
4. When you are done, give me one file called cheeseshop.html. If you can save files on my
   computer, put it on my Desktop. If you can't, give it to me as a download.
5. Then tell me in a few simple steps how to open it and make my first cut file.
6. If you can't open the link above, tell me, and I'll paste the instructions in for you.
```

4. Wait. It takes a while. If Claude stops and says so, type **keep going** and press Enter.
5. When it's done, double-click **cheeseshop.html** to open it.

**If Claude says it can't open the link:** open
[PROMPT.md](https://raw.githubusercontent.com/james90630/cheese-for-all/main/PROMPT.md),
select all of the text (Ctrl+A, or Cmd+A on a Mac), copy it, and paste it into Claude.

---

## Before you cut real wood

Computers make mistakes, and so does Claude. Before your first real cut:

- Read any **yellow warnings** under the picture.
- Click **Sim** above the picture. Red dots mean the machine would move fast through wood. Don't
  run that file.
- Do a test run in the air first: set your machine's zero a few centimetres above the wood and
  watch it move.

---

<details>
<summary>For tinkerers: what's in this repo</summary>

- [`PROMPT.md`](PROMPT.md): the full building instructions (architecture, safety rules, every
  operation, a built-in self-test, build order). Edit it to change what gets built; add your own
  operation by describing it like the ones in §5.
- The finished app and its source: [james90630/cheeseshop](https://github.com/james90630/cheeseshop).
- License: [MIT](LICENSE). Use it, change it, share it. Cheese for all.

</details>
