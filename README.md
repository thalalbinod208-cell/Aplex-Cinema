# 🎬 Aplex Cinema

**Offline-first, AI-powered movie & series browser with zero-ad playback and private in-app downloads.**

> Release-only repository — **no app source code is included here.**  
> No account needed • Optional Aplex Cloud sync • No tracking/ads SDKs • On-device playback

---

## 📥 Download Latest Release

| Version | Build | APK | Size | Date |
|---------|-------|-----|------|------|
| **v1.0.1** (`Latest`) | 44 | [Aplex.apk](https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/download/v1.0.1/Aplex.apk) | 3.26 MB | 25 Dec 2026 |

- **SHA-256:** `d4f1850a2562d28034dbbafa62038f05c5ef18c6c4606596e75185d9ea96e6b3`
- **Signing cert SHA-256 (V3.0):** `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32`
- **Package:** `com.aplex` · **Android:** 7.0+ (`minSdk 24`)
- **Release page:** https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/tag/v1.0.1

> Built with `versionCode = 44` and the same V3.0 signing key so devices on `v1.0` (or earlier `v1.15.12+`) update cleanly in place without losing Watchlist, History, offline downloads, or settings. Devices coming from `v1.11.0` or earlier should uninstall the old app once before installing `v1.0.1`.

---

## ✨ What's in v1.0.1

| Feature | Description |
|---------|-------------|
| 📥 **Private In-App Downloads & Background Service** | Dedicated **Settings → Downloads** library & Detail Download sheet — saves direct MP4/MKV/WebM and unsealed HLS VOD (optional `AES-128` decryption) privately inside app storage (`filesDir/downloads/`), runs inside a `dataSync` **Foreground Service** with `Range`/HLS segment resume & notification `Cancel` button so downloads continue when the app closes, poster artwork in notifications, and zero storage permission required |
| 🔔 **Automatic New Release Alerts & Shortcuts** | Background `JobScheduler` checker (~3 hours, reboot-safe) + real **poster & 16:9 `BigPictureStyle`** notifications when new movies/web series arrive (tap opens title directly, silent baseline seed, respects Mature Filter, no toggle in Settings), plus crisp circular `Discover`, `Watchlist`, and `History` launcher shortcut icons |
| 🎬 **Flagship 4-Page Onboarding** | Swipeable 3D Liquid Glass card deck with multi-oscillator seamless `RepeatMode.Reverse` motion (zero jump/restart seam), dual crossing projector spotlights, morphing aurora bloom, optical lens-flare arc, 3-depth parallax bokeh, traveling glass border glint, 3D flip deck, live 5-bar equalizer, comet-trail seekbar, gliding dock highlight, and 16-particle sparkle burst on consent |
| 🧱 **Translucent Glass Footer, Seamless Aurora, Animations & Spacing** | Original translucent Liquid Glass floating bottom nav pill (`0.34f/0.42f/0.54f`) hovering directly over scrolling posters with seamless warm aurora behind the status bar and gesture handle (no flat black strips), double-inset fix via `consumeWindowInsets`, tight `12dp` bottom breathing gap above the dock across all pages (`88dp` shared clearance, `PaginationBar` `bottom = 0dp`, `Detail`/`HelpDialog` `16dp`), GPU animations across all pages/cards/tabs/pills/FAQ/PIN/dialogs (`aplexCardEntrance`, poster fade-in & shared shimmer, bookmark spring morphs, fixed `UpdatePromptDialog` entrance + `AnimatedContent`, all respecting `Reduce Motion`), opaque readable Snackbar/Offline pill/NavigationRail backing, and lossless `768×768` RGB24 PNG brand logo (`drawable-nodpi/ic_aplex_brand.png` + `FilterQuality.High` rendering, `78dp` adaptive icon foreground, exact `#0C1117` match) aligned cleanly high (`top = 0dp`, `bottom = 12dp` gap, `49dp` +2% orb) across Home, Discover, Watchlist, Settings, History, and Downloads |
| 🖼️ **Clean Single-Fade Detail Hero** | Shows a clean dark scrim + centered loading orb while loading, then fades in the real wide backdrop **once** (no double-banner flash). Falls back to a soft ambient poster glow only when a title lacks or fails a wide banner |
| 🔍 **Smart Discover & Multi-Filter** | Search with live JSON API results, multi-filter sheet (type/language/genre/year/rating), auto-correct spelling, voice search, mood chips, Surprise Me, and 16 provider/category feeds (14/16 accelerated via fast JSON API) |
| 🤖 **On-Device Taste AI** | "AI Picks For You" (Home), "More Like This" (Detail), and smart Continue Watching ordering — learned strictly on-device with shelves staying visible across endless scroll |
| 🎚️ **Glass Player, 4-Tier Box-Free Subtitles & Audio** | Translucent Liquid Glass center Play/Pause orb, **default-OFF self-healing 4-tier box-free fixed-size Compose subtitle engine** (`activeSub = -1` until selected, fixed `subIdx` track indexing skipping metadata/chapters, `activeCues` + `tr.cues` timestamp scan + `Hls.Events.CUES_PARSED` buffer + JWPlayer/Video.js DOM fallback, 250ms sync, crisp DPI-scaled rounded dark outline with zero background box by default, exact bottom-center inside visible video frame, size/box toggles for built-in tracks too), proportional **Fit** default on open, clean volume lock + safe `+4 dB` `LoudnessEnhancer` dialogue boost, uniform 34dp horizontal dock pills snapped edge-to-edge, swipe-to-seek, hold-`2x` speed, real PiP Play/Pause/`±10s` controls, 3s auto-failover, 5s Next Episode countdown, sleep timer, and screen lock |
| 🛡️ **Zero-Ad Shield V2** | Blocks known ad networks, pop-unders, casino/push cards, Telegram links, and fake APK banners at network and DOM level |
| 🔄 **Self-Healing Backend** | Auto-probes approved catalog mirrors and falls back cleanly when a mirror fails |
| 📡 **Offline Catalog Sync** | On-device sync engine for all 16 feeds with Wi-Fi-only mode, retry of failed feeds, cache size/clear, and an edge-to-edge paged provider status slider (exact whole pills per line + live auto-follow) |
| 🕘 **Watchlist & 1,000-Title History** | Watchlist filter/sort + Clear All, 1,000-title History with per-item remove + Undo snackbars, resume progress bars, and clickable Genre/Director chips |
| 🌑 **Themes & Accessibility** | Liquid Glass dark UI, AMOLED pure black theme, text-size presets, Reduce Motion (skips decorative infinite transitions & orb spinning), Haptics toggle, and launcher shortcuts |
| ⏳ **Real Splash & Themed Icon** | Circular-masked `576×576` RGBA splash icon matching `#0C1117` seamlessly across Android 7–16, plus an Android 13+ monochrome themed icon |
| ☁️ **Optional Aplex Cloud (Worker v15)** | Free opt-in sync across devices (quiet 24-hour background auto-sync, immediate on manual changes/Sync, toast elevated cleanly above bottom dock), cloud backups/restore, device list, profile endpoints (max 10/user), and full account deletion — no account required |
| 📜 **Help, Support & Legal** | Liquid Glass Help & Support popup (`v1.0`-only changelog), local crash log viewer/clear, SAF local JSON backup export/import, and updated `25 Dec 2026` Privacy Policy, Terms of Use, DMCA, and Disclaimer |

---

## 🔐 Privacy, Security & Permissions

- **No tracking or ad SDKs** — network requests go only to catalog/media sources, GitHub release checks, and (when opted in) Aplex Cloud
- **Local-first storage** — Watchlist, History, resume positions, and settings stay on-device in private storage; Android cloud backup and device transfer are disabled (`allowBackup=false`)
- **Encrypted cloud session cookie** — stored using Android Keystore **AES-256-GCM** encryption
- **Privacy & Security controls** — 4-digit PIN App Lock (salted PBKDF2-HMAC-SHA1 with persistent brute-force lockout + Change PIN flow), Screen Privacy (`FLAG_SECURE`), mature-content filter, and on-device privacy-safe crash log
- **Hardened Cloud API (`aplex-api` v15)** — parameterized Neon Postgres queries scoped per authenticated user, CSRF origin + `X-Aplex-Client: android` enforcement, strict CORS, rate limiting, security headers (`nosniff`, `no-store`, `no-referrer`, `X-Frame-Options: DENY`), and `authBaseUrl` removed from public `/api/config`
- **Safe URL & WebView guards** — HTTPS enforced (cleartext only for `*.cloudfront.net` / `*.akamaized.net` media CDNs), file/content access disabled on WebViews, Safe Browsing enabled, private/loopback/credentialed URLs blocked
- **Permissions:**
  - `INTERNET` & `ACCESS_NETWORK_STATE` — catalog browsing, streaming, updates, optional cloud sync
  - `POST_NOTIFICATIONS` *(optional, Android 13+)* — real-image download, new release, update, and sync notifications
  - `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_DATA_SYNC` / `WAKE_LOCK` — keep active offline downloads running when the app closes
  - `RECEIVE_BOOT_COMPLETED` — reschedule the native 3-hour background New Release `JobScheduler` check after reboot
  - `REQUEST_INSTALL_PACKAGES` — in-app APK update installation with signature verification (includes redirect fallback if GitHub REST API rate-limits)
  - *No storage permission required* — offline downloads stay strictly inside private app storage (`filesDir/downloads/`)

---

## 📄 Repository Policy & License

**Proprietary — Release-Only Repository.**  
This public repository contains **only** the signed release APK (`Aplex.apk`), documentation, and audit reports. **Zero application or backend source code, signing keys, or credentials are stored here.**

- Detailed verification and audit notes: [AUDIT_REPORT.md](AUDIT_REPORT.md)
- Product overview: [PRD.md](PRD.md)
- Service endpoints overview: [API.md](API.md)
- Support: `hii.binodthalal@gmail.com`
