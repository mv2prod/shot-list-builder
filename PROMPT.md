# The Brain: build or remix this shot list tool with any AI

This is the prompt behind the Shot List Builder. Paste it into Claude, ChatGPT, Gemini, or any capable AI to generate your own single-file version, rebranded and tweaked however you like. No coding needed.

## Prompt A — Generate your own tool (customizable)

> Build me a single self-contained `index.html`: a film shot-list builder. No external dependencies, works fully offline, saves to localStorage.
>
> Input: a project name field and a big text box. One shot per line. A line starting with `#`, or `Day 1` / `Scene`-style day lines, or a line ending in `:`, starts a new block (with an optional time range in it).
>
> Parse each shot line by SIGNATURE, not by position, so it works whether people use commas or `|`:
> - Time first (so a time's digits are never read as the shot number): `9:30am to 10:00am`, `9am`, `10:30-11`.
> - Lens: a number followed by mm / millimeter / millimetre, with or without a space (`24mm`, `24 mm`, `35 millimeter`).
> - Shot number: `Shot 1.1`, `Scene 4`, or a leading `1.1`.
> - INT / EXT, support (handheld, tripod, hi-hat, gimbal, slider, dolly...), size/angle (wide, CU, extreme close up, low angle...), camera body, and `note: ...` for a chip.
> - Whatever text is left is the shot title.
>
> Output a clean, phone-scroll shot list: header (project, date), a RUN OF DAY list that taps to jump to each block, then blocks in shooting order, and per shot a big number, title, note chip, a huge lens number, a 16:9 reference-frame drop zone, and an ANGLE / SUPPORT / CAMERA row.
>
> Make the whole built list EDITABLE: tap any field to change it, delete a shot, add a shot. Let each shot take a real image by drag-and-drop or picker, cropped 16:9, stored on-device so it survives a refresh. Print / Save PDF. Reset.
>
> Design: [your brand: fonts, one accent colour used only on the lens numbers, links and the progress, flat with no drop shadows, one huge thing and everything else small]. Mobile friendly. Clean print styles.
>
> Output the complete `index.html` in one block.

## Prompt B — Just make my shot list now (no building)

> Turn the shots below into a clean shot list grouped by block, in shooting order. For each shot pull out the number, INT/EXT, title, lens, support, angle and time, and flag anything missing. Give it to me as a printable page.
>
> [paste your shots here]

## Customizing the generated tool
- Change the accent colour and fonts in the CSS `:root` block.
- Add vocabulary to the parser lists (support gear, camera bodies, angle terms).
- Swap the example for your own shoot.

---

Built with Claude by [MV2 Productions](https://mv2prod.co). Use it, remix it, make it yours.
