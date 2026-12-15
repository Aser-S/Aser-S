# Prompt for the new session: banknotes print sheets

Copy everything below the line into the new Claude Code session, and attach the banknote image files.

---

## Task

Make **print-ready A4 sheets of play-money banknotes** for my board game "لعبة المدينة - الحريفة". The currency is "درهم حريفي".

My exact instructions, in Arabic:

> اعمل من كل عملة ورقتين وش وضهر A4 .. حجم الكارت الواحد ٤*٧ سم

That means:
- For **each denomination**, make **2 A4 sheets**: one for the front (وش) and one for the back (ضهر). I print them double-sided.
- **One note is 7 × 4 cm** (70 mm wide × 40 mm tall).

## Denominations (7 in total, so 14 A4 pages)

**1, 10, 20, 50, 100, 200, 500** درهم حريفي.

I'm providing the **1 dirham** note separately; it's new. If any image is missing, ask me before starting.

## The source images

- Each note has **two sides**:
  - **Front (الوجه):** the value in Western digits (e.g. "200") with large Arabic calligraphy of the value.
  - **Back (الظهر):** the value in Arabic-Indic digits (e.g. "٢٠٠") with a geometric pattern.
- The old images in Canva are **mockups**, with both sides in one picture, a title, "Front"/"Back" labels and drop shadows. If I give you images like that, **crop each side out tightly to the note's edge**, with no shadow or white border, before placing it. Show me one cropped note per side before building all the sheets.
- If the notes aren't exactly 7:4, scale them to fill 70 × 40 mm. Don't add white bars. If cropping or stretching would be noticeable (more than about 3 %), tell me first.

## Layout (exact)

- **Paper:** A4 **landscape**, 297 × 210 mm.
- **Grid:** **4 columns × 5 rows = 20 notes per sheet**, each exactly **70 × 40 mm**, **touching edge to edge** with no gaps, so one cut separates two notes.
  - Block size: 280 × 200 mm, centred.
  - Margins: **8.5 mm** left/right and **5 mm** top/bottom.
  - Note at column c (0–3), row r (0–4): x = 8.5 + 70·c mm, y = 5 + 40·r mm.
- **Crop marks:** thin grey lines (0.25 pt, about #888888), **only in the margins** and never over the notes. Put them at every vertical cut (x = 8.5, 78.5, 148.5, 218.5, 288.5) and every horizontal cut (y = 5, 45, 85, 125, 165, 205). Each mark runs from the paper edge to about 1 mm before the notes.
- **Every note on a sheet is the same denomination and the same side.**
- **Back sheet:** same grid, same positions. The grid is centred and all 20 notes are identical, so the backs line up with the fronts once the sheet is flipped. Keep the backs the **same way up as the fronts**: don't rotate them 180°, unless the test print below shows they come out upside down.
- **Page order:** 1-front, 1-back, 10-front, 10-back, 20-front, 20-back, 50-…, 100-…, 200-…, 500-front, 500-back.
- Put a tiny label in the bottom margin, e.g. "200 – وش" / "200 – ضهر", in 6 pt grey, so I can sort the sheets. It must not touch the notes or the crop marks.

## Output

- **One PDF, 14 pages**, A4 landscape, with images placed at **300 DPI or better**. Don't upscale the source images beyond their own resolution; just place them at 70 × 40 mm. Embed any fonts.
- Use Python (reportlab, or Pillow to compose the pages) so the measurements are exact in millimetres. Canva isn't required for this.
- Save it as `banknotes_print_A4.pdf`. Also render a PNG preview of each page and show me the 200-front and 200-back previews before you finish.
- Check it: open the PDF, confirm 14 pages at 297 × 210 mm, and confirm the notes measure 70 × 40 mm.

## Printing notes to tell me at the end

- Print at **100 % / Actual size**, not "Fit to page".
- Double-sided: for landscape sheets, choose **"Flip on short edge"**. Print **one test sheet first** (the 1-dirham pair) and hold it to the light to check the front and back line up and are the right way up. If they're upside down, rotate the back pages 180° and re-export.
- Use 120–160 gsm paper.

## Context (FYI)

- Earlier work on the rest of the game (city maps, event cards, building cards and resource cards) lives in the Canva design `DAHdy56xYAQ` and in the plan `board-game-print/HANDOFF.md` in the repo `aser-s/aser-s`, branch `claude/charming-brown-mbrfkm`. **This session is only about the banknotes**; don't touch the rest.
- That handoff used a different banknote size (100 × 50 mm, 10 per sheet). **Ignore it.** The size is now **70 × 40 mm, 20 per sheet**.
- The Canva connector can't export designs for me ("Not allowed"), which is another reason to build the PDF with Python.
