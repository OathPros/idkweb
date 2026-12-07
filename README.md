# Design Hub

Static, dependency-free starter library. Open `index.html` directly or deploy the folder to a static host (GitHub Pages, Cloudflare Pages, etc.). The report itself has all CSS, artwork and demo code inline; only its back-to-library link requires the accompanying index.

## Structure

- `index.html`: searchable catalogue with category and technology filters
- `reports/advanced-web-interactions.html`: field note 001, with 10 interactive studies
- `assets/hub.css`: shared hub styling
- `assets/cover.svg`: cover artwork for the first report
- `catalogue.json`: editable metadata catalogue
- `assets/catalogue.js`: browser-ready copy of the catalogue; permits local `file://` browsing without fetch/CORS

## Adding a report

1. Copy the report as a starting template, replace the contents and assign a new unique slug.
2. Save it under `reports/` and add artwork under `assets/` if required.
3. Add an entry to `catalogue.json`. Each report has an id, title, description, category, tags, date, difficulty, demoCount, source, url and optional cover. `techniques` contains searchable subtopics (id, title, trigger, category, difficulty, impact, utility).
4. Regenerate `assets/catalogue.js` from the JSON using the included command:

```sh
python -c "from pathlib import Path; Path('assets/catalogue.js').write_text('window.DESIGN_CATALOGUE = '+Path('catalogue.json').read_text()+';\n', encoding='utf-8')"
```

The report also embeds a JSON metadata record for future catalogue automation. To avoid duplicate data, a later build script can derive the catalogue directly from report metadata.

## Demo scope

The original Instagram Reel could not be inspected. The supplied transcript is the conceptual source; the report links to it. Demos are original, simplified Canvas/DOM studies, not copies of the creator's code. Liquid distortion, particle portrait, depth parallax and dither effects use CPU/Canvas approximations rather than production GPU shaders or ML-generated depth maps. No external libraries, image downloads or API keys are needed. Accessibility guidance is not a formal compliance audit.
