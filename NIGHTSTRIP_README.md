# Golf R (Mk8) — Night Strip City (Collision-Free GitHub Pages Bundle)

All files in this bundle are uniquely named so you can drop them straight into the same GitHub Pages repository root alongside **Hollow Pines** (`index.html`, `manifest.json`, `sw.js`, `README.md`) with **zero filename or service-worker cache collisions**:

- `nightstrip.html` — self-contained game (7-pin Night Strip City map, BARNEYCORP intro, live v10 engine audio, embedded `Midnight Tarmac Pursuit` soundtrack)
- `nightstrip-manifest.json` — standalone PWA manifest (`start_url: "./nightstrip.html"`, `id: "./nightstrip.html"`, `scope: "./"`)
- `nightstrip-sw.js` — isolated offline cache service worker (`nightstrip-city-v1`, only manages `nightstrip-*` caches)
- `.nojekyll` — 0-byte file for clean GitHub Pages serving
- `NIGHTSTRIP_README.md` — this guide

## Deploy Alongside Hollow Pines
1. Unzip `GolfR-NightStripCity-GitHub-Pages.zip`.
2. Upload the 5 files above into your existing GitHub Pages repository root (do **not** overwrite Hollow Pines' `index.html`, `manifest.json`, `sw.js`, or `README.md`).
3. Wait ~1 minute for GitHub Pages to publish.
4. Open the game at:
   `https://<your-username>.github.io/<repo-name>/nightstrip.html`
