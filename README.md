# Golf R (Mk8) — Night Strip City (`Race` Repo)

This bundle is wired specifically for your separate **`Race`** GitHub Pages repository (`https://mbarnett9122-droid.github.io/Race/`). Do **not** upload these files into `HallowPinesApp` (Hollow Pines uses its own `index.html`, `manifest.json`, and `sw.js`).

## Files Included
- `index.html` — Self-contained game build (7-pin Night Strip City map, freeze-proof BARNEYCORP intro, live R32 v10 intro audio, embedded `Midnight Tarmac Pursuit` soundtrack, all 8 cars/voices, cameras, touch controls, and wheelspin fix).
- `manifest.json` — PWA manifest pointing to `./` (`id: "./index.html"`).
- `sw.js` — Offline cache service worker using the isolated cache `race-nightstrip-v1`.
- `.nojekyll` — Empty file so GitHub Pages serves files directly without Jekyll processing.
- `README.md` — This guide.

## Deploy / Update Steps
1. Open your **`Race`** repo on GitHub (`https://github.com/mbarnett9122-droid/Race`).
2. Extract `Race-Repo-Index-Bundle.zip` and upload all 5 files directly to the root of `main` (replacing older `nightstrip.*` files if you want a clean root, or leaving them untouched).
3. Ensure **Settings → Pages → Build and deployment** is set to **Deploy from a branch → `main` / `(root)`**.
4. Wait ~60 seconds and open **`https://mbarnett9122-droid.github.io/Race/`**.
