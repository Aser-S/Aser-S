# لعبة المدينة - الحريفة: A4 print prep handoff

Last updated: 2026-12-15

## Canva files

| What | Design ID | Link |
|---|---|---|
| Original (don't edit) | `DAHdhm_984c` | https://canva.link/xg41s5iq79h70ze |
| **Working copy (print file)** | `DAHdy56xYAQ` | https://www.canva.com/d/97WEmWCR4qJeZLA |

The working copy has 5 pages right now:
- Pages 1–4 are the original 1920×1080 pages. They're used as the source for elements.
- Page 5, "TEST A4" (`PBcn0DKltSMKbdgK`), is 794×1123 px (= A4). It holds 2 test images. **Delete it at the end.**

The design also has an uncommitted editing transaction open (`8817447517600107936`). It holds nothing useful; cancel it or let it expire.

## Decisions agreed with you

- **Paper:** A4 portrait, 794 × 1123 px (1 mm = 3.7795 px).
- **Building and city cards:** single-sided, no back. **You will supply new city designs** from the "five cities" chat session, so don't rebuild the current building cards until they arrive.
- **Resource cards:** single-sided, full A4 sheets per resource.
- **Event cards:** rebuilt as **sharp text** (the original image is about 85 DPI). The back is the existing question-mark image, printed double-sided.
- **Banknotes:** a full A4 sheet per value, double-sided. Each existing image already holds both sides: "200" (Western digits) and "٢٠٠" (Arabic digits). Put one side on the front sheet and the other on the back sheet, lined up.
- **Currency word on the events:** "أوإص". Keep it exactly as written.

## Planned layout (all sheets centred, 3 mm gaps between cards, crop marks in the margins)

| Sheet | Item | Size | Per A4 | Grid | Sides |
|---|---|---|---|---|---|
| Cities | building or city cards | 63 × 84 mm (238.1 × 317.5 px) | 9 | 3 × 3 | front only |
| Events: front | 9 event cards | 63 × 88 mm (238.1 × 332.6 px) | 9 | 3 × 3 | front |
| Events: back | `?` back ×9 | 63 × 88 mm | 9 | 3 × 3, mirrored | back |
| Resources ×5 | الطاقة, الطعام, الطوب, الخشب, الحديد | 44 × 44 mm (166.3 px) | 24 | 4 × 6 | front only |
| Money ×6 values | 10, 20, 50, 100, 200, 500 | 100 × 50 mm (378 × 189 px) | 10 | 2 × 5 | front + back sheet each |

Grid maths for 63 × 84 cards: block = 737 × 975 px, so left = 28.5 px and top = 74 px.
Grid maths for 63 × 88 cards: block = 737 × 1020.5 px, so left = 28.5 px and top = 51 px.

**Double-sided rule:** the back sheet uses mirrored columns: `left_back = 794 - left_front - width`. Print with **"Flip on long edge"**.

## Asset IDs

- **Event back (? design):** `MAHdh-AVh4o` (490 × 689 px, about 200 DPI at card size; fine)
- **Event cards (old, low-res, do not reuse):** `MAHdh-v0Z_k`
- **Resource images:**
  - `MAHdh1Fr5Ws`: الطاقة + الطعام in one image, 1200 × 593 px
  - `MAHdh_L1bzo`: الخشب + الحديد in one image, 1191 × 592 px
  - `MAHdh-a7MhM`: الطوب, 600 × 601 px
  - The combined images still need cropping into single tiles.
- **Banknote images** (mockups with a title, "Front" / "Back" labels and drop shadows):

  | Value | Asset ID |
  |---|---|
  | 500 | `MAHdiaqJsiw` |
  | 200 | `MAHdiS39OkM` |
  | 100 | `MAHdiRQNqGg` |
  | 50 | `MAHdibplCVY` |
  | 20 | `MAHdic-6aoI` |
  | 10 | `MAHdibjxW3M` |

  The 20/10 mapping is from page position; verify it. In each image, the front is at about x 3.9–48.6 % and the back at about 51.4–96.1 %, both at about y 30.9–68.4 %. These are rough; measure precisely before cropping. Canva reports these assets as **owned by another account**, so previews of pages containing them fail in the edit tool. The saved-page preview (`read-design` thumbnails) still works.
- **Icon sprite (apple, energy, iron, wood, brick):** `MAHdiLlPIro`. Recycle icon: `MAHdiTpEckY`.
- **Old building art:** 864 × 1152 px (3:4, about 350 DPI). The two wind cards are 844 × 1184.

## Event card texts (transcribed from the image; proofread before printing)

Header on each card: **حدث**

| # | Body | Effect (colour) |
|---|---|---|
| 1 | روبوت المركبة الفضائية بتاعته عطلت ووقع عندنا علي الكوكب، محتاج يصلحها علشان يعرف يروح | محتاجين ١ حديد + ٣٠ أوإص من كل مدينة (red) |
| 2 | حصل زلزال عمل ضرر كبير في محطة الطاقة المركزية للكوكب، محتاجة اصلاح ضروري | محتاجين ١ طاقة + ٤٠ أوإص من كل مدينة (red) |
| 3 | في قافلة تبرعات عدت علي الكوكب بتاعنا وبتسال لو تقدر تساعد المحتاجين ؟ | كل مدينة تتبرع بمبلغ (red) |
| 4 | حصلت سيول عملت مشاكل في الطرق والبنية التحتية للكوكب، محتاجين نصلحها !! | محتاجين ٥٠ أوإص من كل مدينة (red) |
| 5 | وكالة الانجاز الفضائية محتاجة فلوس علشان تكمل القمر الصناعي بتاعنا وينطلق في الفضاء | محتاجين ٤٠ أوإص من كل مدينة (red) |
| 6 | عمال المناجم قابلهم صخرة كبيرة عطلت الشغل واحتاجو آلة قطع كبيرة عشان يكسروها | محتاجين ١ حديد + ١ طاقة + ٢٠ أوإص من كل مدينة (red) ⚠️ the original says "اطاقة"; I assumed it means "١ طاقة" |
| 7 | في جفاف في الانهار خلي انتاج المزارع يقل ال round دي | انتاج الاكل يقل ١ اكل من كل مزرعة (red) |
| 8 | نزل مطر فالشجر والمزارع كبروا أسرع | انتاج الخشب والاكل يزيد ١ (green) |
| 9 | الجو صافي والسماء مفيهاش غيوم انهردة، محطات الطاقة خزنت طاقة اكتر | انتاج محطات الطاقة الشمسية يزيد ١ (green) |

Planned front style: white card with a thin dark rounded border, a dark navy header band (matching the `?` back) with "حدث" in white, bold black body text centred, and the effect line in red (#E02020) or green (#1E8C3A).

## ✅ Done

1. Read and analysed the original design: content, sizes, image resolution and problems.
2. Got your decisions on events, banknotes, quantities and backs.
3. Made the working copy `DAHdy56xYAQ`.
4. Confirmed that **A4 pages can be added inside the copy**. The page-resize feature is blocked on the free plan, and that block doesn't matter for this approach.
5. Confirmed that **elements copy across pages** (`duplicate` with the target `page_id`), keeping their crops and fonts.
6. Transcribed all 9 event texts (above).
7. Measured rough banknote and resource tile positions.

## ⏳ Not done yet (in order)

1. **Get the new city designs** from the "five cities" session. Upload them to Canva and note their media IDs.
2. **Cities sheets:** place cities at 63 × 84 mm, 9 per A4, with crop marks. If a city card has overlays (icons, numbers), copy them from page 1 and scale them by `238.1 / art width`.
3. **Events front sheet:** build 9 text cards (spec above).
4. **Events back sheet:** 9 × `MAHdh-AVh4o` at 238.1 × 332.6 px, mirrored grid, plus a navy rectangle behind the grid so cutting errors don't show white.
5. **Cropping:** test `crop_media({locator_id, top, left, width, height})` on test page 5. This call was interrupted before it ran, so how it behaves is still unknown. If it can't crop, fall back to cropping the images in the Canva editor by hand, or re-uploading single-tile versions of the images.
6. **Resources:** 5 sheets with 24 tiles each.
7. **Money:** 6 values × (front sheet + mirrored back sheet) = 12 pages, 10 notes per sheet.
8. Add crop marks to every sheet. They're short grey lines (0.5 pt, #999999) in the margins, lined up with each cut edge.
9. Delete the old pages 1–4 and the TEST page. Rename the design to "لعبة المدينة - الحريفة (طباعة A4)".
10. **You download it yourself:** in Canva, Share → Download → **PDF Print**, crop marks and bleed off (the crop marks are already on the sheets), all pages. The Canva connector can't export it for you: Canva answers "Not allowed".

## Printing tips

- Use 250–300 gsm card stock for cards and 120–160 gsm paper for money.
- Double-sided sheets: print **one test sheet first** and hold it against a light to check the front and back line up. Then use "flip on long edge".
- Print at "Actual size / 100 %", not "Fit to page".
