# Aplex Cinema — External Services & API Overview

> This is a **release-only repository** — no Android or backend source code is included here. This document summarizes public service endpoints used by `Aplex.apk` **v1.0.1** (build `44`).

## Catalog & Media

- **Default catalog origin:** `https://hdplay4u.net` (HTTPS enforced; mirror fallback supported)
- **Search & accelerated categories:** `/api/search.php` (14/16 provider/filter feeds use fast JSON responses; `Latest` and `All` use page parsing)
- **Images:** TMDB poster and backdrop CDN (`w780` optimized backdrops with safe-URL checks)
- **Safety:** All detail, stream, redirect, subtitle-asset, deep-link, and update URLs are validated against private/loopback/reserved/credentialed host rules, backed by `SafePublicDns` across OkHttp clients to reject DNS-rebinding private/ULA/NAT64/Teredo/6to4 IP answers.

## Optional Aplex Cloud (Live Worker v15 + Hardened Local Build)

- **Base URL:** `https://aplex-api.aplex-cinema.workers.dev` (live **v15** deployed `2026-12-25`; updated local Worker + schema indexes verified with `5/5` `node --test` cases pending deployment)
- **Database & Auth:** Neon Postgres + Neon Auth (opt-in **Google OAuth only** via `/sign-in/social` + `/get-session?neon_auth_session_verifier=...` in Chrome Custom Tab / system browser with `127.0.0.1` loopback + `aplex://auth/callback` fallback; no password auth in app; local OAuth challenge and session cookies use fail-closed Android Keystore AES-256-GCM encryption with volatile-memory fallback on Keystore error)
- **Endpoints:**
  - `GET /health` — public service and database readiness check
  - `GET /api/config` — public config (`apiVersion`, `flags`, `config`, `changelog`; **`authBaseUrl` removed**)
  - `GET /api/me` — optional session lookup (`SESSION_TOKEN_RE` cookie extraction + short-TTL SHA-256 session cache purged on sign-out/account deletion)
  - `GET / POST /api/sync` — authenticated library/progress/settings sync (Android client batches `<= 250` rows / `<= 512 KB` per POST inside the existing `8 MB` cap)
  - `GET / POST /api/notifications` — authenticated notification read state
  - `GET / POST /api/backup` and `GET / DELETE /api/backup/:id` — authenticated cloud backups (limit: 10 / 12 MB, enforced atomically via `pg_advisory_xact_lock` transaction)
  - `GET /api/devices` and `DELETE /api/devices/:id` — authenticated device management
  - `GET / POST /api/profiles` — authenticated profile records (limit: 10/user, enforced atomically via `pg_advisory_xact_lock` transaction)
  - `DELETE /api/account` — authenticated account and cloud data deletion
  - `POST /api/sign-out` — authenticated session revocation
- **Protections:** CSRF origin / `X-Aplex-Client: android` verification on mutations, strict CORS allow-list, rate limiting, timestamp clamping, `cache-control: no-store`, `x-content-type-options: nosniff`, `x-frame-options: DENY`, `referrer-policy: no-referrer`.

## Updates

- App update checks query GitHub Releases on `thalalbinod208-cell/Aplex-Cinema` and verify APK package name, version, and signing certificate before opening the system installer.
- Never place API keys, tokens, cookies, passwords, or private keys in this document.
