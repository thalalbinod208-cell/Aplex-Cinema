# Aplex Cinema — Product Overview (v1.0)

**Package:** `com.aplex` · **Public Release:** `v1.0` (`versionCode = 43`) · **Platform:** Android 7.0+ (`minSdk 24`)

## 1. Product Summary

Aplex Cinema is an offline-first movie and series browser with zero-ad playback and private in-app downloads. It does **not** host media; it indexes catalogs from approved mirrors, displays rich detail pages, plays streams inside a hardened player, and lets users save direct video or unsealed HLS VOD streams privately inside app storage (`filesDir/downloads/`). No account is required; Aplex Cloud sync is optional (quietly every 24 hours when signed in).

## 2. Core Flows

1. **Onboarding (4 pages):** Swipeable 3D Liquid Glass card deck with one-shot settled entrance animations (zero endless loops/restarts), non-overlapping cards on every step, opaque stacked discover deck (manual flip), Back/Skip/tappable progress pills, animated consent card, and Reduce Motion + AMOLED support.
2. **Home:** Scrolling logo header + provider strip, tighter hero carousel (auto-advances only while visible and idle), `Continue Watching` and `AI Picks For You` shelves (exact complete row width; stay visible across endless scroll appends), and endless Latest grid.
3. **Discover:** Unified Search + Browse (`Categories`, `Trending`, `Top Rated`, `Collections`), 16 backend feeds (14/16 on fast JSON API), multi-filter sheet (type, language, genre, year, rating), voice search, mood chips, Surprise Me, and pull-to-refresh.
4. **Detail:** Clean single-fade hero backdrop (dark scrim + centered loading orb while loading, real wide banner once, soft ambient poster glow fallback only if missing or failed), top-right Official Download button & bottom sheet, uniform compact pills (`Languages`, clickable `Genres` & `Director`, `Released`, qualities), season filter tabs, episode watch progress + quick download button, cast portraits, trailer link, and `More Like This`.
5. **Private In-App Downloads & Downloads Library:** Dedicated `Settings → Downloads` page with poster thumbnails, quality/subtitle badges, live progress, offline in-app playback, Retry/Cancel/Delete/Clear All, and total in-app storage used. Direct MP4/MKV/WebM and unsealed HLS VOD (optional `AES-128` decryption) save strictly inside `filesDir/downloads/` (never public Downloads or Gallery; zero storage permission required).
6. **Player & Audio:** Clean black first open (no poster flash or forced autoplay), translucent Liquid Glass center Play/Pause orb, clean floating white subtitles with dark shadow (no background box by default + WebView cue CSS), proportional Fit default on open (never stretches faces vertically), clean volume lock + safe `+4 dB` `LoudnessEnhancer` dialogue boost, uniform 34dp horizontal stadium dock pills snapped whole-button edge-to-edge, swipe-to-seek, hold-`2x` speed, real PiP Play/Pause/`±10s` controls, external `.srt`/`.vtt` loader, 3s server auto-failover, 5s cancellable Next Episode countdown, sleep timer, lock, and external open.
7. **Library, Notifications & Settings:** Sleek uniform 32dp filter pills in Discover & Watchlist, Watchlist filter/sort + Clear All, 1,000-title History with per-item remove + Undo snackbars, Offline Catalog Sync with edge-to-edge paged provider status slider, Aplex-branded system notifications via OS `POST_NOTIFICATIONS` (no toggle), custom circular launcher shortcut icons, AMOLED pure black theme, Screen Privacy (`FLAG_SECURE`), App Lock PIN + Change PIN, SAF local JSON backup export/import, local crash log viewer, elevated snackbar spacing, Help & Support (`v1.0`-only changelog), and updated `25 Dec 2026` Legal pages.

## 3. Cloud & Backend Summary (Live v15)

- **API:** `https://aplex-api.aplex-cinema.workers.dev` (Cloudflare Worker **v15**, deployed `2026-12-25`)
- **Database & Auth:** Neon Postgres + Neon Auth (opt-in only)
- **Hardening:** Parameterized SQL scoped per user, CSRF origin + `X-Aplex-Client: android` checks, strict CORS, rate limiting, `authBaseUrl` removed from public `/api/config`, security headers (`nosniff`, `no-store`, `no-referrer`, `X-Frame-Options: DENY`), backup quota (10 backups / 12 MB), profile cap (10/user).

## 4. Verification Baseline (v1.0, build 43)

- Unit tests: **102 passed, 0 failed, 0 errors, 0 skipped**
- Release lint: **0 errors**, 176 warnings, 1 hint
- Release APK: **`Aplex.apk`** (**3,138,637 bytes**), V3.0 signed, SHA-256 `e1d5b4e46cba08d5657c79c87b4fdefd5a8f997aed8daa597e27c1514959d281`
- Live Worker endpoints and CORS verified post-deployment.
- Real-device visual QA remains recommended since no `adb` device is attached in the build environment.

## 5. Known Out-of-Scope Items

- Media3/ExoPlayer migration, Chromecast SDK, BiometricPrompt, WorkManager scheduler, SQLCipher, certificate pinning, Android TV Leanback, multi-profile UI, and Hindi/Nepali translations.
- Source code is **not** hosted in this public release-only repository.
