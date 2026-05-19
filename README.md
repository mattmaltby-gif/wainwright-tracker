# Wainwright Tracker — PWA

A mobile-first Progressive Web App to track your 214 Wainwright summits.
Installs on Android (and iOS) as a home screen app, works fully offline,
and saves progress locally on the device using IndexedDB.

---

## Files

```
wainwright-pwa/
├── index.html    ← the entire app
├── manifest.json ← PWA metadata (name, icons, theme)
├── sw.js         ← service worker (offline caching)
├── icon-192.png  ← app icon
└── icon-512.png  ← app icon (large)
```

All five files must be served from the **same folder**.

---

## Hosting (free, 5 minutes)

### Option A — Netlify Drop (easiest, no account needed)

1. Go to **https://app.netlify.com/drop**
2. Drag the entire `wainwright-pwa` folder onto the page
3. Netlify gives you a URL like `https://random-name.netlify.app`
4. Done — open that URL on your phone

### Option B — GitHub Pages (free, keeps history)

1. Create a free account at github.com
2. New repository → name it `wainwright-tracker`, set to **Public**
3. Upload all five files to the repo root
4. Go to **Settings → Pages → Source → Deploy from branch → main / root**
5. Your URL will be `https://YOUR-USERNAME.github.io/wainwright-tracker`

---

## Installing on Android

1. Open the hosted URL in **Chrome**
2. Tap the three-dot menu (⋮) → **Add to Home screen**
3. Tap **Add** — the app icon appears on your home screen
4. Launch it like any app — it runs fullscreen with no browser chrome

---

## Installing on iPhone (iOS)

1. Open the URL in **Safari** (must be Safari, not Chrome)
2. Tap the Share button → **Add to Home Screen**
3. Tap **Add**

---

## How progress is saved

Progress is stored in the browser's **IndexedDB** on your device.
It persists across app restarts and even offline. It is **not** synced
between devices — if you want multi-device sync, a Supabase backend
can be added later.

---

## First launch

The app seeds your progress from the original spreadsheet (119 summits
marked complete). From there, tap any walk to expand it and tap a
summit to toggle it done/undone.
