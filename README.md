# 🎬 Aplex Cinema

**Offline-first, AI-powered movie & series browser with zero-ad playback.**

> No account needed • No tracking • Runs entirely on your device

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🔍 **Smart Search** | Type anything — auto-corrects spelling, shows poster suggestions while typing, learns from your catalog |
| 🤖 **In-Built AI** | "AI Picks For You" (Home), "More Like This" (Detail), smart Continue Watching order — all learned on-device |
| 🔁 **Resume Playback** | Back out of a movie, reopen later → continues exactly where you left off |
| 🛡️ **Zero-Ad Shield V2** | Blocks ad networks, fetch/XHR/beacon/WebSocket calls, pop-unders, casino/push ads, Telegram links, APK downloads — MutationObserver instant sweep |
| 🔄 **Self-Healing Backend** | API down? App auto-probes mirrors, switches to a working backend, falls back to HTML scrape — zero user action |
| 📦 **Endless Scroll** | Home & Search grids auto-append next page so rows always complete — no empty last row |
| 📜 **Recent Searches** | Tap to re-run, swipe to remove, clear all |
| ⚙️ **Settings** | Hide promotional popups, Zero-Ad Shield on/off, Developer Support email |
| 📱 **Update Notifier** | Checks GitHub releases on app start; center popup with "Update Now" when new version available |

---

## 📥 Download

| Version | APK | Date |
|---------|-----|------|
| **1.2.2** (build 5) | [Aplex.apk](https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/download/v1.2.2/Aplex.apk) | 23 Dec 2026 |
| 1.2.1 (build 4) | [Aplex.apk](https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/download/v1.2.1/Aplex.apk) | 23 Dec 2026 |
| 1.2.0 (build 3) | [Aplex.apk](https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/download/v1.2.0/Aplex.apk) | 23 Dec 2026 |
| 1.1.0 (build 2) | [Aplex.apk](https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/download/v1.1.0/Aplex.apk) | 23 Dec 2026 |

> Install the APK directly. Same signing key — updates install over previous build without uninstall.

---

## 🔐 Privacy & Security

- **No network calls for analytics/tracking** — only catalog/media fetches
- **All AI runs offline** — your watch history never leaves the device
- **Encrypted Room database** (SQLCipher) for watchlist/history
- **Network Security Config** enforces HTTPS, pins no certs (public catalog)
- **WebView locked down** — no file access, no JS-to-Java bridge except player telemetry

---

## 🛠 Tech Stack

- Kotlin + Jetpack Compose (Material 3)
- Room + Flow + Coroutines
- OkHttp + headless WebView (DOM bridge)
- HLS.js / native VideoView playback
- R8 / ProGuard minified release (≈ 2 MB)

---

## 📄 License

Proprietary — release-only repository. Source code not included.
