# StravaGo 🏃 — Activity Tracker PWA

A full-featured fitness tracking app inspired by Strava.  
**Real GPS · OpenStreetMap · Installable PWA · Works Offline**

---

## 🚀 Deploy ke GitHub Pages (5 menit)

### Step 1 — Upload ke GitHub
1. Buka [github.com](https://github.com) → Login
2. Klik **"New repository"**
3. Nama repo: `stravago` (atau apapun)
4. Set ke **Public**
5. Klik **"Create repository"**

### Step 2 — Upload Files
Upload semua file ini ke repo:
```
index.html      ← App utama
sw.js           ← Service Worker (offline)
manifest.json   ← PWA config
icon-192.png    ← App icon (buat sendiri atau skip)
icon-512.png    ← App icon besar (bisa skip)
README.md       ← Ini
```

Cara upload: klik **"uploading an existing file"** di halaman repo → drag & drop semua file.

### Step 3 — Aktifkan GitHub Pages
1. Di repo → klik **Settings**
2. Scroll ke **"Pages"** (sidebar kiri)
3. Source: **"Deploy from a branch"**
4. Branch: **main** → folder: **/ (root)**
5. Klik **Save**

### Step 4 — Buka di HP! 🎉
URL kamu akan jadi:
```
https://USERNAME.github.io/stravago/
```
(Tunggu ~2 menit setelah deploy)

---

## 📱 Install sebagai App di HP

### Android (Chrome):
1. Buka URL di Chrome
2. Tap menu `⋮` → **"Add to Home Screen"**
3. Tap **"Install"**

### iPhone (Safari):
1. Buka URL di Safari
2. Tap tombol **Share** (kotak dengan panah atas)
3. Scroll → **"Add to Home Screen"**
4. Tap **"Add"**

---

## ✨ Fitur

| Fitur | Status |
|-------|--------|
| 🛰️ Real GPS Tracking | ✅ navigator.geolocation |
| 🗺️ Peta OpenStreetMap | ✅ Leaflet.js |
| 📱 Install sebagai App | ✅ PWA |
| 📶 Offline (cached tiles) | ✅ Service Worker |
| 👤 Custom nama & avatar | ✅ Onboarding screen |
| 💾 Data tersimpan lokal | ✅ localStorage |
| 📊 Activity Feed | ✅ |
| ⚡ Segments & Leaderboard | ✅ |
| 📈 Training Plan & Stats | ✅ |
| 🏆 Challenges & Trophies | ✅ |
| 🔗 Share profil | ✅ Web Share API |

---

## ⚠️ Catatan GPS

- GPS bekerja di **HTTPS** (GitHub Pages sudah HTTPS ✓)
- GPS **tidak bekerja** di `file://` lokal
- Saat pertama buka, browser akan minta **izin lokasi** → tap **Allow**
- Indoor GPS mungkin tidak akurat

---

## 🛠️ Tech Stack
- Vanilla HTML/CSS/JS (no framework)
- [Leaflet.js](https://leafletjs.com/) — maps
- [OpenStreetMap](https://www.openstreetmap.org/) — map tiles
- Service Worker API — offline support
- Web App Manifest — PWA installable
- navigator.geolocation — real GPS

---

Made with ❤️ — Share the link with friends!
