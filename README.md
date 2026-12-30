# 🎬 Aplex Cinema

**Offline-first, AI-powered movie & series browser with zero-ad playback and private in-app downloads.**

> Release-only repository — **no app source code is included here.**  
> Pure-black launch flow • Required Google Sign-In • On-device playback • Zero tracking/ads SDKs

---

## 📥 Download Latest Release

| Version | Build | APK | Size | Date |
|---------|-------|-----|------|------|
| **v1.0.28** (`Latest`) | 72 | [Aplex.apk](https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/download/v1.0.28/Aplex.apk) | 5.47 MB (5.22 MiB) | 30 Dec 2026 |
| v1.0.2 | 46 | [Aplex.apk](https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/download/v1.0.2/Aplex.apk) | 4.00 MB (3.81 MiB) | 27 Dec 2026 |
| v1.0.1 | 45 | [Aplex.apk](https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/download/v1.0.1/Aplex.apk) | 4.00 MB (3.81 MiB) | 27 Dec 2026 |

- **SHA-256:** `7e6ab9d2d05e2888a842871995a21e6508b63b757f50f5a75d9537dc23a3439b`
- **Signing cert SHA-256 (V3.0):** `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32`
- **Package:** `com.aplex` · **Android:** 7.0+ (`minSdk 24`)
- **Release page:** https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/tag/v1.0.28

> Built with `versionCode = 72` and the same V3.0 signing key so devices on `v1.0.2` / build 46 (or earlier `v1.15.12+`) update cleanly in place without losing Watchlist, History, offline downloads, or settings. Devices coming from `v1.11.0` or earlier should uninstall the old app once before installing `v1.0.28`.

---

## ✨ What's in v1.0.28 (Complete Audit & All Fixes)

- **Core, Downloader & Services:** Atomic enqueue/quota/duplicate checks, safer partial-file resume (`>= bytesDownloaded`), `attemptId` ownership guards, HTTP 206 `Content-Range` check, AES-128 `initSegmentKey` + `hasByteRange` handling, suspend-safe subtitle sidecar cleanup, `wifiOnly` background release-check scheduling, notification permission result tracking, UTF-8 boundary-safe crash log truncation, and thread-safe preference migrations.
- **Audio Languages & Parsers:** Strictly 3 core audio choices (**Hindi**, **English**, **Original**); expanded `LANG_ALIAS_GROUPS` + `isKnownLanguageLabel` so non-language words (`Trailer`, `Video`, `The`, `Multi`, `Auto`, `1080p`) never leak into audio pills; preserved `(Original)` suffixes during dedup; `w500` posters / `w780` backdrops; `paIdentityMismatch` clears stale metadata/streams; scoped Wikimedia `User-Agent`; cookie jar domain/expiry/HTTPS matching; safer `AplexAdBlocker` heuristics and Telegram gating.
- **Player, Detail & WebView:** Fixed NetMirror `__aplexCtrl`/quality injection, long-press `2x` speed release, `AtomicLong` CAS in `AplexPlayerBridge`, core-3 audio fallback, full `AudioFocus` duck/transient/gain handling, `ON_STOP` pause outside PiP, video-aspect clamped PiP `Rational`, `reloadPreservingPosition()` & `switchServerPreservingState()`, `volumeDragFrac` accumulator, `TrailerPlayerDialog` WebView leak/fullscreen fix, and per-episode download state (progress/cancel/play/retry) on Detail.
- **UI, Accessibility & Cloud:** 120 Hz refresh-rate support with idle shimmer gating, hardened `UpdatePromptDialog` (cancelable checking, error display, scrollable notes, finite progress), `rememberSaveable` filters/lockout deadline, App Lock confirm PIN + reveal toggle + focus flow, centered Cloud dialogs, `48dp` touch targets & TalkBack semantics, and updated legal/FAQ text.
- **Verified:** `172/172` Android unit tests, `15/15` Cloud Worker tests, `lintRelease` `0` errors (`200` warnings, `0` hints), signed R8 release APK (`-dontoptimize` retained, cert SHA-256 verified).

### Previous Highlights (v1.0.2)

| Feature | Description |
|---------|-------------|
| 📥 **Private In-App Downloads & Background Service** | Dedicated **Settings → Downloads** library & Detail Download sheet — saves direct MP4/MKV/WebM and unsealed HLS VOD (optional `AES-128` decryption) plus `.vtt` subtitle sidecars privately inside app storage (`filesDir/downloads/`), runs up to 2 concurrent active jobs inside a `dataSync` **Foreground Service** with `4 GB` / `512 MB` storage quotas, `Range`/truncated HLS segment resume & notification `Cancel` button, poster artwork in notifications, and zero storage permission required |
| 🔔 **Automatic New Release Alerts & Shortcuts** | Background `JobScheduler` checker (~3 hours, reboot-safe) + real **poster & 16:9 `BigPictureStyle`** notifications when new movies/web series arrive (tap opens title directly, silent baseline seed, respects Mature Filter, no toggle in Settings), plus crisp circular `Discover`, `Watchlist`, and `History` launcher shortcut icons |
| 🎬 **Pure-Black Splash, Google Login & 3-Page Onboarding** | Seamless `#000000` launch sequence: left-to-right `APLEX` gradient wordmark splash (`AplexSplashScreen`), required native Google Sign-In gate (`AplexLoginScreen` via Firebase Auth + Credential Manager), and 3-page editorial onboarding (`OnboardingScreen`, custom 900×900 dark WebP illustrations, `Next` → `Next` → `Got It`) before entering the app; notification permission prompts only after sign-in and onboarding complete |
| 🧱 **Aplex Brand & Semantic Color Palette** | Pure `#000000` OLED canvas and smoked neutral charcoal glass (`#141414` / `#1F1F1F`) with **restored Aplex Amber/Gold (`#F59E0B`)** brand CTAs and **natural semantic icon colors** across every page (green security/privacy/`U`/`G`, sky blue cloud/sync/updates/search, teal downloads/resume/quality, purple help/terms/legal, gold stars/sparkles/`S01`/`UA`, orange warnings/bugs/DMCA, crimson mature ratings & destructive delete) |
| 🧹 **Cleaner Settings, Home & Help UI** | Removed `Appearance & Accessibility` card and redundant `Developer Support` row from Settings; centered all Settings & Help section headers; moved Help & Support close (`×`) button into the top-right of the **Aplex Cinema** hero card; renamed home shelf to **Aplex Picks For You**; gated `UpdatePromptDialog` strictly to the unlocked app state |
| ⏭️ **Next-Episode Autoplay Fix** | Replaced the racing `DisposableEffect` WebView teardown with `AndroidView` `onRelease` cleanup, stale `AplexPlayerBridge` / `onRenderProcessGone` guards, and `autoPlayAfterAdvance` so switching episodes or servers never stays stuck on `"Connecting stream…"` |
| 🖼️ **Clean Single-Fade Detail Hero** | Shows a clean dark scrim + centered loading orb while loading, then fades in the real wide backdrop via one-shot `heroSettleZoom` **once** (no double-banner flash). Falls back to a soft ambient poster glow only when a title lacks or fails a wide banner |
| 🔍 **Smart Discover & Multi-Filter** | Search with live JSON API results, multi-filter sheet (type/language/genre/year/rating), auto-correct spelling, voice search, mood chips, Surprise Me, and 16 provider/category feeds (14/16 accelerated via fast JSON API) |
| 🤖 **On-Device Taste AI** | "Aplex Picks For You" (Home), "More Like This" (Detail), and smart Continue Watching ordering — learned strictly on-device with shelves staying visible across endless scroll |
| 🎚️ **Glass Player & Universal Box-Free Subtitles** | Translucent Liquid Glass center Play/Pause orb, **default-OFF self-healing box-free Compose subtitle engine** across `hls.js` (canonical track keys), CEA-608/708 `NON_NATIVE_TEXT_TRACKS_FOUND`, same-origin `iframe` discovery + CSS injection, paused-seek cue resync, native `MediaPlayer` API 24+/28+ timed/subtitle listeners, offline VOD `.vtt` sidecars, UTF-8/UTF-16/Windows-1252 `.srt`/`.vtt` binary-search lookup (`SubtitleIndex` + `X-TIMESTAMP-MAP`), and cross-origin iframe utility dock with manual subtitle clock & `±0.5s` offset (`2.4dp` rounded dark outline, zero background box by default), proportional **Fit** default on open, `+4 dB` `LoudnessEnhancer` dialogue boost, swipe-to-seek, hold-`2x` speed, real PiP Play/Pause/`±10s` controls, 3s auto-failover, 5s Next Episode countdown, sleep timer, and screen lock |
| 🛡️ **Zero-Ad Shield V2** | Blocks known ad networks, pop-unders, casino/push cards, Telegram links, and fake APK banners at network and DOM level |
| 🔄 **Self-Healing Backend** | Auto-probes approved catalog mirrors and falls back cleanly when a mirror fails |
| 📡 **Offline Catalog Sync** | On-device sync engine for all 16 feeds with Wi-Fi-only mode, retry of failed feeds, cache size/clear, and an edge-to-edge paged provider status slider (exact whole pills per line + live auto-follow) |
| 🕘 **Watchlist & 1,000-Title History** | Watchlist filter/sort + Clear All, 1,000-title History (backed by Room `v3` indexes) with per-item remove + Undo snackbars, resume progress bars, and clickable Genre/Director chips |
| 🌑 **Always-Dark Obsidian UI** | Pure `#000000` canvas, neutral charcoal Liquid Glass surfaces, restored `#F59E0B` Amber/Gold brand accents, semantic icon palette, and launcher shortcuts (`Discover`, `Watchlist`, `History`) |
| ⏳ **Real Splash & Themed Icon** | Pure-black `APLEX` wordmark wipe splash (`AplexSplashScreen`), circular-masked `576×576` RGBA system splash icon matching `#0C1117` seamlessly across Android 7–16, plus an Android 13+ monochrome themed icon |
| ☁️ **Aplex Cloud (Firebase Google Sign-In + Worker + Neon)** | **Required native Google Sign-In** at launch via **Firebase Auth (`aplex-cinema-cloud`) + Android Credential Manager** showing the native **"Choose an account for Aplex"** chooser with Aplex's own icon (zero browser/Chrome popup or passwords in app), verified via Google RS256 JWKS in Cloudflare Worker `aplex-api` and linked in Neon Postgres (`aplex_auth_links`) — syncs watchlist, history, progress, and settings across devices (quiet 24-hour background auto-sync, batched `<= 250` rows / `<= 512 KB` per POST, immediate on manual changes/Sync, LWW future-timestamp clamped), cloud backups/restore, device list, profile endpoints (max 10/user), and full account deletion |
| 📜 **Help, Support & Legal** | Streamlined Liquid Glass Help & Support popup (`v1.0.2` changelog, `×` inside the **Aplex Cinema** card, centered headers), local crash log viewer/clear, and updated `25 Dec 2026` Privacy Policy, Terms of Use, DMCA, and Disclaimer |

---

## 🔐 Privacy, Security & Permissions

- **No tracking or ad SDKs** — network requests go only to catalog/media sources, GitHub release checks, and (when opted in) Aplex Cloud
- **Local-first storage** — Watchlist, History, resume positions, and settings stay on-device in private Room/shared storage; Android cloud backup and device transfer are disabled (`allowBackup=false`)
- **User-data security hardening** — on-device crash logs (`last_crash.txt`) redact Bearer tokens, session cookies, database URIs, emails, and sensitive query parameters before saving; SAF local JSON backup imports are bounded to `4 MB` with recognized-section & URL validation; non-finite numeric settings (`NaN`/`Infinity`) are rejected; LWW sync timestamps are clamped against future-clock tampering; background extractors & own-HLS WebViews block third-party cookies; `Referer`/`Origin` headers are stripped on cleartext HTTP hops; stylesheets/fonts match ad-path patterns
- **Encrypted cloud session marker** — fail-closed Android Keystore **AES-256-GCM** encryption (`encryptStrict`), with volatile-memory fallback instead of plaintext disk writes if OEM Keystore fails; Firebase Authentication persists user identity strictly for on-device Google Sign-In (zero Firebase Analytics/Crashlytics upload)
- **Privacy & Security controls** — 4-digit PIN App Lock (`v3$` salted PBKDF2-HMAC-SHA256 at 210,000 iterations with JCA fallback and persistent brute-force lockout + Change PIN flow), Screen Privacy (`FLAG_SECURE`), mature-content filter, and on-device privacy-safe crash log
- **Hardened Cloud API (`aplex-api`)** — parameterized Neon Postgres queries scoped per authenticated user with composite user/updated-at indexes, atomic `pg_advisory_xact_lock` quota enforcement, `SESSION_TOKEN_RE` cookie extraction + SHA-256 session cache purged on sign-out/account deletion, CSRF origin + `X-Aplex-Client: android` enforcement, strict CORS, rate limiting, security headers (`nosniff`, `no-store`, `no-referrer`, `X-Frame-Options: DENY`), and `authBaseUrl` removed from public `/api/config` *(Note: 30 Dec 2026 Worker hardening changes await deployment via `wrangler deploy` from PC)*
- **Safe URL, DNS & WebView guards** — HTTPS enforced (cleartext only for `*.cloudfront.net` / `*.akamaized.net` media CDNs), `SafePublicDns` DNS-rebinding protection across OkHttp clients, file/content access disabled on WebViews, Safe Browsing enabled, private/loopback/reserved/credentialed URLs blocked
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
