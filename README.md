# Batch Docket Generator

A single-file web tool that generates concrete batch dockets in the style of a
SCHWING Stetter MCI 70 N Control System report. Enter the header fields and a recipe,
and it generates the per-batch material rows, a printable docket, and a matching Excel file.

## Use it

Open `index.html` in any browser (double-click it, or host it). No install, no internet
required after the page loads.

1. Pick a recipe preset and set the per-batch targets.
2. Enter batched qty + mixer capacity (batch count is computed automatically).
3. Fill the docket header.
4. **Generate docket**, then **Save as PDF** (browser print) or **Download Excel**.

## Deploy

It's a static file. Rename to `index.html` (already done) and host it free on Netlify Drop,
Cloudflare Pages, Vercel, or GitHub Pages.

## Developing

See [CLAUDE.md](./CLAUDE.md) for architecture, the generation maths, where to change
recipes/multipliers, and conventions for future edits.
