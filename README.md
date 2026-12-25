# 🎬 Aplex Cinema

**Offline-first, AI-powered movie & series browser with zero-ad playback and official mobile downloads.**

> Release-only repository — **no app source code is included here.**  
> No account needed • Optional Aplex Cloud sync • No tracking/ads SDKs • On-device playback

---

## 📥 Download Latest Release

| Version | Build | APK | Size | Date |
|---------|-------|-----|------|------|
| **v1.0** (`Latest`) | 43 | [Aplex.apk](https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/download/v1.0/Aplex.apk) | 3.14 MB | 25 Dec 2026 |

- **SHA-256:** `a8035ea7cf27cfa123f6868e00bd28b107e446d76b883914512eb6f6c86e1da4`
- **Signing cert SHA-256 (V3.0):** `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32`
- **Package:** `com.aplex` · **Android:** 7.0+ (`minSdk 24`)
- **Release page:** https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/tag/v1.0

> Built with `versionCode = 43` and the same V3.0 signing key so devices on earlier builds (`v1.15.12+`) update cleanly in place without losing Watchlist, History, or settings. Devices coming from `v1.11.0` or earlier should uninstall the old app once before installing `v1.0`.

---

## ✨ What's in v1.0

| Feature | Description |
|---------|-------------|
| 📥 **Official Mobile Downloads** | Detail top-right Download button & sheet: direct MP4/MKV/WebM files use Android `DownloadManager`; unsealed HLS VOD streams (with optional `AES-128` decryption) save via `MediaStore.Downloads` into `Downloads/Aplex/` with real system notifications and per-episode download buttons |
| 🎬 **4-Page 3D Onboarding** | Swipeable Liquid Glass card deck with perspective parallax, tap-to-fan welcome cards, tap-to-flip discover deck, living mini-player mockup, spotlight/bokeh atmosphere, glass shimmer sweep, Back/Skip/tappable progress pills, and animated consent card |
| 🖼️ **Clean Single-Fade Detail Hero** | Shows a clean dark scrim + centered loading orb while loading, then fades in the real wide backdrop **once** (no double-banner flash). Falls back to a soft ambient poster glow only when a title lacks or fails a wide banner |
| 🔍 **Smart Discover & Multi-Filter** | Search with live JSON API results, multi-filter sheet (type/language/genre/year/rating), auto-correct spelling, voice search, mood chips, Surprise Me, and 16 provider/category feeds (14/16 accelerated via fast JSON API) |
| 🤖 **On-Device Taste AI** | "AI Picks For You" (Home), "More Like This" (Detail), and smart Continue Watching ordering — learned strictly on-device with shelves staying visible across endless scroll |
| 🎚️ **Uniform Player Dock & Pro Controls** | Sleek 34dp elongated horizontal stadium pills snapped edge-to-edge (zero clipping, zero dead gaps), swipe-to-seek, hold-`2x` speed, real PiP Play/Pause/`±10s` controls, external `.srt`/`.vtt` subtitles, persisted speed/aspect & audio/sub preferences, 3s server auto-failover, 5s cancellable Next Episode countdown, sleep timer, and screen lock |
| 🛡️ **Zero-Ad Shield V2** | Blocks known ad networks, pop-unders, casino/push cards, Telegram links, and fake APK banners at network and DOM level |
| 🔄 **Self-Healing Backend** | Auto-probes approved catalog mirrors and falls back cleanly when a mirror fails |
| 📡 **Offline Catalog Sync** | On-device sync engine for all 16 feeds with Wi-Fi-only mode, retry of failed feeds, cache size/clear, and an edge-to-edge paged provider status slider (exact whole pills per line + live auto-follow) |
| 🕘 **Watchlist & 1,000-Title History** | Watchlist filter/sort + Clear All, 1,000-title History with per-item remove + Undo snackbars, resume progress bars, and clickable Genre/Director chips |
| 🌑 **Themes & Accessibility** | Liquid Glass dark UI, AMOLED pure black theme, text-size presets, Reduce Motion (skips decorative infinite transitions & orb spinning), Haptics toggle, and launcher shortcuts |
| ⏳ **Real Splash & Themed Icon** | Circular-masked `576×576` RGBA splash icon matching `#0C1117` seamlessly across Android 7–16, plus an Android 13+ monochrome themed icon |
| ☁️ **Optional Aplex Cloud (Worker v15)** | Free opt-in sync across devices (watchlist, history, progress, settings), cloud backups/restore, device list, profile endpoints (max 10/user), and full account deletion — no account required |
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
  - `POST_NOTIFICATIONS` *(optional, Android 13+)* — download progress & completion notifications
  - `WRITE_EXTERNAL_STORAGE` *(Android 7–9 only, `maxSdkVersion="28"`)* — saving downloads into `Downloads/Aplex/`
  - `REQUEST_INSTALL_PACKAGES` — in-app APK update installation with signature verification

---

## 📄 Repository Policy & License

**Proprietary — Release-Only Repository.**  
This public repository contains **only** the signed release APK (`Aplex.apk`), documentation, and audit reports. **Zero application or backend source code, signing keys, or credentials are stored here.**

- Detailed verification and audit notes: [AUDIT_REPORT.md](AUDIT_REPORT.md)
- Product overview: [PRD.md](PRD.md)
- Service endpoints overview: [API.md](API.md)
- Support: `hii.binodthalal@gmail.com`
