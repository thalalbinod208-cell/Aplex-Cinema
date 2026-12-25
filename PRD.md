# Aplex Cinema — Product Overview (v1.0.1)

**Package:** `com.aplex` · **Public Release:** `v1.0.1` (`versionCode = 44`) · **Platform:** Android 7.0+ (`minSdk 24`)

## 1. Product Summary

Aplex Cinema is an offline-first movie and series browser with zero-ad playback and private in-app downloads. It does **not** host media; it indexes catalogs from approved mirrors, displays rich detail pages, plays streams inside a hardened player, and lets users save direct video or unsealed HLS VOD streams privately inside app storage (`filesDir/downloads/`). No account is required; Aplex Cloud sync is optional (quietly every 24 hours when signed in).

## 2. Core Flows

1. **Onboarding (4 pages):** Swipeable 3D Liquid Glass card deck with multi-oscillator seamless `RepeatMode.Reverse` motion (zero jump/restart seam), dual crossing spotlights, aurora bloom, optical lens flare, 3-depth bokeh, traveling glass border glint, 3D flip deck, live 5-bar audio equalizer, comet-trail seekbar, gliding dock highlight, 16-particle sparkle consent burst, and full Reduce Motion + AMOLED support.
2. **Unified Chrome, Animations & Spacing:** Original translucent Liquid Glass floating bottom nav pill (`0.34f/0.42f/0.54f`) hovering directly over scrolling posters with seamless warm aurora behind status bar and gesture handle (zero flat black strips), `consumeWindowInsets` double-inset fix, uniform `12dp` bottom breathing gap above the floating dock across all pages (`88dp` shared clearance), GPU-only card/section entrances, poster fade-ins + shared shimmer, bookmark spring morphs, animated tabs/pills/FAQ/PIN/dialogs (including fixed `UpdatePromptDialog` entrance), opaque Snackbar/Offline pill/NavigationRail backing, and lossless `768×768` PNG brand logo (`FilterQuality.High`), `49dp` (+2%) orb aligned high (`top = 0dp`, `bottom = 12dp` gap), GPU-translated bottom nav capsule, and zero-recomposition loading/shimmer animations across all screens.
3. **Discover:** Unified Search + Browse (`Categories`, `Trending`, `Top Rated`, `Collections`), 16 backend feeds (14/16 on fast JSON API), multi-filter sheet (type, language, genre, year, rating), voice search, mood chips, Surprise Me, and pull-to-refresh.
4. **Detail:** Clean single-fade hero backdrop (dark scrim + centered loading orb while loading, real wide banner once, soft ambient poster glow fallback only if missing or failed), top-right Official Download button & bottom sheet, uniform compact pills (`Languages`, clickable `Genres` & `Director`, `Released`, qualities), season filter tabs, episode watch progress + quick download button, cast portraits, trailer link, and `More Like This`.
5. **Private In-App Downloads, Background Service & Library:** Dedicated `Settings → Downloads` page with poster thumbnails, quality/subtitle badges, live progress, offline in-app playback, Retry/Cancel/Delete/Clear All, and clean active/saved counts. Direct MP4/MKV/WebM and unsealed HLS VOD (optional `AES-128` decryption) save strictly inside `filesDir/downloads/` (zero storage permission), run inside a `dataSync` Foreground Service with `WAKE_LOCK` + notification `Cancel` action so downloads keep running when Aplex closes, and support `Range` / HLS segment resume.
6. **Player, 4-Tier Box-Free Subtitles & Audio:** Clean black first open (no poster flash or forced autoplay), translucent Liquid Glass center Play/Pause orb, unified 4-tier box-free fixed-size Compose subtitle engine (`tr.activeCues` + `tr.cues` timestamp scan + `Hls.Events.CUES_PARSED` buffer + JWPlayer/Video.js DOM fallback, 250ms sync, DPI-scaled `2.4dp` rounded dark outline, zero background box by default, exact bottom-center inside visible video frame, size & box toggles enabled for built-in tracks), proportional Fit default on open (never stretches faces vertically), clean volume lock + safe `+4 dB` `LoudnessEnhancer` dialogue boost, uniform 34dp horizontal stadium dock pills snapped whole-button edge-to-edge, swipe-to-seek, hold-`2x` speed, real PiP Play/Pause/`±10s` controls, 3s server auto-failover, 5s cancellable Next Episode countdown, sleep timer, lock, and external open.
7. **Library, Notifications & Settings:** Centered `Filter Catalog` dialog with equal-width `HorizontalPager` sliders, sleek uniform 32dp Watchlist pills, 1,000-title History with per-item remove + Undo snackbars, Offline Catalog Sync with paged provider status slider, automatic 3-hour `JobScheduler` New Release checker with real-image `BigPictureStyle` notifications (tap opens title directly; zero notification toggle in Settings), real-poster download notifications, custom circular shortcut icons, AMOLED pure black theme, Screen Privacy (`FLAG_SECURE`), App Lock PIN + Change PIN, SAF local JSON backup, local crash log viewer, Help & Support (`v1.0`-only changelog), and updated `25 Dec 2026` Legal pages.

## 3. Cloud & Backend Summary (Live v15)

- **API:** `https://aplex-api.aplex-cinema.workers.dev` (Cloudflare Worker **v15**, deployed `2026-12-25`)
- **Database & Auth:** Neon Postgres + Neon Auth (opt-in only)
- **Hardening:** Parameterized SQL scoped per user, CSRF origin + `X-Aplex-Client: android` checks, strict CORS, rate limiting, `authBaseUrl` removed from public `/api/config`, security headers (`nosniff`, `no-store`, `no-referrer`, `X-Frame-Options: DENY`), backup quota (10 backups / 12 MB), profile cap (10/user).

## 4. Verification Baseline (v1.0.1, build 44 — refreshed 25 Dec 2026)

- Unit tests: **104 passed, 0 failed, 0 errors, 0 skipped**
- Release lint: **0 errors**, 182 warnings, 1 hint
- Release APK: **`Aplex.apk`** (**3,256,715 bytes**), V3.0 signed, SHA-256 `d4f1850a2562d28034dbbafa62038f05c5ef18c6c4606596e75185d9ea96e6b3`
- Live Worker endpoints and CORS verified post-deployment.
- Real-device visual QA remains recommended since no `adb` device is attached in the build environment.

## 5. Known Out-of-Scope Items

- Media3/ExoPlayer migration, Chromecast SDK, BiometricPrompt, WorkManager scheduler, SQLCipher, certificate pinning, Android TV Leanback, multi-profile UI, and Hindi/Nepali translations.
- Source code is **not** hosted in this public release-only repository.
