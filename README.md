# ATLAS Chattogram · Community Issue Map

A modern, dependency-free web demo where people **click the map, drop a red or yellow pin, and describe a problem** — a flooded underpass, a blocked road, a clogged drain, a power outage. Others can **confirm** it ("I see this too"), **post updates**, or **mark it resolved**.

> **Honest scope:** this is a portfolio prototype. It is **not real-time**, has **no backend**, and is **not connected to any authority**. Reports live only in the visitor's own browser (`localStorage`). The 10 sample reports are **fictional**, placed near well-known Chattogram areas for demonstration. Do not use it for safety decisions.

<!-- Add a screenshot or GIF here after you run it:  ![demo](docs/demo.gif) -->

## Features
- **Click-to-report:** use **＋ Report issue**, or just click anywhere on the map and choose *Report an issue here*.
- **Red / yellow severity** (Critical vs Warning), five categories (flood, road, drain, power, other). Resolved reports turn green.
- **Report details:** confirm counts (once per browser), update timeline, resolve / reopen, copy a deep link (`#report=…`), delete your own reports.
- **Smart map:** pan, wheel / pinch zoom, keyboard controls, animated fly-to, marker **clustering**, three basemaps (Dark, Streets, Satellite), "jump to area" menu, "find my location".
- **Sidebar:** live stats, search, category / severity / status filters, sorting.
- **Export / Import JSON** to move reports between browsers (imports are validated and sanitised).
- **Responsive** (desktop sidebar, mobile bottom sheet), keyboard accessible, `prefers-reduced-motion` aware.
- **Safe by design:** all user text is rendered with `textContent` (no `innerHTML`), inputs are validated and length-limited, imports are sanitised, reports are restricted to the Chattogram area.
- **Graceful fallbacks:** if map tiles can't load you get a clear warning and the app keeps working; if `localStorage` is blocked it falls back to memory.

## Run it
No build step, no API keys, no installs.

**Option A:** open `index.html` in your browser.

**Option B (recommended):** serve the folder
```bash
python -m http.server 8080      # then open http://localhost:8080
# or:  npm start
```

## Deploy free on GitHub Pages
1. Create a GitHub repo and push these files to the `main` branch.
2. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.
3. Your demo goes live at `https://<your-username>.github.io/<repo-name>/`.

## Project structure
```
index.html          page shell
css/style.css       design system + responsive layout
js/geo.js           Web-Mercator maths + marker clustering
js/store.js         data layer: validation, localStorage, filters, import/export
js/map.js           custom slippy-map engine (tiles, pan, zoom, pinch, fly-to)
js/app.js           UI wiring (panels, forms, markers, filters)
data/seed.js        10 fictional sample reports
tests/              unit tests (Node) + end-to-end tests (Playwright)
```

## Tests
```bash
npm test                                   # 21 unit tests (Node 18+; no dependencies)
pip install playwright && playwright install chromium
npm run test:e2e                           # 19 browser tests (map tiles are stubbed, so it runs offline)
```
The end-to-end suite covers loading, clustering, drag / wheel / button / keyboard navigation, map bounds, all filters, report details (confirm, update, resolve, deep link), the full report flow with validation and persistence, the quick-add chip, outside-area rejection, basemap switching, tile-failure fallback, export / import (including hostile files), reset, geolocation, mobile layout and blocked storage.

## Data model
```json
{ "id": "r_…", "lat": 22.359, "lon": 91.8215, "category": "flood|road|drain|power|other",
  "severity": "red|yellow", "status": "open|resolved", "title": "…", "description": "…",
  "author": "…", "createdAt": "ISO", "updatedAt": "ISO", "confirms": 0,
  "updates": [{ "text": "…", "author": "…", "at": "ISO", "type": "note|status" }],
  "demo": false, "mine": true }
```

## Map data & attribution
Map tiles load live from third parties and are subject to their terms; attribution is shown on the map.
- Dark / Streets: © OpenStreetMap contributors, © CARTO.
- Satellite: Imagery © Esri, Maxar, Earthstar Geographics.

For any commercial or high-traffic deployment, review each provider's current usage terms (or host your own tiles / use a provider with an API key).

## Known limitations
- Data is per-browser: nobody else sees your reports, and clearing site data removes them.
- No accounts or moderation; "confirm once" is enforced per browser only.
- Sample report coordinates are approximate.

## Ideas for next steps
- Shared backend (e.g. Supabase / Firebase / a small API) so reports are visible to everyone, with moderation.
- Photo attachments, report expiry, and an admin view.
- Real OpenStreetMap roads/drains overlay and a rainfall-to-waterlogging model (see the larger ATLAS simulation project).

## License
MIT — see `LICENSE` (replace "Your Name").
