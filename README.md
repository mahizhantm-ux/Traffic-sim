# Smart Traffic Signal - phone app (prototype)

A phone-installable web app (PWA) that runs the traffic simulation for the DT 1st Review.

**Simulation only. This app is not connected to hardware.** The ESP32 connection is Phase 3.

## Files

- `index.html` - the app (simulation, controls, comparison, cost)
- `manifest.json` - install metadata (name, colours, icons, standalone display)
- `sw.js` - service worker, caches the app for offline use
- `icon-192.png`, `icon-512.png` - app icons

No external files or internet connection are needed to run it.

## Host it (so the phone can open it)

Option A - GitHub Pages (free, HTTPS):
1. Create a new public repository on GitHub, e.g. `traffic-sim`.
2. Upload the contents of this `phone_app` folder to the repository root (index.html, manifest.json, sw.js, both PNGs).
3. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. After a minute the app is at `https://<your-github-username>.github.io/traffic-sim/`.

Option B - any free static host (Netlify Drop, Cloudflare Pages): drag the folder in, and it gives you an HTTPS link.

Service workers need HTTPS (or localhost), so use one of these for offline install. Opening `index.html` straight from a file still runs the simulation, but it will not install or work offline.

## Install on Android (Chrome)

1. Open the HTTPS link in **Chrome**.
2. Tap the **three-dot menu** (top right).
3. Tap **Add to Home screen** (or **Install app**), then **Add**.
4. The "Traffic Sim" icon appears on the home screen. Open it; it runs full screen.

## Install on iPhone (Safari)

1. Open the HTTPS link in **Safari** (it must be Safari, not Chrome).
2. Tap the **Share** button (square with an up arrow).
3. Scroll down and tap **Add to Home Screen**, then **Add**.
4. The icon appears on the home screen.

## Known limits

- The simulation runs in the browser. It does not read the junction's camera, IR sensors or lights.
- Cost total: the component list shows a total of Rs 3,540, but 10% of Rs 3,220 is Rs 322, so the total is **Rs 3,542**. The app shows this and flags it.
