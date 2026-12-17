# Deciphering Autoimmune

Plain-English educational guide to autoimmune conditions. Static site (HTML, CSS, vanilla JS) hosted on Vercel.

## Run locally
    npm start        # serves the folder with `npx serve`

## Deploy
Push to the connected GitHub repo (Vercel deploys automatically) or run `npm run deploy`.

## Where things live
- `script.js` : the condition data (`diseases` array), card grid, detail modal, theme toggle.
- `enhanced-search.js` : header search dropdown. On pages without the condition grid it sends visitors to `/conditions?q=...`.
- `styles.css` : all styling, light and dark themes.
- `vercel.json` : clean URLs, security and cache headers.
- `sitemap.xml` : update `<lastmod>` when a page changes.

## Editing conditions
Add or edit objects in the `diseases` array in `script.js`. Names in `related` must match another condition's `name`
(or an entry in `RELATED_ALIASES`); anything else is shown as plain text instead of a link.
