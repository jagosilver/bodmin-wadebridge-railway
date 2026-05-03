# Bodmin–Wadebridge Railway Website — Progress

## Status: COMPLETE

All pages built and saved. The website is fully self-contained in this `website/` folder.
Images are referenced from `../Scans/` (one level up) so the folder structure must remain intact.

## Files Created

| File | Content |
|------|---------|
| `style.css` | All styles — dark nav, period colour-coded headings, image galleries |
| `index.html` | Title page, contents grid, overview images |
| `plan.html` | Plan of Procedure |
| `01-bodmin.html` | Section 1: Bodmin |
| `02-bodmin-dunmere.html` | Section 2: Bodmin – Dunmere |
| `03-dunmere-halt.html` | Section 3: Dunmere Halt |
| `04-dunmere-boscarne.html` | Section 4: Dunmere Junction – Boscarne Junction |
| `05-boscarne-nanstallon.html` | Section 5: Boscarne Junction – Nanstallon Halt |
| `06-nanstallon-halt.html` | Section 6: Nanstallon Halt |
| `07-nanstallon-grogley.html` | Section 7: Nanstallon Halt – Grogley Halt |
| `08-grogley-wadebridge.html` | Section 8: Grogley Halt – Wadebridge |
| `09-wadebridge.html` | Section 9: Wadebridge |
| `appendix.html` | Early 20th Century Photographic Evidence |
| `problems.html` | Problems and Limitations |
| `acknowledgements.html` | Acknowledgements & Bibliography |

## Design Decisions

- All original text preserved verbatim throughout
- Map references styled in amber/brown: `(1840 15 1)` etc.
- Period headings colour-coded: green=1840, blue=1881, red=1907, purple=1998
- Scanned secondary-source images placed in the most relevant section(s)
- Field photo references (numbers like `(1)`, `(2)`) kept as inline text — originals no longer exist
- 20th Century photo references mapped to the closest matching scanned image
- Navigation bar is sticky with section abbreviations
- Prev/Next links at the bottom of every page

## Image Mapping (Scans → Sections)

- `British Railways-Cornwall/` → Sections 01, 03, 04, 05, 06, 07, 09, Appendix
- `The Bodmin and Wadebridge Railway/` → Plan, 01, 04, 09, Appendix
- `The GWR in East Cornwall/` → Plan, 01, 04, 06, 07, 09
- `The Book Of Bodmin/` → Index, 01
- `The Cornwall Railway/` → Index
- `Maps/` → Index, Plan
- `Cornish Guardian/` → Section 09

## To Open

Open `index.html` in any web browser. No server required — all paths are relative.
