# CLAUDE.md — Batch Docket Generator

Context for Claude (and humans) working on this project. Read this first before making changes.

## What this is

A single-file web tool that generates concrete **batch dockets** in the style of a
SCHWING Stetter **MCI 70 N Control System Ver 3.0** "Docket / Batch Report / Autographic
Record". The operator enters a few header fields and a recipe; the tool generates the
per-batch material rows with realistic variation and produces a printable docket plus a
matching Excel file.

Original reference came from real plant PDFs and an Excel template
(`Batch_Sheet_SSI_CP30-1.xlsx`) used by the plant. The look and the generation maths are
reverse-engineered from those.

## Architecture (important)

- **Everything lives in `index.html`.** One file: HTML + CSS + inlined ExcelJS library +
  the application JavaScript. No build step, no framework, no backend, no package install.
- Deploy = drop the single file on any static host (it must be named `index.html`).
- The file is ~950 KB because the **ExcelJS** library (`exceljs.min.js`) is inlined as a
  `<script>` block so the tool works offline and nothing is loaded from a CDN (CDN scripts
  get blocked in some sandboxes).
- There used to be an `html2pdf` library inlined too; it was **removed** because its
  canvas rendering got blocked in restricted environments. PDF is now produced by the
  browser's native print (`window.print()`), which is reliable and needs no library.

## How generation works

Two derived rules, both taken from the plant template:

1. **Number of batches** `N = round(batchedQty / mixerCapacity)`. Each batch is one row.
2. **Total Set Weight** = `target × N` per material. **Total Actual Weight** = sum of the
   generated rows.

Each generated cell uses the template's own formula:

```
actual = target × (base + random() × spread)      // spread default 0.02
```

`base` is a **per-material multiplier** that deliberately biases some materials. These come
straight from the `=RAND()*target*0.02 + target*BASE` formulas in the plant's xlsx:

| material | base | note                         |
|----------|------|------------------------------|
| 20MM     | 1.00 | ~on target                   |
| SAND     | 0.99 | slightly under               |
| CDUST    | 0.99 |                              |
| 10MM     | 1.03 | runs HIGH (real plant drift) |
| CEM1     | 1.03 | runs HIGH                    |
| CEM2     | 1.00 |                              |
| WATER    | 0.99 | slightly under               |
| SILICA   | 1.00 |                              |
| ADM1     | 0.99 |                              |
| ADM2     | 1.00 |                              |

If `target === 0` the cell stays 0. Aggregate/cement/water are integers; admixture is 2 dp;
moisture is shown to 1 dp and is constant per docket (operator input).

## Where to change things (all near the top of the app `<script>`)

- **`MATS` array** — material columns, decimals, and the `base` multiplier. Edit a `base`
  here to change how a material drifts.
- **`RECIPES` object** — preset recipes (code, number, per-batch target weights). Add new
  mixes here. M20/M40/M25 are seeded from the reference sheets.
- **`LOGO` constant** — the SCHWING logo as a base64 data-URI (used in the docket and
  embedded into the Excel).

## Output paths

- **Docket preview** — rendered HTML in the right pane (`render()`), styled to match the
  template: Century 16pt bold title, Arial body, borderless table.
- **Save as PDF** — `savePdf()` calls `window.print()`. Print CSS hides the input panel and
  prints only `.sheet` on A4.
- **Download Excel** — `saveExcel()` builds a styled workbook with **ExcelJS**, mirroring
  the template (fonts, merges, number formats, A4 page setup) so File → Save As → PDF from
  Excel is one click.

## Layout decisions already made (keep these unless asked)

- Column grouping uses the correct SCHWING grouping: **Aggregate** spans 20MM…10MM,
  **Cement** spans CEM1/CEM2 (the reference xlsx mis-merged this; we fixed it).
- A rule line sits **under the target row** and **above Total Set Weight**.
- Blank row after Batch End Time.
- Meta labels: time rows (Batch Date/Start/End) are one colon-alignment group; the lower
  block (Batch Number…Batcher Name) is a second group with colons aligned further right.
- Right panel (Plant Serial No / BATCHED QTY / MIXER CAPACITY) is separated from the left
  by a gap; values aligned in a column. "Plant Serial No:" label is bold; BATCHED QTY and
  MIXER CAPACITY are not bold.

## Working conventions for future edits

- **Keep it a single self-contained `index.html`.** Don't split into multiple files or add
  a build step unless explicitly asked.
- After editing the Excel builder, **verify visually**: write a small node script that
  reproduces `saveExcel`, run it, `soffice --headless --convert-to pdf`, then rasterise with
  `pdf2image` and look at the page. Guessing at spreadsheet layout has caused several
  wrong iterations — render and check.
- Validate the app script with `node --check` after edits.
- The in-chat artifact preview blocks file downloads and print. Always test by opening the
  file as a real web page (or deployed).

## Open decisions / TODO (v2 candidates)

- **Excel: fixed values vs live `=RAND()` formulas.** Currently the Excel stores the
  generated numbers as fixed values (always matches the PDF). The original template used
  live RAND formulas that re-randomise on open. Decide which the plant wants.
- Per-recipe multipliers (different mixes may drift differently).
- Persist user-added recipes (currently in-memory; could use localStorage on the deployed
  site — note: localStorage is blocked only inside the chat preview, fine once deployed).
- Optional ruled (full-border) table style toggle.
