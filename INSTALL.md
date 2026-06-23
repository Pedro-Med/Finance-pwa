# Install Finance Tracker on Android

This is a PWA (Progressive Web App). It installs from Chrome — no Play Store, no APK.
It runs fullscreen, works offline, and stores your data on the device.

## Why hosting is required
Android Chrome only lets you *install* an app that's served over **HTTPS**. Opening the
file directly (file://) will not show the Install option. Pick one host below (all free).

---

## Option A — Netlify Drop (fastest, ~1 min, no account needed to start)
1. Go to https://app.netlify.com/drop on a computer.
2. Drag the entire `finance-pwa` folder onto the page.
3. It returns a public URL like `https://random-name.netlify.app`.
4. Open that URL in **Chrome on your Android phone**.
5. Chrome menu (3 dots) → **Add to Home screen** / **Install app**. Done.

## Option B — GitHub Pages (free, permanent)
1. Create a GitHub repo, upload the contents of `finance-pwa` (index.html at the repo root).
2. Repo → Settings → Pages → Source: `main` branch, `/root` → Save.
3. Wait ~1 min, open the `https://<you>.github.io/<repo>/` URL in Chrome on Android.
4. Menu → **Install app**.

## Option C — Test on your own computer first
1. In the `finance-pwa` folder run:  `python3 -m http.server 8080`
2. Open `http://localhost:8080` in Chrome (desktop) — install works on localhost too.
3. To open from your phone you still need HTTPS (use Option A or B).

---

## After install
- App icon appears on your home screen; it opens fullscreen like a native app.
- Works fully offline after the first load.
- An "Install" banner also appears in-app when Chrome detects it's installable.

## Your data
- Stored locally in the app (browser storage) on that device. It is NOT in the cloud.
- Back it up: open the app → **Export** (saves a JSON file). **Import** restores it.
- Clearing Chrome's site data / app storage will erase entries — export first.

## Updating the app later
- Re-upload changed files to the same host. Bump `CACHE` in `sw.js` (e.g. `-v2`) so
  the service worker refreshes the cached version.

## Files in this bundle
- `index.html` — the app
- `manifest.webmanifest` — app metadata (name, icons, colors)
- `sw.js` — service worker (offline caching)
- `icons/` — app icons (192, 512, maskable, apple-touch)
