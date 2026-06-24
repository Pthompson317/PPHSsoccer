# Soccer Tracker PWA

A progressive web app for tracking soccer player physical tests and net performance change.

## Files
- `index.html` — the full app
- `manifest.json` — makes it installable as a phone app
- `sw.js` — service worker for offline support
- `icon-192.png` / `icon-512.png` — app icons

---

## Deploy to GitHub Pages (free, takes ~5 min)

1. Go to https://github.com and sign in (or create a free account)
2. Click **+** → **New repository**
3. Name it `soccer-tracker` (or anything you like)
4. Set it to **Public**, click **Create repository**
5. Click **uploading an existing file**
6. Drag all 5 files into the upload area: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`
7. Click **Commit changes**
8. Go to **Settings** → **Pages** (left sidebar)
9. Under "Branch", select `main` → `/ (root)` → click **Save**
10. Wait ~60 seconds, then your app is live at:
    `https://YOUR-USERNAME.github.io/soccer-tracker/`

---

## Install on your phone

**iPhone (Safari only):**
1. Open the URL above in Safari
2. Tap the **Share** button (box with arrow)
3. Scroll down and tap **Add to Home Screen**
4. Tap **Add** — it appears on your home screen like a real app

**Android (Chrome):**
1. Open the URL in Chrome
2. Tap the **three-dot menu** (⋮)
3. Tap **Add to Home Screen** or **Install app**
4. Tap **Install**

---

## Features
- Track 25+ physical metrics per player
- Net performance change chart between sessions
- Leg asymmetry detection (flags >15% difference)
- Wellness alerts for high fatigue/soreness
- HR recovery monitoring
- Works offline once installed
- Dark mode support
- Data stored locally on device (private)

---

## Deploy to Netlify (alternative, even easier)

1. Go to https://netlify.com → sign up free
2. Drag the entire folder onto the Netlify dashboard
3. Done — instant live URL, no account setup needed beyond signup
