# Aplex Cinema — Product Requirements (PRD)

**Package:** `com.aplex` · **Current source version:** 1.16.0 (code 43) ·
**Platform:** Android (minSdk 24)

## 1. Product summary

Aplex Cinema is an offline-first movie/series browser and player. It does not
host media; it browses catalogs from approved provider mirrors, opens detail
pages, and plays streams through a hardened in-app player (direct HLS/MKV/MP4
or a restricted WebView for embed pages). No account is required. Optional
Aplex Cloud sync is opt-in.

## 2. Goals

- Fast, complete-feeling browsing: endless grids, complete poster rows, no
  half-hidden cards at rest.
- A readable cinematic UI: opaque dark app background, Liquid Glass surfaces,
  and purposeful chrome that never hides content unintentionally.
- Reliable playback: range/redirect-safe HLS, explicit play/pause state,
  buffering UI that never overlaps transport controls.
- Privacy by default: local-first data, safe URL guards, optional cloud only
  after sign-in, no ads/tracking SDKs.

## 3. Non-goals

- Hosting, uploading or proxying media files.
- Account creation during onboarding.
- Publishing or signing releases from ordinary build commands; release is a
  separate, explicit operation (see `BUILD.md`).

## 4. Users and journeys

1. **Discover** — open Home, swipe providers (Latest, All, Netflix, Prime,
   Hotstar, …), hero carousel auto-plays only while visible and idle.
2. **Browse/Search** — search with hints, correction, voice input; Discover
   tabs (Categories, Trending, Top Rated, Collections) with pull-to-refresh.
3. **Detail** — backdrop, synopsis, cast, episodes, servers, recommendations;
   bookmark, share, trailer.
4. **Play** — resume position, quality/audio/subtitle/speed/aspect, seek,
   gestures (brightness/volume, double-tap ±10s), lock controls, sleep timer,
   next-episode autoplay, PiP, external open.
5. **Library** — Watchlist and History/Continue Watching with progress bars.
6. **Settings** — ad shield, promo-popup hiding, offline catalog sync,
   playback defaults, privacy/App Lock, cloud, cache, appearance.

## 5. Layout requirements (verified in source)

### 5.1 Scrolling header — all main pages

The top header is part of scrollable content and scrolls fully away when the
user scrolls up:

- Home: logo top bar + provider strip are the first grid item.
- Discover/Search: logo top bar + search bar are the first grid item.
- Watchlist: logo top bar is the first grid item.
- Settings: logo top bar is inside the vertically scrolling column.
- History: page header is the first grid item.
- History title and subtitle are centered independently of the back/clear actions.
- Detail: backdrop header (back/share) scrolls with the `LazyColumn`.

Dialogs (Legal, Help) keep a fixed dialog header by design; their bodies
scroll.

### 5.2 Bottom dock

- Floating glass dock (Home, Discover, Watchlist, Settings, History) overlays
  the bottom with system-bar padding, like classic Aplex.
- Screen content scrolls continuously behind the dock; there is no reserved
  blank strip or empty background under the glass. The dock uses lighter
  translucent Liquid Glass so posters and rows stay readable through it.
- Each scrollable tab keeps bottom content padding so the final row, control
  or caption can scroll fully clear of the dock and remain reachable.
- Home removes the Explore-by-mood block from above Latest (moved to idle
  Discover) and uses a tighter 200dp hero so two rows of Latest posters are
  visible at rest like the classic feed.

### 5.3 Movie cards

- Poster cards show complete title/subtitle text under the poster; grids
  auto-append near the bottom so rows stay complete.
- Home horizontal shelves (Continue Watching and AI Picks For You) compute
  card width from the screen width and grid gaps so exactly one complete grid
  row fits edge-to-edge — 3 cards on phones, matching the Latest grid, with no
  clipped or peeking next card. Wider layouts match 4/5 grid columns.
- History's Continue Watching shelf computes three large cards from its
  available width and keeps further titles swipeable in the same row.
- Detail quality badges include every unique quality level found in the item
  and its streams, sorted highest-first; a server quality is used when no
  variant list is supplied.
- Continue Watching history is kept observed across app background/foreground
  transitions; Home shows a restore indicator while Room loads persisted rows
  instead of briefly hiding the shelf.
- Detail pages use distinct landscape artwork for the backdrop, show a loading
  indicator while it loads, and never pass invalid zero ratings off as scores.
- Landscape player HUD uses dense labels to keep the full set of available
  controls in one row; narrow portrait/landscape layouts retain the compact
  More menu to avoid clipping.
- Header scroll-away (5.1) removes the fixed header that previously cut the
  first visible row.

### 5.4 Player HUD (uniform elongated pills)

- Every bottom-dock action and server chip renders a uniform 34dp-tall elongated
  horizontal stadium pill inside a transparent 48dp touch target.
- `playerControlRowLayout` computes the exact integer count of complete buttons
  that fit per row edge-to-edge (zero clipped buttons in portrait with subtle
  page dots; all actions + labeled Lock edge-to-edge in landscape).
- While buffering, center transport buttons hide so the buffering card never
  overlaps play/pause. Seek/resume feedback appears above the bottom dock,
  not stacked over the center controls.
- Play/pause sends explicit play or pause commands and state resets per
  stream, preventing duplicate/stale play-pause icons.
- First player open is clean black with no title poster or movie/series
  artwork, and playback never auto-starts. The stream stays paused until an
  explicit Play tap; Play is queued safely until media is ready and Pause
  cancels it. Resume position is applied silently without an initial resume
  pill. Native direct-video files follow the same explicit Play behavior.

### 5.5 Onboarding

- Three centered steps, one centered primary button (**Continue** /
  **Agree & Continue**). No visible Back button (system back still moves to
  the previous step). Consent checkbox gates only the final step.

### 5.6 Settings specifics

- **Text size:** segmented selector (Compact/Default/Large/XL) kept; only the
  marked "Text size" label above it was removed.
- **Default quality:** quality chips (Auto Max, 2160p 4K, 1440p 2K, 1080p,
  720p) kept; 480p is omitted, and an older saved 480p default resets to Auto
  Max. Only the marked "Default quality" header row (icon/title/subtitle) was
  removed. Quality is also selectable in the player.
- Offline-sync provider chips: compact, single-line, swipeable row.
- App Lock dialog: centered heading/actions; keypad's last slot is a labeled
  **Clear** button, backspace retained.

## 6. Functional requirements

- Catalog: provider/category paging, search API with mirror fallback,
  offline snapshots + Wi-Fi-only sync, per-provider status, retry.
- Playback: explicit user-started HLS byte-range/redirect-safe fetching,
  Referer handling, MIME sniffing, no forced autoplay or first-open poster
  artwork, ad-block/promo hiding, error retry surface.
- Data: Room (watchlist/history/resume/settings, history limit 1000) with explicit migration;
  SharedPreferences (cloud cookie encrypted via Android Keystore AES-256-GCM); backups disabled (`allowBackup=false`).
- Cloud (opt-in): Worker API (`/health`, `/api/config`, `/api/sync`,
  `/api/notifications`, `/api/backup`, `/api/devices`, `/api/profiles`,
  `/api/account`, `/api/sign-out`, `/api/me`), Neon Auth/Postgres; see `API.md`.
- Updates: GitHub release check with explicit user install confirmation.

## 7. Security and privacy requirements

- HTTPS enforced; cleartext only for configured media CDN domain entries.
- URL guards reject credentials, private/local/obfuscated hosts and unsafe
  schemes for catalog, playback, deep links and updates.
- WebView: file/content access disabled, Safe Browsing on, minimal bridge.
- App Lock PIN: salted PBKDF2 with persistent throttle.
- Secrets: signing passwords live only in the ignored local
  `local-signing.properties` or environment variables; service secrets live
  in provider secret stores. Never commit `.jks`, keystores, `.env` or
  `google-services.json` (see `.gitignore`, `BUILD.md`).

## 8. Release requirements

- Version/code live in `app/build.gradle.kts`.
- Release signing must use the existing upload key so updates install over
  previous builds. A new key would break in-place updates and must not be
  used silently.
- Public release = signed release APK uploaded as a GitHub release asset
  named `Aplex.apk`, with checksum recorded in `AUDIT_REPORT.md`.
- Debug-signed APKs are local previews only and are never published as
  releases.

## 9. QA / acceptance

- `:app:testDebugUnitTest` — all JVM tests pass (currently 82).
- `:app:lintRelease` — 0 errors.
- `:app:assembleRelease` — signed APK verifies with `apksigner` using the
  upload certificate; package/version checked.
- On-device visual pass still required for player overlay timing and small-
  screen chip fit (no device is attached in the build environment).

## 10. Known limitations

- No executable Room 1→2 migration test on JVM; migration SQL is reviewed
  and schema snapshots exported, but not device-tested here.
- Live playback depends on third-party mirrors/CDNs outside app control.
