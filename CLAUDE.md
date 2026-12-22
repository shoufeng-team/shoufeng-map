# 壽豐村冒險地圖 — notes for Claude

Static site (no build step) published with GitHub Pages from `main` / root. Maintainers are community members who mostly use phones and do not code; reply to them in Traditional Chinese, plainly, and flag any wording you change in their content.

- Read `guide.html` (the maintainers' manual, in Chinese) before changing anything; keep it accurate when behaviour changes.
- `index.html` holds all pages, CSS and JS. Data: `data.json` (village boundaries), `osm.json` (OpenStreetMap layers + POIs), `places.json` (site landmarks), `quiz.json`, `img/`, `fonts/` (Cubic 11, OFL).
- Live content comes from the Google Sheet in `const SHEET` (gviz CSV per tab, needs "anyone with the link can view"). Tabs: 地標, 任務, 是非題, 選擇題, 網站設定, 村莊情報 (optional). Any tab that fails or has no valid rows falls back to the built-in data, so the built-in data must keep working.
- Never trust sheet text: escape with `esc()`; photos only `img/…` or `https://`; links only `https://`.
- Categories and pixel icons: `const ICON` / `PAL`. Adding a category also needs the sheet's 類別 dropdown updated by a maintainer.
- Quest progress is stored by quest number (`sf-quests2`); never renumber quests. `AUTO = "q40"`.
- Keep the OpenStreetMap / NLSC / OFL attributions. Only the maintainers' own photos, with faces, plates and personal details blurred.
- After pushing, wait 1–2 minutes and check the live site on desktop and phone widths.
