# apurvwork.works — Apurv Singh portfolio

Plain HTML/CSS/JS, no build step. Served by GitHub Pages from `main` (custom domain in `CNAME`).

- `index.html` — page structure and copy
- `styles.css` — all styling (colours and fonts are variables at the top)
- `script.js` — gallery data (`DATA.galleries`) + menu, gallery and lightbox logic
- `images/gallery/<collection>/` — one folder per project or photo collection

To add a project: put images in a new folder under `images/gallery/`, add an entry to `DATA.galleries`, `DATA.titles` and `DATA.kickers` in `script.js`, and add a card with `data-gallery="<folder>"` in `index.html`.

The previous site is kept on the `backup-chatgpt-site` branch.
