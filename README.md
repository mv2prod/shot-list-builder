# Shot List Builder

Type your shots the way you'd jot them down. It reads the lens, angle, support and time, then builds a clean, tap-through shot list you can edit line by line and drop real reference frames into. Free, works offline, nothing saved to a server.

**Live tool:** https://mv2prod.github.io/shot-list-builder/

## What it does
- **Smart parser.** One shot per line. It auto-reads the lens (`24mm`, `24 mm`, `24 millimeter`), support (handheld, tripod, hi-hat, gimbal...), size/angle (wide, CU, extreme close up, low angle...), INT/EXT, the shot number (`Shot 1.1`, `Scene 4`, or a leading `1.1`), and the time, no matter the order or whether you use commas or `|`.
- **Day/block headers.** Start a line with `#`, `Day 1`, or end it with `:` to group shots in shooting order with a RUN OF DAY that taps to jump.
- **Real reference frames.** Drag an image onto a shot, or tap to pick one. It crops 16:9 and saves on your device (private, offline, survives a refresh).
- **Fully editable.** Tap any field to fix what the parser misread, delete a shot, or add one.
- **Print / Save PDF.** One self-contained file, no dependencies, no sign-up.

## How to use it
- **Easiest:** open the [live tool](https://mv2prod.github.io/shot-list-builder/).
- **Your own copy:** download `index.html` and open it in any browser. That is the whole app.

## Remix it with AI
`PROMPT.md` is the brain behind this tool. Paste it into Claude, ChatGPT, or Gemini to generate your own rebranded version, or to turn a shot dump into a shot list without building anything.

## Built with Claude
Made by [MV2 Productions](https://mv2prod.co). Released free under the MIT license. Use it, remix it, make it yours.
