# Credit Appraisal Memorandum (CAM) redesign: case study

Portfolio case study by Mayuri Patil. This is the **editable source**, a plain static site with no build step.

## Folder structure
```
index.html              ← the whole page: layout + text + interactions
support.js              ← runtime that renders index.html (don't edit)
image-slot.js           ← helper component (don't edit)
assets/los/cam/
  cam-new.png           ← new CAM screenshot
  cam-old.png           ← old CAM screenshot
docs/                   ← PRD and user questionnaire (reference only, not loaded by the page)
```

## Run locally
Opening `index.html` by double-clicking may not load images in some browsers. Serve the folder instead:
```
cd source-site
python3 -m http.server 8000
```
Then open http://localhost:8000. You need an internet connection, because React and Google Fonts load from a CDN.

## Deploy on GitHub Pages
1. Push this folder's contents to the root of a repository.
2. Go to Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
3. The site goes live at `https://<username>.github.io/<repo>/`.

## How to edit

### Replace screenshots
Overwrite `assets/los/cam/cam-new.png` or `cam-old.png` with a new file of the **same name**. To add more images, put them in `assets/` and reference them with `<img src="assets/your-file.png">`.

If a new screenshot has a different layout, the "jump to section" positions may need tuning. Look for `STEPS = [` and `CMP = [` near the bottom of `index.html`. The decimal numbers (e.g. `0.30`) are scroll positions as a fraction of the image height (0 = top, 1 = bottom).

### Edit text
`index.html` has two parts:

1. **Markup** (top, between `<x-dc>` and `</x-dc>`). Fixed headings, paragraphs and cards are written in plain HTML. Search for the text and edit it in place. All styles are inline `style="…"` attributes.
2. **Data and logic** (bottom, inside `<script data-dc-script>` → `class Component`). Repeated content lives here as arrays in `renderVals()`:
   - `affinity`: research sticky-note clusters
   - `jtbd`: jobs to be done
   - `journey`: journey map stages
   - `hmw`: How Might We questions
   - `iaOld` / `iaNew`: information architecture
   - `flowOld` / `flowNew`: task flows
   - `ledger`: time-per-activity bars
   - `NAV`: sidebar sections and groups
   - `OLD` / `NEW`: the "Trace one review" path
   - `STEPS`: Final solution walkthrough
   - `CMP`: before/after question tabs

`{{ name }}` in the markup inserts a value from `renderVals()`. Holes only accept a plain name, never an expression.

### Add a section
1. Copy an existing `<section id="…">…</section>` block, then change its `id` and content.
2. Add `['your-id', 'Your label']` to the right group in `NAV` so it appears in the sidebar.

### Colours
- Primary blue `#3036e8`, with tint `#eceefe` and dark `#2026b5`
- Navy `#11143d`
- Friction red `#e5484d`, with tint `#fdecec`
- Success green `#1a9e5c`
- Amber `#d97706`

To recolour everything, find-and-replace these values across `index.html`.

### Hide the "add" reminder notes
In the logic class, change `showGaps: this.props.showGaps ?? true` to `false`.
