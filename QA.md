# QA script — Shot List Builder

Hand this to another AI (or a person) to click through the live tool and hunt for small errors before launch. Report every mismatch with the input used, what you expected, and what happened.

**Tool:** the `index.html` (live at the GitHub Pages URL). It is a single offline page. No sign-up.

## How to test
Open the page. For each case: type the input, click **Build my shot list**, and check the result against "expected." Then test editing and frames. Use **Re-type list** to go back and try the next case. The parser detects fields by SIGNATURE (not column position), so order should not matter.

---

## 1. Parsing cases (type each, build, verify)

**A. Pipe format with a leading time (the hard one)**
Input: `9:30am to 10:00am Shot 1.1 | Extreme Close Up | 90mm | Shot of Burger`
Expect: number **1.1**, title **Shot of Burger**, lens **90mm**, time **9:30am–10:00am**, angle **Extreme close up**. The time's "9" must NOT become the shot number; the lens must be 90, never 10 or 9.

**B. Comma format with INT/EXT**
Input: `1.2 EXT wide angle, 24mm, tripod, 9am to 10am`
Expect: number **1.2**, title **EXT. Wide angle**, lens **24mm**, support **Tripod**, time **9am–10am**. ANGLE row should NOT duplicate "Wide angle" (auto-hidden when the title is the framing).

**C. Prose title**
Input: `Owner interview 50mm tripod medium note: eyeline just off camera`
Expect: title **Owner interview**, lens **50mm**, support **Tripod**, angle **Medium**, a note chip **eyeline just off camera**.

**D. Scene number**
Input: `Scene 4 | two shot | 35mm | kitchen argument`
Expect: number **Scene 4** (not "4"), title **kitchen argument**, lens **35mm**, angle **Two shot**.

**E. Day header + nesting**
Input (two lines):
```
Day 1
Shot 1.1 wide of the storefront, 24mm, tripod
```
Expect: a block titled **DAY 1** with shot **1.1** nested under it, and a RUN OF DAY row for Day 1 that jumps to it.

**F. Lens variants** — try `24 mm`, `35millimeter`, `100 mm`. Each must capture the number as the lens.

**G. No lens / no time** — `wide of the room`. Expect lens shows **TBC**, no time, title present.

## 2. Edge cases to try and report
- A line that is ONLY a time, or only a lens.
- Two shots with the same number.
- A very long title (does it wrap, not overflow the lens number?).
- Lens like `1000mm` or `8mm`; a focal like `24-70mm` (zoom) — note what it captures.
- A time like `12pm` or `12:00`.
- Mixed `#` headers and bare `Day 2` headers in one list.
- Emoji or quotes in a title.
- Empty input, then Build (should gently refuse, not crash).
- Paste 40+ shots (does it stay fast and readable?).

## 3. Editing (critical — users rely on this)
- Tap a **title**, change it, click elsewhere, refresh the page: the change persists.
- Tap the **lens** number, type `85`, confirm it shows 85mm.
- Tap **ANGLE / SUPPORT / CAMERA** values and edit them.
- Tap the **project title**, **date**, **block name/time**: all editable and persist.
- **✕** deletes a shot. **+ Add shot** adds an editable blank shot.
- **Reset** needs two taps and clears everything.

## 4. Reference frames
- **Drag** an image file onto a shot's 16:9 box: it crops to 16:9 and fills the box.
- **Tap** the box to pick an image: same result.
- Refresh the page: the image should still be there (saved on-device).
- A very tall or very wide image should crop sensibly, not stretch.

## 5. Navigation, print, layout
- **RUN OF DAY** rows jump to the right block/shot when tapped.
- **Run of day ↑** on a block header returns to the top.
- **Print / Save PDF**: the input box, buttons and "+ note / Change" controls disappear; the list prints cleanly.
- Check on a **phone width**: nothing overflows; facts stack to one column.

## 6. What "correct" looks like (checklist)
- [ ] Lens is always the mm number, never a number from a time or the shot label.
- [ ] Time is pulled out of the title and shown in its own slot.
- [ ] Shot number is right (`1.1`, `Scene 4`), never a time's digit.
- [ ] Titles are short and readable; INT/EXT shown as `EXT.` / `INT.`.
- [ ] Every edit persists across a refresh; frames persist across a refresh.
- [ ] Nothing overflows on mobile; print is clean.
- [ ] No console errors.

Report findings as: **input → expected → actual**, most important first.
