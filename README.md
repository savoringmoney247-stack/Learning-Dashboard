# ✦ LearnSpark — Fun Learning Hub PWA

An interactive, installable Progressive Web App for students and parents.
Upload math problems, science questions, brain teasers, stories, blogs, and videos — all in one beautiful, gamified app.

---

## 📁 Files Included

| File | Purpose |
|------|---------|
| `index.html` | Main app — all UI, logic, and styles |
| `manifest.json` | PWA manifest for installability |
| `sw.js` | Service Worker for offline support |
| `icon-192.png` | App icon (192×192) |
| `icon-512.png` | App icon (512×512) |

---

## 🚀 How to Use

### Option A — Local (Desktop/Mobile)
1. Put all files in the **same folder**.
2. Serve with any static server, e.g.:
   ```bash
   npx serve .
   # or
   python3 -m http.server 8080
   ```
3. Open `http://localhost:8080` in Chrome/Edge/Safari.

### Option B — Deploy Online (Recommended for phones)
Upload the folder to any free static host:

- **Netlify**: Drag & drop the folder at [netlify.com/drop](https://netlify.com/drop)
- **GitHub Pages**: Push to a repo → Settings → Pages
- **Vercel**: `npx vercel` in the folder

### Option C — Android Install
1. Open the hosted URL in **Chrome for Android**.
2. Tap the **"⬇ Install App"** button in the header.
3. Or use Chrome menu → *Add to Home screen*.

### Option D — iOS Install
1. Open the URL in **Safari on iPhone/iPad**.
2. Tap the **Share** button (box with arrow).
3. Tap **"Add to Home Screen"**.

---

## ✨ Features

- **8 Categories**: Math, Science, English, Brain Teasers, Stories, Blogs, Videos, General
- **5 Question Types**: MCQ, True/False, Open Answer, Story/Blog, YouTube Video
- **Gamification**: Points, streaks, badges, progress tracking
- **Offline Support**: Works without internet after first load
- **Installable**: Full PWA — installs on Android & iOS home screens
- **Admin-friendly**: Add questions directly in the app, stored locally
- **Search & Filter**: Find any question instantly
- **Demo Questions**: 7 starter questions included

---

## 🎯 Adding Questions

1. Tap the **➕ Add Question** tab.
2. Choose a **Category** and **Type**.
3. Fill in the title, options, correct answer, and explanation.
4. Tap **✦ Publish Question**.

Questions are stored in `localStorage` — they persist across sessions on the same device.

---

## 🔧 Tech Stack

- Pure HTML5 / CSS3 / Vanilla JavaScript
- Web App Manifest + Service Worker (PWA)
- localStorage for persistence
- Google Fonts (Fredoka One + Nunito)
- No frameworks, no dependencies, no build step

---

## 📱 PWA Requirements Checklist

- [x] `manifest.json` with `name`, `icons`, `start_url`, `display: standalone`
- [x] Service Worker registered
- [x] HTTPS (required for install prompt — use a hosted URL)
- [x] Icons: 192×192 and 512×512 PNG
- [x] `theme-color` meta tag
- [x] `apple-mobile-web-app-capable` meta for iOS

---

*Made with ✦ for curious learners everywhere!*
