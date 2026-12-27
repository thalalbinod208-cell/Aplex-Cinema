# 🎬 Aplex Brand Kit — Single Source of Truth

> **Rule zero: Aplex is always-dark.** There is no light theme and no theme
> switcher in Settings. The phone's system dark/light setting must never flip
> the app. Every screen shares a pure `#000000` OLED canvas and neutral
> charcoal Liquid Glass surfaces (`#141414` / `#1F1F1F`).
>
> If a color, button, radius, spacing or motion below is needed in code, it
> must come from its token here — never invent a new hex inline.

Implementation homes: `ui/theme/Color.kt` (palette tokens),
`ui/theme/Theme.kt` (Material scheme + shapes), `ui/components/AplexGlass.kt`
(glass brushes + `aplexGlass`/`aplexGlassPill`), `ui/components/AppShell.kt`
(edge-to-edge shell), `ui/components/AplexMotionComponents.kt` (motion).

---

## 🎨 Colors

### Dark palette (default, `AplexDarkPalette`)

| Token | Hex |
|---|---|---|
| `background` | `#000000` | pure-black OLED app background |
| canvas (backdrop) | `#000000` | ambient backdrop base |
| `surface` | `#141414` | cards / poster placeholder |
| `surfaceElevated` | `#1F1F1F` | elevated cards, chips, switch track |
| `surfaceHighest` | `#2A2A2A` | highest elevation / shimmer band |
| `outline` | `#333333` | borders |
| `outlineSubtle` | `#222222` | hairlines, dividers |
| overlay popup base | `#141414` | under-glass tint for toasts/dialogs only |
| logo orb interior | `#0C1117` | **must match `ic_aplex_brand.png` exactly** — never change |

### AMOLED palette (`AplexAmoledPalette`)

`background #000000`, `surface #0D0D0D`, `surfaceElevated #181818`,
`surfaceHighest #242424`; text and outline tokens identical to dark.

### Text

| Token | Hex | Use |
|---|---|---|
| `textPrimary` | `#FFFFFF` | titles, primary labels |
| `textSecondary` | `#B3B3B3` | subtitles, body, inactive nav |
| `textMuted` | `#808080` | meta/hints only — never body text (readability) |

Never put primary/secondary text on artwork without a scrim or shadow.

### Brand accents (same in every mode)

| Token | Hex |
|---|---|
| Amber (primary accent / active nav / CTA) | `#F59E0B` |
| Amber dark (gradient end) | `#D97706` |
| Amber container | `#3B2806` |
| Crimson | `#EF4444` |
| Crimson badge | `#D92638` |
| Success | `#10B981` |
| Cert gold | `#E5940A` |
| Netflix red | `#E50914` |
| Prime blue | `#00A8E1` |
| Hotstar gradient | `#0C5BF5` → `#D926AA` |
| Language-chip bg (over posters) | `#D9000000` (alpha `D9`) |

### Semantic icon palette (natural meaning per action)

| Token | Hex | Use |
|---|---|---|
| `AplexIconGreen` | `#22C55E` | Security, Privacy, App Lock, Fingerprint, Wi-Fi only, Data Saver, `U`/`G` cert badge |
| `AplexIconBlue` | `#38BDF8` | Cloud, Sync, Updates, Search, Watch History, `View all`, `Refresh feed`, `Undo`, `Copy log` |
| `AplexIconTeal` | `#2DD4BF` | Offline Catalog Sync header, Restore, Resume playback, Downloads, quality badge (`#0D9488`) |
| `AplexIconPurple` | `#A78BFA` | Help, FAQ, Terms, Legal header, Movie/Series Requests |
| `AplexIconGold` | `#FBBF24` | Ratings/Stars, AI sparkles, `Aplex Picks For You`, `Surprise Me`, `What's New`, `S01` badge |
| `AplexIconOrange` | `#FB923C` | Sign out, Mature content filter, DMCA, Bug reports, Diagnostics, offline/error icons |

Window/splash: `aplex_bg #000000`, `aplex_splash_bg #000000` (pure-black
Netflix-style flash screen: `AplexSplashScreen` wipes the APLEX wordmark
in left-to-right over `1050ms`, holds `650ms`, fades out `320ms`; Reduce
Motion = instant word + `250ms` hold + `120ms` fade. Logo orb interior
above stays `#0C1117` — only the window/splash background is pure black,
`res/values/colors.xml` — keep in sync with this file).

Status/nav icons are **always light** (`isAppearanceLightStatusBars=false`)
because the canvas behind them is always dark.

---

## 🧊 Liquid Glass (all pages, buttons, popups)

One system only — `AplexGlass` brushes + `.aplexGlass()` / `.aplexGlassPill()`:

- **Fill**: `#1E1E1E @88% → #111111 @94% → #080808 @97%` (vertical)
- **Elevated fill**: `#262626 @92% → #141414 @96% → #0A0A0A @98%`
- **Dock fill**: `#1F1F1F @58% → #121212 @68% → #050505 @78%` (posters stay
  softly visible beneath; labels carry a black shadow for legibility)
- **Dock fill (AMOLED)**: `#181818 @54% → #0B0B0B @64% → #000000 @76%`
- **Accent fill**: amber `@28% → #1A1A1A @80% → crimson @14%` (linear)
- **Border**: white `@24% → white @8% → white @5% → white @12%`, `1dp`
- **Accent border**: `#FDE68A @88% → amber @82% → crimson @52% → amber @72%`
  (active tab capsule, selected chips, pagination active)
- **Success fill/border**: green-tinted pair for download-complete states

Rules:
- Popups/dialogs/toasts use `aplexGlass(elevated = true)` (accent for update
  prompt) — **no solid `Surface(color = …)` under glass**, no bare
  `.background(0xFF…)` panel fills. The glass brush is the fill.
- Buttons: primary CTA = `AmberButtonBrush` (`#FBBF24 → #F59E0B → #D97706`)
  pill with dark text (`AplexBackground` `#000000`); secondary/icon buttons =
  `aplexGlassPill(elevated = true)` circles; bookmark toggle keeps its spring
  morph. Press feedback = `aplexPressScale` (`0.90–0.98` by control size).
- The backdrop (`AplexAmbientBackdrop`) is pure `#000000` with three ultra-subtle
  cached radial glows (amber top-left, neutral white top-right, crimson
  bottom-left) + bottom vignette — no animated repaints.

## 🔲 Shapes & spacing

- Material shapes: `6 / 10 / 14 / 20 / 28 dp` (extraSmall→extraLarge)
- Poster cards `14dp`, hero `22dp`, cards/dialogs `20–28dp`, pills/capsules fully round
- Screen side inset `12dp`; card gaps `10dp`; shelf gaps `10dp`
- **Top (edge-to-edge, eSewa-style):** content draws to the physical top edge
  behind transparent system bars; zero Scaffold insets; each screen's first
  element consumes **only** the exact status/cutout height
  (`aplexTopSafePadding()` in `AppShell.kt`) — no extra band, no solid header
  bar, no top border line. A gradient fade covers only the status zone.
- **Bottom:** content scrolls behind the floating dock;
  `AplexFloatingNavContentBottomPadding = 88dp` on every scrollable page;
  dock outer padding `14dp × 10dp`, inner `6dp`, tab height `54dp`.
  Toasts sit as a compact pill directly above the dock (never a full-width
  bar over cards); privacy/offline notices are short-duration.

## 🧭 Navigation (persistent, one `AplexAppShell` for all routes)

- Tabs: **Home, Discover, Watchlist, Settings** — filled icon + amber
  (`#F59E0B`) label when active, GPU-translated active capsule, spring
  indicator; inactive icon `rgba(226,232,240,90%)`.
- Phone: floating glass dock (above). Tablet (`≥600dp`): navigation rail.
- Dock/rail hidden only on Detail & Player (immersive). Sub-pages keep the
  chrome: History highlights Watchlist, Downloads highlights Settings.
- Category pills under the logo: Latest, All, Netflix, Prime, Hotstar (+more
  providers) — selected pill is accent-glass with amber border.

## 🎞️ Motion & transitions

- Page transitions (`AnimatedContent` in `AplexApp`): tabs fade+slide
  `200–220ms`, push pages fade+rise+scale `220–240ms`, exit `140–180ms`;
  all `FastOutSlowInEasing`; Player/Detail swaps are instant.
- Card entrances: `aplexCardEntrance` presets per screen (alpha/scale/offset,
  shown-scale registry so nothing re-hides on scroll-back), poster fade-in,
  hero one-shot settle zoom (`1.045 → 1.0`, `860ms`).
- Infinite loops **only** via `RepeatMode.Restart` + `LinearEasing` on GPU
  transforms (loading orb `1050/1550ms`, shimmer `1200ms`, onboarding ambient)
  — never `RepeatMode.Reverse` ping-pong, never per-frame recomposition.
- Hero auto-scroll `4800ms` delay / `550ms` tween, pauses while scrolling.
- Lazy lists: every poster/details row uses `Modifier.animateItem()`
  placement (Home shelves + grid, Search/Discover, Watchlist, History,
  Detail recommendations) — removals/appends glide, never jump.
- Re-tapping the active tab glides to top (`animateScrollToItem`); provider /
  query changes jump instantly (correct for fresh content).
- Status morphs crossfade+rise (`180ms`): Downloads status line
  (Queued → Downloading → Complete/Failed), download sheet icon, bookmark
  toggle (spring scale in/out), filter-dialog pager dots (spring width).
- All popups (Update, Help, Legal, Filter) share one pattern: dim scrim +
  `aplexAnimatedDialogCard` scale/fade entrance + accent glass surface.
- **Reduce Motion setting gates every decorative animation above** (entrance
  = identity, transitions = short fade, orb/shimmer static). Nothing may
  animate decoratively without that gate.

## ✍️ Typography

Material3 `AplexTypography` (system font family). Section titles
`titleLarge`, hero titles `headlineMedium` range, meta lines secondary/muted
per the text table above, letter-spacing tightened only on provider chips.
No text below `9sp`, and small text is never muted-on-glass.

## ✅ Do / ❌ Don't

- ✅ New surfaces via palette tokens; new glass via `AplexGlass` brushes.
- ✅ Keep `#0C1117` logo interior and splash colors in sync with the PNG.
- ❌ No light theme / system-theme following / theme picker button.
- ❌ No solid header bars, top borders, extra safe-area bands, full-width
  toast bars, or new hardcoded `Color(0xFF…)` surface fills.
- ❌ No anniversary/promo badges or one-off decorations on the top bar —
  the header is logo orb only.
- ❌ No `fallbackToDestructiveMigration` in Room (explicit migrations only,
  current DB version 3) and no secrets in the public repo.

## ▶️ Trailer & loading icons (fixed rules)

- Trailer opens **in YouTube itself** (app/browser) via `ACTION_VIEW` on
  `youtube.com/watch?v=<key>` — one tap, straight out. There is **no in-app
  embed/dialog**: every WebView embed pattern (direct, iframe wrapper, or
  `youtube-nocookie`) reliably fails with Error 153 on device, and a fallback
  error card is a dead end. Do not reintroduce an embed player.
- **Every async surface shows the branded `AplexLoadingOrb`** while loading
  and a `BrokenImage`/placeholder icon on error: Downloads
  poster thumbs, cast photos, search-hint posters, hero mini-poster, detail
  hero/poster, grids (shimmer skeletons), player buffering, and all
  cloud/cache/sync rows. A blank dark box while loading is a bug.
- Determinate progress (download % rings/bars) stays determinate; only
  indeterminate waits use the orb.

## 🎬 Player (fixed rules)

- Always dark HUD (palette forced dark inside the player in every settings
  combination); system bars hidden immersive, restored on exit.
- Quality default is **Auto Max**: starts at the highest level,
  `capLevelToPlayerSize = false`; buffer `60s` (`maxBufferLength 60`,
  `maxMaxBufferLength 120`, `60MB` cap, `backBuffer 60`) for fewer stalls.
- Audio: `USAGE_MEDIA` focus-gained playback, max-audio-track picker,
  `+4dB` loudness/dialogue boost. Sound problems = check focus/route first.
- Detail page shows **Tags** chips (API `tags` → `MediaDetail.tags` →
  tap = search), between Genres and Tagline sections.
