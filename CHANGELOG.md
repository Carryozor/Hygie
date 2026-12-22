# Changelog

All notable changes to Hygie are documented here.

---

## [Unreleased]

---

## [4.6.1] — 2026-12-22

Maintenance release: dependency security updates. No functional change.

### Security
- `vue-i18n` 11.4 → 11.5.3 (HTML sanitizer bypasses GHSA-786j-gfwp-vhm5, GHSA-9qc3-h48f-7h96, GHSA-7356-3q55-jvxm).
- CI: documented exception for CVE-2026-137940 (Pillow `ImageMath`, not used by Hygie, no fixed release yet).

### Changed
- CI: GitHub Actions updated to their current major versions.

---

## [4.6.0] — 2026-11-24

Reliability release: deletion safety, multi-worker behaviour, backups and the release pipeline.

### Fixed
- **Consolidated (series/season) rows are never deleted on an unknown watch state.** A media-server error on the lookup or on any page of episodes, a series unknown to Sonarr, or a series/season not found on the media server now postpones the row (it stays queued, with a WARN "Suppression reportée … état de visionnage inconnu" in the Logs page) instead of treating it as never watched. A retry of a failed deletion whose series or season was already removed by the previous attempt proceeds (there is nothing left to watch or protect). The episode walk is paginated (no more 500-episode cap) and series are resolved on the row's own Sonarr instance.
- **No more blind file erasing when qBittorrent's torrent listing is unavailable.** With `delete_files`, the qBittorrent step now fails instead of erasing files without the shared-path and cross-seed checks; the row goes to `error` and is retried with the existing backoff (the media-server and *arr steps replay idempotently). Failed tag/pause actions are now counted in the "torrents kept" note, and consolidated deletions target the Sonarr instance recorded on the row.
- **A row can no longer stay stuck in `deleting` during a database outage.** Releasing a claim is retried with a bounded backoff by the scheduled job; "Delete now" makes a single release attempt and answers 503 at once when the row cannot be reloaded (404 if it vanished), startup recovery handling the rest.
- **Pre-migration dumps survive a crash loop.** They are named `hygie_premig_<first pending migration>_<timestamp>`, kept outside the periodic rotation (own cap of 3) and not repeated while a valid dump exists for the same pending migration; they stay listed, verifiable, restorable and deletable, and are ignored when judging backup freshness (a stopped periodic backup is no longer masked).
- **The stale-backup watchdog can no longer make the daily backup skip** (it now uses its own lock), and a backup that loses the lock race is logged at INFO instead of debug.
- **The 03:00 cleanup runs once** (cross-worker lock) instead of once per worker, and its failures are logged as warnings in the Logs page instead of being dropped; `run_ignored_cleanup` failures are logged at warning level too.
- **Scan, deletion and backup interval changes apply to every worker with identical due dates**: the settings route and a 60 s reconcile job share one trigger anchored on the end of the last run, so jobs no longer run twice per interval after a change.
- **Session refresh:** a superseded refresh settling late no longer lets a third caller rotate the refresh cookie twice.
- The "torrent removed, files kept" log line is a proper localized message (8 languages) instead of a contradictory hard-coded French suffix.

### Security
- Media-server create/update/delete responses and the Seerr sync response no longer return API keys in clear.
- The stored Seerr API key is only reused for the registered Seerr URL (otherwise 400, "re-enter the API key"); Seerr redirects are followed manually, same host and same effective port only (the default http→https upgrade is allowed), with the SSRF guard applied at every hop.
- A disabled Plex server no longer receives the Plex token through the image proxy.
- Media-server edits no longer mutate the settings cache before validation and save.

### Changed
- **Release pipeline:** tag pushes run the full test suite (backend with MariaDB, coverage, lint, schema check, security scans, frontend) before any image is pushed. Pre-release tags (`-rc`) no longer move `:latest` and are published as GitHub pre-releases. Monthly Dependabot updates for Docker and GitHub Actions.
- The Docker image builds the frontend on Node 24 (same as CI) on a refreshed `python:3.12-slim` (Debian 13); the build fails if `mysqldump` is missing.

### Upgrade notes
- No migration.
- Some consolidated rows may be reported as "postponed" with a WARN when their watch state cannot be established (for example a path that differs between Sonarr and the media server); they are retried at every run.
- With `delete_files` and qBittorrent unreachable at deletion time, the row goes to `error` (with the usual alert) and is retried later instead of erasing files unchecked.
- Up to 3 `hygie_premig_*` dumps are kept in addition to the periodic rotation.

---

## [4.5.1] — 2026-11-24

Reliability and security release. Hygie is often published on the Internet (reverse proxy, tunnel): everything below lives in the app itself, no external access gateway required.

### Added
- **Two-factor authentication (TOTP).** Optional, per user, from Settings → Security: scan the QR code with any authenticator app (Aegis, Google Authenticator, 1Password…), confirm with a code, and keep the 10 single-use backup codes shown once. Login becomes two steps (password, then code); the intermediate step token is short-lived (5 min), single-use, limited to 3 tries, stored hashed and grants no API access. Codes are checked in constant time, a code can never be replayed, and code attempts are limited per account (5 per 5 min, 20 failures per 24 h) whatever the source IP. Turning 2FA on or off signs out every other session. Requires encryption at rest (`HYGIE_ENCRYPTION_KEY` with MariaDB); the QR code is generated locally, no external service is called.
- **Lost device:** `docker exec -it hygie python -m backend.tools.reset_mfa --username <name>` disables 2FA for that account and signs out all its sessions.
- **Authentication journal.** Every successful login, failed password, failed code, lockout and rejected session refresh is written to stdout as one stable line (`HYGIE_AUTH v=1 event=… ip=… method=… reason=… user=…`) and to the Logs page (source `auth`) with the real client IP. SECURITY.md ships a fail2ban filter and jails (journald and json-file); usernames are sanitised so a crafted name cannot inject a fake IP into the line.
- **Login alert.** A Discord alert is sent on every successful login (password, 2FA code or backup code — not on silent session refresh). Enabled by default when a Discord webhook is configured; toggle in Settings → Discord.
- **`HYGIE_TRUSTED_PROXIES`** (comma-separated IPs/CIDRs of your reverse proxy or tunnel). Forwarding headers (`X-Forwarded-For`, `CF-Connecting-IP`) are only honoured from those peers, so rate limiting and the journal use the real client IP and a direct client cannot spoof it. The entrypoint also passes the list to uvicorn (`--forwarded-allow-ips`, unless `FORWARDED_ALLOW_IPS` is already set) so access logs show the real IP. Proxy headers received from an untrusted peer raise a one-time warning in the Logs page.
- **Prometheus token field** in Settings → General.

### Fixed
- **Shared season-pack guard was a no-op on Sonarr 5.** Before erasing a torrent's files for one episode or season, Hygie checks whether other episodes of the same download still have files in Sonarr. That check read an `episodeIds` field on `/api/v3/episodefile` that Sonarr 5 (verified on 5.0.0.3041) does not return, so it always answered "not shared" and a season pack still used by other episodes could have been erased. It now reads `/api/v3/episode?seriesId=` (`hasFile` / `episodeFileId`) and keeps the torrent whenever the answer is unusable (unexpected payload, no matching episode, HTTP error). The test fixtures encoded the non-existent contract and were rewritten with real Sonarr 5 payloads. Not triggered in production so far (the episode-unit libraries had no rules).
- **"Delete now" and bulk delete now apply the configured qBittorrent action.** Manual deletions ignored `qbit_action` / `qbit_tag` and only tagged the torrent (`tag_only`), while the deletion preview announced that files would be erased. They now behave like the scheduled job: with `delete_files`, a manual deletion removes the torrent and its files (with the same shared-path and cross-seed safeguards). A failure to read the settings is recorded as a failed attempt; the row never stays in `deleting`.
- **"Leaving soon" collection and poster banners on Emby/Jellyfin.** Banners never applied: posters were uploaded as raw JPEG while Emby/Jellyfin expect a base64 body (HTTP 500 "not a valid Base-64 string"). Consolidated series/season rows were sent to Emby with their internal id (`sonarr-series:N`, HTTP 500 "Unrecognized Guid format"), so series never joined the collection; once only series were pending, the emptied collection was removed by Emby and Hygie failed silently to recreate it. Rows are now resolved to the real Series/Season item by path (same resolution as the deletion pipeline), uploads are base64, every add/remove/create response is checked and logged as a warning on failure, and nothing is removed from the collection during a cycle where an item could not be resolved.
- **Banners no longer stack or stay behind.** The banner is opaque, so redrawing it over yesterday's poster leaves no ghost of the previous count; when the original poster cannot be downloaded the item is skipped instead of being re-banded; only items that really are in the collection get a banner; an item leaving the collection without a downloadable original poster gets its own image re-fetched by the media server (Primary image reset + refresh) instead of keeping the banner forever.

### Security
- **A stolen refresh cookie can no longer survive "log out everywhere" or a password change.** A refresh landing between the token check and the version read could mint a new session with the new version, and the revocation and the version bump ran in two transactions. The version is now read with the refresh token itself, "log out everywhere" bumps the version and revokes in one transaction, and the new refresh token is only minted under a row lock if the version is unchanged. Concurrent test: 2/60 surviving sessions before, 0/60 after; row-lock behaviour checked on MariaDB 11.8.
- **A password login can no longer outlive a concurrent 2FA activation, password change or "log out everywhere".** The session is now minted only if the account's session version is still the one read before the (slow) password check, the same guarantee this release gives to session refresh (see above).
- The fail2ban and CrowdSec examples are scoped to Hygie's own container logs: reading every container's logs would let another service's logged text forge a Hygie line and get an arbitrary IP banned.

### Changed
- **`/metrics` is closed by default.** Without a Prometheus token it answers 404 (and logs a one-time warning explaining how to enable it). With a token, scrape with `authorization: {type: Bearer, credentials: <token>}`.
- **`/api/version` requires a logged-in user**, and `/health` no longer returns the version: an anonymous visitor can no longer tell which release to target. Monitors should keep using `/health` (status only).
- Unknown `/api/…` routes answer a constant `{"detail": "Not Found"}` instead of echoing the requested path.
- `HYGIE_TRUST_PROXY=1` still works (trusts any peer) but now logs a startup warning recommending `HYGIE_TRUSTED_PROXIES`. An invalid `HYGIE_TRUSTED_PROXIES` entry is reported as critical at startup. Behind an HTTPS proxy whose address is trusted, the session cookie is now marked `Secure`.

### Upgrade notes
- Migration **m020** runs automatically and is non-destructive (columns `users.totp_*`, tables `mfa_backup_codes`, `mfa_challenges`).
- **Prometheus users:** set the token in Settings → General and add it to the scrape job *before* upgrading, or the scrape returns 404.
- **Behind a reverse proxy or tunnel:** set `HYGIE_TRUSTED_PROXIES` to the proxy's address or network (for example the Docker network of your tunnel container).
- **Downgrading to 4.5.0 or earlier silently disables 2FA** (the older release ignores the new columns). Re-enable it after upgrading again.
- With `qbit_action = delete_files`, a manual "Delete now" now erases the torrent's files like the scheduled job (it used to only tag the torrent).
- The "Leaving soon" collection is recreated at the next sync (after a scan, a deletion run or the 03:00 cleanup) and poster banners start applying for the first time.

---

## [4.5.0] — 2026-10-31

### Added
- **Prometheus: backup and job freshness.** `/metrics` now exposes `hygie_backup_ok` / `hygie_backup_age_seconds` (from the newest valid dump on disk, absent when backups are off) and, per job type, `hygie_job_last_finished_timestamp_seconds` / `hygie_job_last_success`. A silent backup or scan failure can now be alerted on from Grafana.

- **qBittorrent health check** (Settings → qBittorrent → "Check status", `GET /api/qbit/health`, read-only). Shows whether qBittorrent answers, how many torrents it holds, how many are in `missingFiles` (with the space they declare) or `error` (listed by name, 50 max), and warns when the listening port is firewalled. It runs only on demand: listing ~5 000 torrents on every Settings visit would be wasteful.

- **Deletion preview.** Clicking "delete now" on a whole-series or whole-season row first shows what it will touch: the number and size of the episode files Sonarr holds, and the torrents that will be removed (from the same planner as the real deletion), with linked cross-seed copies marked and the torrents whose files are kept explained (`GET /api/media/{id}/deletion-preview`, read-only). If the preview cannot be built, the dialog stays usable and the delete is never blocked. A season pack shared with other episodes can still be kept at deletion time; the dialog says so.

- **Backups are now checked for restorability.** The previous check read one gzip byte, which a truncated dump passes. Every new backup is read in full (gzip CRC included): a SQLite file must pass `PRAGMA integrity_check` and contain `settings`, `users` and `media_queue`; a MariaDB dump must end with mysqldump's "Dump completed" line and contain the same tables. A dump that fails is deleted and logged as an error instead of counting as a backup. A "Check" button per backup in Settings → General runs the same check on demand (`POST /api/backup/{filename}/verify`, read-only). Validated against the two real production dumps of October.

### Fixed
- **The deletion preview no longer looks harmless when Sonarr is down** (found in review): it said "? files, 0 B" with no torrent. It now states that the scope is unknown, and a missing torrent lookup is a warning, not an empty list. The dialog also shows "analysing…" while loading and "preview unavailable" when the request fails.

### Security
- **A password change (or "log out everywhere") now kills the access tokens already issued.** They used to stay valid for up to one hour. Access tokens carry the user's `token_version`; the check costs one primary-key read per request and a database failure answers 503 (not 401, so a blip does not log anyone out). Tokens minted before this release have no version and stay valid until the first invalidation.
- **Refresh-token replay is detected.** A refresh token presented again after its 60 s rotation grace window revokes every session of that user (migration `m019`: `users.token_version`, `refresh_tokens.rotated_at`). Trade-off: a client that loses the response of a refresh and retries more than 60 s later is treated like a replay and signed out everywhere.
- A refresh racing a logout-all / password change can no longer leave a live session behind (the freshly minted refresh token is revoked and the call answers 401). The public `upcoming` route degrades to "not admin" instead of a 500 when the token check fails.
- **Plex tokens no longer travel in poster URLs.** The Plex client stored `…?X-Plex-Token=…` in `poster_url` (database and API responses). The URL is now token-free and the image proxy adds the token as a header, only toward the Plex server it belongs to and never on a redirect hop. Rows written before this release keep working.

### Upgrade notes
- Migration `m019` runs at startup (two columns). Existing sessions stay valid until the first password change or "log out everywhere".
- `qbit_delete_linked_crossseeds` (4.4.5) is still off by default.

---

## [4.4.5] — 2026-10-31

### Added
- **Linked cross-seed cleanup** (`qbit_delete_linked_crossseeds`, off by default, offered when the action is "delete torrent + files"). When a media is deleted with its files, the torrents whose file list is *strictly identical* (every relative path and size) are removed with it, so no torrent is left in `missingFiles`. Names are never compared.

### Fixed
- **Files still used by another torrent are no longer erased.** Before deleting with files, Hygie re-reads the qBittorrent listing; if a surviving torrent's `content_path` is identical to, inside or containing the path, the torrent is removed *without* its files and the reason is logged and surfaced as a step warning. If the listing is unavailable the previous behaviour applies.
- The post-delete verification now waits up to ~20 s (was 6.5 s): qBittorrent answers 200 and removes the torrent 1–4 s later, up to longer on a 5 000-torrent instance.

---

## [4.4.4] — 2026-10-31

### Added
- **Backup watchdog**: a job (every 6 h, independent of the backup job) compares the newest non-empty dump on disk with the configured interval. Past 2 intervals + 1 h the state is `stale`: an ERROR log and one Discord alert per 24 h (throttled in settings, run under the backup guard so the two workers never alert twice). A fresh install (`never`) or disabled backups stay silent. Backups had been broken for 27 days while the logs kept saying "Backup créé"; only the file on disk is evidence.
- `GET /api/backup/status` (`disabled | never | ok | stale`, age of the last valid dump) and a banner in Settings → General.

---

## [4.4.3] — 2026-10-31

Patch release from a three-role review (developer / architect / pentester) of v4.4.2,
each finding re-verified against the code and production logs.

### Fixed

- **Database backups silently produced no file since 2026-10-04.** `run_backup()` ran on every uvicorn worker at the same instant with no lock; both wrote the same `hygie_<ts>.sql`, one deleted it while the other was compressing, and the error cleanup removed the `.sql.gz` — yet both logged "Backup créé". Reproduced with two real processes against MariaDB 11 (old code: two "success" results and an empty folder). Backups now take a cross-worker lock (`GET_LOCK`), write to unique temp files, publish atomically, verify the file (exists, non-empty, readable gzip) **before** reporting success, and never prune the file just written. The log line now shows the real file name (it hard-coded `.db`). `_validate_backup_path` also rejects `//etc/…`, relative paths, `..` and symlinks to forbidden directories.
- **Sidebar version (and clock) stayed blank after a page reload until a manual logout/login.** The sidebar mounts before the silent refresh restores the in-memory token; its `onMounted` bailed out and never ran again. Hydration is now driven by a `watch` on `auth.isLoggedIn`.
- **qBittorrent hash of a single episode was the first `downloadId` of the whole series** (`sonarr_get_torrent_hash`). With `delete_files` this could delete another episode's torrent. It is now matched on the episode's own `episodeId`, and a season pack still shared with episodes that remain in the library is **kept** (warning logged) instead of deleted.
- **"Delete torrent (without files)" deleted the files.** `delete_torrent` now keeps them, `delete_files` removes them; the `pause` action (listed in the UI) is implemented. A qBittorrent action that fails or leaves the hash listed is now logged as a warning in the Logs page.
- **A retry after an interrupted deletion could never finish.** A 404 from Emby/Plex/Radarr/Sonarr ("already removed") is now accepted on a retry only (`attempts > 0`), never on a first attempt; qBittorrent hashes are persisted in `media_queue.torrent_hash` before any destructive step, since the Radarr/Sonarr history disappears with the media.
- **`error` was a dead end.** Failed deletions are retried with back-off (1 h, 4 h, 12 h, 24 h, 24 h) and become final after 5 attempts; the Discord failure alert is sent on the first failure and on the final one only (migration `m018`: `attempts`, `last_error`, `next_retry_at`). Rows left in `deleting` by a timeout/cancellation are put back to `pending`.
- **`POST /api/media/bulk` (delete)** now follows `delete-now`: pending rows only, atomic claim, watch guard, per-row error isolation, and **dry-run no longer marks items `deleted`**. `delete-now` also resolves the right media server.
- **Expert rules fail closed**: a condition group or `library_ids` that cannot be parsed now disables the whole rule (it used to be silently widened).
- **Plex scrobble** no longer resurrects `deleted`/`deleting` rows.
- Size accounting uses the episode/season files instead of the whole series; `arr_server_url` is honoured when looking up hashes and sizes.

### Security

- `/api/auth/logout` is authenticated by the refresh cookie alone: it now revokes and clears the cookie even when the access token has expired. Concurrent `POST /auth/refresh` calls on page load are merged into one (single-flight). Only a 401/403 ends the session; a 502/429/network blip no longer logs the user out.
- Client IP behind a proxy (`HYGIE_TRUST_PROXY=1`) uses `CF-Connecting-IP`, then the right-most `X-Forwarded-For` entry (the client controls the left-most). Login rate-limit is per IP **and** per (accent/case-folded) username; `/auth/refresh` without a cookie no longer consumes the budget; `change-password` is rate-limited.
- One SSRF guard (`assert_public_or_lan`) blocks loopback, link-local/metadata, `0.0.0.0`/`::`, multicast and IPv4-mapped forms, and fails closed on resolution errors. It applies when saving **changed** URL settings and on the test endpoints (LAN/RFC1918 addresses stay allowed). Webhook URLs must be http(s) to a non-internal host.
- `public_dashboard_password` and `prometheus_bearer_token` are encrypted at rest (existing plaintext values are encrypted at the next MariaDB start, which previously never happened); `/openapi.json` is no longer served; the public dashboard strips tokens from poster URLs and only shows requester names when protected by a slug or password; `grace_days` is bounded.
- **Pillow 12.3.0 → 13.0.0** (39 published advisories; `pip-audit` is clean again). Used only by the Plex overlay code; full test suite unchanged.
- **Frontend dependencies**: `vue` 3.5.35 → 3.5.44 (`@vue/server-renderer` XSS advisory), `@intlify/*` / `vue-i18n`, `follow-redirects`, `source-map-js` updated within their semver ranges: `npm audit --omit=dev` goes from 9 high advisories to 0.
- Image proxy: concurrency cap, and a per-IP budget when `HYGIE_TRUST_PROXY` is on (inactive otherwise, since all visitors then share the tunnel's IP).

### Changed — please read

- **qBittorrent action `delete_torrent` no longer frees disk space** (it keeps the files, as its label always said). Use `delete_files` for the previous behaviour. Production uses `delete_files`: unchanged.
- Manual deletions (`delete-now`, bulk) that fail now enter the retry/back-off cycle instead of going back to `pending`.
- The public dashboard (no slug, no password) no longer shows requester names.

### Not changed / follow-ups

- Cross-seed copies (other info-hash, private trackers) and `missingFiles` torrents are still not removed by Hygie: that needs a product decision.
- Refresh-token reuse detection (token families) and access-token invalidation after a password change need a schema change: planned for 4.5.
- Plex posters still persist `X-Plex-Token` in `poster_url` (needs a Plex branch in the image proxy); the public API strips it.

---

## [4.4.2] — 2026-10-04

### Security

- **`PyJWT` 2.13.0 → 2.15.1** (13 advisories published since 4.3.6, fixed in 2.14.0 / 2.15.0; `pip-audit` was red). The authentication test suite passes unchanged.

### Fixed

- **Flaky `ServersTab` frontend test**: auto-detect timers live in a module-level `Map`, so a component left mounted by one test leaked a real 800 ms timer into the next one on slow runners. Tests now unmount after each case (verified by injecting a 900 ms real delay: failed before, passes after). No product change.

---

## [4.4.1] — 2026-10-04

### Security

- **Frontend dependencies updated (`npm audit fix`)**: `axios` (12 advisories, runtime dependency bundled in the UI), `undici` and `brace-expansion`. `npm audit --omit=dev` now reports 0 vulnerabilities. The CI audit step covers runtime dependencies only: the 5 remaining advisories are in build tooling (`tailwindcss` 3 → `braces`) that is never shipped; fixing them needs a breaking Tailwind 4 migration.

### Notes

- 4.4.0 shipped with the vulnerable `axios` above; deploy 4.4.1 instead. The 4.4.0 tag was moved once (before any deployment) after its first CI run failed on the qBittorrent alert and `test_index_returns_html` fixes listed under 4.4.0.

---

## [4.4.0] — 2026-10-04

### Changed

- **Service layer introduced on one pilot router.** Storage aggregation (Radarr/Sonarr calls, disk/library/queue stats) moved from `routers/storage.py` to `services/storage_service.py`; the router keeps auth, cache and the stale-while-revalidate logic. No behaviour change (response shape, cache, timeouts identical); characterization tests added.
- **Pure refactor, behaviour unchanged:** `_evaluate_item` (Emby eligibility gate) and `_scan_plex_library` (Plex scan) are split into named single-purpose helpers (gate order, AND/OR short-circuits, defaults, logs and swallowed errors identical); pinned by new characterization tests with mutation checks.
- `run_deletion` split into small single-purpose functions and the `deletion` ↔ `deletion_pipeline` import cycle broken (shared helpers moved to `backend/deletion_helpers.py`, re-exported from `backend.deletion`); behaviour unchanged, call-order characterization tests added.

### Fixed

- **The first "QUI proxy unreachable" Discord alert was swallowed on any host up for less than an hour.** The cooldown timestamp started at `0.0` while `time.monotonic()` restarts near 0 at boot, so the first alert looked "within cooldown" (found when CI runners, freshly booted, failed the alert tests). It now starts at `-inf`.
- **The settings form re-displayed `30,14,7,3,1` when the Discord thresholds were saved empty** (empty = alerts disabled), so the next save silently re-enabled them. The form now keeps an empty value empty and uses the default only when the setting was never stored.
- **A failed backup left an empty file that was listed — and retained — as a valid backup.** A `mysqldump` failure (non-zero exit or timeout), a failed SQLite online backup or a failed gzip step left a 0-byte or truncated file behind; `list_backups()` showed it and retention counted it, so repeated failures could rotate real backups out in favour of empty ones. Failed or partial files are now removed.
- **A successful Plex deletion was marked as an error.** `lm("plex.deleted", key=...)` raised `TypeError: lm() got multiple values for argument 'key'` right *after* the item had been deleted from Plex, aborting the pipeline and leaving the queue row in `error`. The same crash turned every successful Plex poster restore into a logged failure. `lm()`'s message id is now positional-only. (No trace in the reference production: no queue row in `error`, no such exception in the logs.)
- **The Radarr/Sonarr "test" button could send `***` as the API key** when the masked key matched no stored server; it now fails fast with "URL et clé API requis".
- **Seerr → arr sync returned a 500 after saving** when the stored server list was corrupt JSON (the "N added" count re-parsed it unguarded).
- **Emby `test_connection` returned a 3-tuple** when URL or key was missing (every other branch returns 4 values).
- **The "scan already running" toast displayed the raw key `rules.scanAlreadyRunning`** — the translation existed in no locale. Added in all 8.
- **The dashboard showed zeros instead of an error when statistics failed to load** (the stats store swallows its own errors).
- **An invalid `discord_notif_thresholds` (`abc`, `7;1`, `7j,1j`) silently disabled every pre-deletion Discord alert.** The parser kept only `isdigit()` tokens, so such values parsed to `[]` with no error (the fallback `except` was unreachable), and the same parsing was duplicated in the scanner's pre-mark step. There is now one shared parser (`db/settings_store.py`): an empty value still means "alerts disabled" (no warning), invalid tokens are ignored with a WARNING, and a non-empty value with no valid threshold falls back to `7,1` with a WARNING. Saving the setting now returns HTTP 422 (French message listing the invalid tokens) instead of storing such a value.
- **SQLite DDL aligned on MariaDB (production unchanged).** New SQLite installs now get `expert_rules.library_id TEXT`, nullable `expert_rules.created_at` / `notifications.sent_at` (defaults kept), `media_queue.plex_rating_key DEFAULT NULL`, and `idx_plex_overlays_server`, which `_SQLITE_INDEXES` listed but `init_db()` never created (init now loops over that list, so both can no longer diverge). Existing SQLite databases keep their old table DDL (no rebuild); they only gain the missing index. Tests prove the app handles NULL `plex_rating_key` and both `library_id` flavours.

### Tests

- Coverage raised from 64 % to 99 % (backend) and from 8 % to 96.6 % of lines (frontend — previously only files imported by a test were measured, which reported 78 %). About 1,330 backend and 640 frontend tests added, written against behaviour (exact ids/servers targeted by deletions, masked secrets, SSRF guards, failure paths), with mutation checks on the critical ones.
- CI gates: backend `--cov-fail-under` 60 → 95; frontend coverage thresholds over all of `src/` (lines 95, statements 92, branches 85, functions 88).

### Removed

- `jinja2` from `requirements.txt` — only the removed legacy templates used it.
- `backend/constants.py` and `backend/services/media_service.py` — never imported.
- **Legacy vanilla-JS frontend** (`frontend/static/`, `frontend/templates/`), the `/static` mount and the Jinja2 fallback. When `frontend/dist` is missing the SPA route now answers HTTP 503 ("Frontend non construit") instead of serving the old UI. Favicons now ship with the Vue build (`frontend/vue/public/assets/img`). The Dockerfile no longer copies these directories nor downloads their Font Awesome / dashboard-icon assets, and `scripts/check_i18n.py` (legacy-only) is removed.
- **`/ws` log-stream WebSocket** and `backend/db/websocket.py` (client registry and no-op `_broadcast`): only the legacy UI used them; the Vue app reads logs through `GET /api/logs`. CSP `connect-src` is tightened from `'self' wss: ws:` to `'self'`.

---

## [4.3.6] — 2026-09-28

### Fixed

- **Every MariaDB backup failed — manual and scheduled.** The dump command passed `--set-gtid-purged=OFF`, a MySQL-only option; the image ships the MariaDB client, which rejects it: `mysqldump: unknown variable 'set-gtid-purged=OFF'` (exit 7, empty file). Reproduced in the production container with its own client and credentials: the same dump without that option completes (`rc=0`, `-- Dump completed`). The tests mocked `subprocess` and never inspected the command line; a new test forbids MySQL-only options in it.
- **With `WORKERS>1`, every worker ran schema init and migrations at the same time.** Observed while upgrading production to 4.3.5: both workers applied `m016`, the second died at startup on `Duplicate column name 'arr_server_url'` (uvicorn respawned it). Two processes booting on an empty database reproduce it on 4.3.5 (`Duplicate entry … for key 'PRIMARY'` in `init_db()`), and a non-idempotent data migration would have been applied twice instead of crashing. Startup now takes a blocking MariaDB `GET_LOCK` (held on a dedicated connection, 10-minute bound) around backup + schema init + migrations: the other workers wait, then find nothing left to do. A live-MariaDB test runs a slow non-idempotent migration from two concurrent "workers" — applied once with the lock, twice without it.
- **The pre-migration backup ran on every restart, once per worker.** It now runs only when a migration is actually pending.

---

## [4.3.5] — 2026-09-28

Full developer / architect / pentest review of 4.3.4. Every item below was reproduced or traced end-to-end before being fixed, and each fix landed test-first.

### Fixed

- **A fresh SQLite install crashed at startup (regression since 4.2.1).** `init_db_pool()` creates the SQLite file (WAL PRAGMA) before `backup_before_migrations()` runs, and that function decided "the DB already exists" from the file alone — so a brand-new install read `settings.backup_enabled` from a table that did not exist yet: `sqlite3.OperationalError: no such table: settings`. The zero-config quick start in the README was broken; 4.2.0 starts, 4.3.4 does not. An existing DB is now detected by its `schema_migrations` table on both dialects, as MariaDB already did.
- **Deleting from Radarr/Sonarr could hit the wrong instance in multi-instance setups.** The queue stored only the bare numeric `radarr_id` / `sonarr_id` / `sonarr_series_id`, not which server issued it. `radarr_delete_by_id()` tried that id on *every* configured Radarr and stopped at the first success, and the Sonarr delete helpers silently used the default server — with two instances, an unrelated movie or series sharing the id could be removed (Sonarr `episodefile` deletes files on disk). The queue now records `arr_server_url` (migration `m016`, both dialects) at scan time, and deletion targets exactly that server. Rows written before this release resolve through the single configured server, or a file-path match when several are configured, and otherwise **refuse to delete** and report the failure rather than guess. Single-instance setups behave as before.
- **`_resolve_arr_ids()` stored the whole `(id, url, key)` tuple as `radarr_id`** on the legacy-conditions path (the cached Radarr lookup returns a tuple). Now unpacked.
- **`get_db()` left a MariaDB read transaction open when the task was cancelled** (`asyncio.CancelledError` is a `BaseException`, the cleanup only caught `Exception`) — the 4.3.4 stale-snapshot bug through another door, reachable from the 1 h deletion / 2 h scan timeouts. Rollback now runs on any exit; if the rollback itself fails, the connection is closed instead of returned dirty to the pool.
- **The "pytest passed, then hung forever" exit was not fully fixed by 4.3.3.** Root cause found in aiosqlite 0.20: `Connection._connect()` only cleans up on `except Exception`, so a task cancelled while the connection was still opening (e.g. the storage prewarm cancelled at shutdown) left its non-daemon worker thread running forever. SQLite connections are now opened through a helper that marks the thread daemon and stops it on any exception. Five consecutive full-suite runs exit cleanly with a leak probe reporting 0 live connections (previously about one run in two hung).
- **Rate limiting counted every call, not failures.** Reproduced: the 6th *legitimate* call in 5 minutes was rejected — Plex's own play/pause/resume/stop/scrobble webhooks (scrobbles silently dropped), `/auth/refresh` (six page reloads logged you out) and the public dashboard. Each attempt is now recorded atomically on entry — so a burst of parallel guesses is still capped (a new test fires 10 concurrent wrong-password logins; before this fix all 10 got through) — and released again when the request succeeds.
- **Plex poster overlays were never restored after a restart or a worker switch.** Which items carried the "deleted in X days" overlay lived in a module-level dict, lost on restart and not shared between workers. Now persisted in a `plex_overlays` table (migration `m017`).
- **`reevaluate_library_queue()` treated every item as never watched when the media server returned no users** (outage, bad key). It now aborts like the main scan does.
- **Destructive actions failed silently in the UI.** Ignore / delete now / purge (queue), requeue / remove (ignored) and rule deletion had no error handling, and the global interceptor only surfaces 422/429/5xx — a 403/404 closed the confirmation dialog as if it had worked. They now report the failure (all 8 locales) and keep the dialog open.
- **Protected-route detection was a hand-copied list** in `api/client.js`; a new single-segment route would have been treated as the public `/:slug` page and skipped the token refresh. Router and client now share one route table (`router/paths.js`), with a drift test.
- **Several backend test files failed when run on their own** (`no such table: settings`) because they relied on another file having initialised the DB first. Their fixtures now initialise the schema themselves.

### Security

- **`GET /api/settings/media-servers` returned Emby/Jellyfin/Plex API keys in clear**, bypassing the `***` masking that `GET /api/settings` applies; the settings page loaded them on every visit. Keys are now masked, a masked key sent back on save keeps the stored one, and the eye toggle reveals a key through a dedicated authenticated endpoint (`GET /api/settings/media-servers/{id}/reveal`).
- **The public dashboard exposed the internal server URL** when a server had no external URL configured (`ext_url or url`). Only `ext_url` is published now.
- **Secrets were stored in plaintext when `HYGIE_ENCRYPTION_KEY` was unset.** With SQLite, a Fernet key is now generated once and persisted next to the database (`.encryption_key`, mode 600 — back it up with the DB). An existing key file is never overwritten; with MariaDB no key is generated (the data directory may not share the database's persistence), and setting `HYGIE_ENCRYPTION_KEY` remains the recommended configuration everywhere. The environment variable always wins.
- CI: every third-party GitHub Action is pinned to a commit SHA, and the no-op `deploy.yml` (its SSH secrets were never configured) is removed.

### Tests

- 715 backend tests (up from 661) and frontend tests now cover `safeUrl`, the 401 → single-refresh flow and the route table. The CI coverage gate goes from 50 % to 60 % (measured: 64 %) so coverage can no longer silently regress.

---

## [4.3.4] — 2026-09-19

### Fixed

- **`get_db()` left a MariaDB read snapshot open on every pooled connection, producing false "job at a standstill" alerts.** The pool runs with `autocommit=False`, so even a bare `SELECT` opens a REPEATABLE-READ transaction; `get_db()` handed the connection back to the pool without ending it, and every later read on that connection saw the frozen snapshot until some unrelated write happened to commit. Observed in production on 2026-09-18/19: `warn_if_job_starved()` (added in 4.3.2), running on the worker that lost the advisory-lock race, read a stale `job_history` and logged ERROR + fired a Discord alert "Vérification des suppressions : aucune exécution depuis 180/240/300/360 min" eight times, while `job_history` showed the deletion check completing every single hour. `get_db()` now rolls back when the block exits cleanly (rollback on error is unchanged), ending the transaction before the connection is released. Rollback rather than commit keeps the existing semantics: callers commit explicitly, and work left uncommitted was already discarded (aiomysql's pool closes a connection whose `server_status` is `IN_TRANS`, which writes set and SELECTs do not — exactly why the read snapshot slipped through). SQLite was never affected (a connection per call), which is why no test could see it: the new suite pins the contract on the MariaDB branch with a fake pool, and two live-MariaDB tests (`TEST_MARIADB_URL`) replay the reproduction — the freshness test fails with `assert 1 == 2` without the fix, while the "uncommitted write is still discarded" test passes both before and after.

---

## [4.3.3] — 2026-09-18

### Fixed

- **The CI test step hung for 10 minutes after pytest had already reported every test as passed**, which skipped the image build and the release for v4.3.2. Root cause: `get_storage()` spawns its stale-while-revalidate refresh with `asyncio.create_task(_fetch_storage_data())` and hands ownership to nobody. When the event loop goes away while that task is suspended inside `async with get_db()`, the context manager's `__aexit__` never runs — and under SQLite it owns an `aiosqlite.Connection`, which is a `threading.Thread` created **without** `daemon=True`. The thread stays blocked on its queue and `threading._shutdown()` joins it at interpreter exit, forever. A leak probe over the suite measured 2361 aiosqlite connections created and 2 still alive at the end, both traced to `routers/storage.py` → `db/engine.py:get_db`; whether a given run leaks depends on where the abandoned task was suspended, which is why it looked like a flake. `cancel_storage_refresh()` now owns the task, the app shutdown calls it, and a conftest fixture cancels it after every test. Probe re-run: 0 connections alive.
- **`tests/test_migrate_to_mariadb.py`'s `sqlite_db` fixture called `asyncio.run()`**, closing the event loop pytest-asyncio had set up and leaving "no current event loop" for anything ordered after it. Converted to an async fixture.

### Security

- **`vitest` 4 → 5** (with `@vitest/coverage-v8`), clearing GHSA-82fw-gwwq-j7x9 (path traversal / arbitrary file read via `@vitest/mocker` redirect mock) and the two advisories it dragged in transitively. `npm audit` now reports **0 vulnerabilities** at every severity, down from 6. The 41 frontend unit tests, lint and build all pass on vitest 5.

---

## [4.3.2] — 2026-09-18

### Fixed

- **The MariaDB advisory lock was never released, silently stopping the scheduled jobs.** `GET_LOCK()` is bound to the connection that issues it. `MariaDBAdvisoryLockBackend.acquire()` ran it inside `async with _pool.acquire()`, so the connection went back to the pool still holding the lock, and `_release_async()` then ran `RELEASE_LOCK()` on a *different* pooled connection — which returns 0 and releases nothing. Every subsequent `GET_LOCK(name, 0)` returned 0, `run_scan()` / `run_deletion()` raised `LockNotAvailable` and returned at debug level with no `job_history` row, and the job simply stopped happening until the stranded connection was closed by MariaDB's `wait_timeout`. Observed in production: `IS_USED_LOCK('hygie_scan_lock')` pointing at an idle `Sleep` connection with no scan running, four consecutive scheduled scans skipped over 24 h, and chronic hourly gaps in the deletion check. The lock now keeps its connection for its whole lifetime and releases on that same connection.
- **A job skipped on every cycle looked exactly like a job skipped once.** In a multi-worker deployment one worker always loses the lock race, so the skip is debug-level by design — which is what made the above invisible. `warn_if_job_starved()` now turns "skipped again" into a claim that can fail: when the last completed run of a job is older than three configured intervals, it logs an ERROR and raises a Discord alert.
- **`bandit` flagged the two new `executemany()` statements** (B608, f-string SQL) — the interpolated fragment is a module constant and every value is bound; annotated `# nosec B608` like the rest of the project's dynamic-column SQL. This broke the `Tests` workflow on `main` for v4.3.1 (the image build on the tag was unaffected).

### Security

- **`npm audit --audit-level=high` was failing the `Tests` workflow** on a high-severity `browserslist` advisory (GHSA-c83g-rgw3-j3cx unbounded memory growth, GHSA-73wf-gq98-2v4g prototype write via untrusted `browserslist-stats.json`), reached transitively through the build toolchain. `npm audit fix` aborts on this lockfile (`Cannot read properties of null (reading 'edgesOut')`), so the three affected transitive packages are pinned through `overrides` instead — reproducible in CI, unlike an `audit fix` run: `browserslist >=4.29.0`, `baseline-browser-mapping >=2.11.25`, `postcss-selector-parser >=7.1.6`. Frontend unit tests (41), lint and build all pass on the updated tree.
- Remaining after this: 3 **moderate** advisories on `vitest` / `@vitest/mocker` / `@vitest/coverage-v8` (GHSA-82fw-gwwq-j7x9). They are below the CI threshold, affect only the test runner, and the fix is a major upgrade (vitest 4 → 5) — deliberately left for its own change.

---

## [4.3.1] — 2026-09-18

### Fixed

- **A series being actively watched was queued for deletion and displayed as "never watched".** Four independent defects combined to produce it (found investigating a 123-episode series, 78 of them watched, whose most recent play was the day before it was scheduled for deletion):
  - **`update_activity_log_batch()` used a two-argument `MAX()`**, which is an aggregate on MariaDB and takes exactly one argument — the statement failed with a syntax error on every scan. In production the refresh of `last_played` / `view_count` from the Emby activity log **never ran at all**. SQLite accepts the two-argument form, so the test suite could not catch it; the SQL now uses a portable `CASE` expression, and a test asserts no two-argument `MAX()` survives in `repositories.py`.
  - **`get_library_user_data()` swallowed every fetch error** — a non-200 response or a transport failure mid-pagination returned whatever had been collected so far (possibly nothing) with no log. A missing entry in that mapping means "never watched" to every caller, so a transient Emby failure silently made watched media eligible for deletion. It now raises `MediaServerUnreachable` and aborts the library scan. `get_users()` returning `[]` on a non-200 is now logged, and a scan that gets an empty user list for an Emby/Jellyfin server is cancelled outright (ERROR log + Discord alert) instead of treating the whole library as unwatched.
  - **Consolidated season/series queue entries copied their watch state from an arbitrary anchor episode** (the one with the highest `delete_at`) instead of aggregating the group, and their synthetic `emby_id` (`sonarr-series:304`) meant the activity-log refresh — keyed on real Emby ids — could never reach them. They now carry the most recent play and the highest view count of the group, and each scan of a season/series library refreshes the watch state of the pending consolidated rows it covers.
  - **Nothing re-checked the watch state before deleting.** Queueing happens once, at scan time; a pending row is never re-evaluated afterwards, so a media someone started watching during the grace period was still deleted on its `delete_at`. A last-chance guard now drops from the deletion batch — and removes from the queue — every item played after its `detected_at`. Because the stored `last_played` is only as fresh as the last scan (6 h by default) while the deletion job runs hourly, the guard first re-reads the watch state of the due items from the media server (one activity-log fetch per server, plus a Series/Season resolution for each consolidated row — a handful of requests, not a library sweep). A server whose watch state cannot be read has its items left queued for the next run rather than deleted on unknown state.

### Changed

- **`get_play_activity()` now raises instead of returning a partial activity log.** A truncated log means "these items were never played" to its callers; the scan paths that can tolerate a missing log still catch it and continue with an empty one, while the deletion guard uses it to postpone.
- **A library skipped mid-scan because its watch data is unreadable now raises a Discord alert** (when `discord_alert_scan_failure` is on), not just an ERROR log. Such a library stops refreshing its queue entirely — the silence around that is what let the incident go unnoticed.
- **`backend/routers/libraries.py` never defined `logger`** while using it in three places: `POST /api/libraries/test/{service}` raised `NameError` instead of returning its 404 / failure message whenever a service test failed or an unknown service was requested. (`ruff` does not select `F821` in this project, so it went unflagged.)

---

## [4.3.0] — 2026-08-10

### Fixed

- **A failed deletion on Emby/Radarr/Sonarr was silently reported as successful.** The deletion pipeline discarded the boolean success/failure return of the media-server and arr-removal steps and only aborted on an unhandled exception — but those clients already caught their own errors internally and returned `False` instead of raising. A transient failure (server down, timeout, non-2xx response) during a Movie or single-Episode deletion (the two most common cases) meant the queue item was still marked `deleted`, while the file could still exist on the media server and/or Radarr/Sonarr could still be tracking it — a silently orphaned entry with no indication anything went wrong. Only the consolidated season/series delete path computed the right outcome (and even there, the pipeline didn't act on it). Every step now correctly propagates failure; a genuinely failed deletion is marked `error`, not `deleted`.
- **`mysqldump` was never installed in the Docker image** — `backup.py`'s MariaDB backup path (both the scheduled job and the pre-migration safety snapshot added in 4.2.1) would fail with `FileNotFoundError` the first time anyone actually ran it against MariaDB with `backup_enabled=true`. `mariadb-client` is now installed unconditionally (previously only pulled in by the separate embedded-MariaDB build mode, which most deployments don't use).
- **Season/series consolidated deletion accepted more eligible episodes than Sonarr's own file count for the group** (`len(eligible) >= total` instead of `== total`) — a data-consistency anomaly (duplicate scan pagination, stale cache) would have been silently treated as "complete" instead of falling back to per-episode handling.
- **A mid-scan Emby pagination failure (circuit breaker open, timeout) looked identical to reaching the end of the library** — both return zero items, so the scan just stopped with no indication remaining items were never evaluated. Now logs a distinct warning naming how many items were covered vs. the library's known total.

### Performance

- **`POST /api/media/enrich-seerr`** resolved each item's Seerr requester via a full paginated re-scan of Seerr's request list — for an N-item queue, that's up to N full scans to find N matches. Now builds one cached lookup table up front (the same helper the scanner already uses).
- **`POST /api/media/regenerate-posters`** now fetches poster URLs concurrently (bounded, 5 at a time) instead of one HTTP round-trip at a time; database writes stay sequential.

### Added

- **Test coverage for previously-untested surfaces** found in the 2026-08-10 audit: `backend/backup.py`'s core functions (`run_backup`, `list_backups`, SQLite/MariaDB backup internals, path validation) and five API routers that had zero direct endpoint tests (`backup`, `calendar`, `database`, `expert_rules`, `ignored`).

### Changed

- `requirements-dev.txt`: `pytest-cov` and `ruff` are now pinned to exact versions, matching the rest of the project's dependency discipline.
- Documentation accuracy pass: `CONTRIBUTING.md` (missing `frontend/vue/`, stale Python version), `.env.example` (`HYGIE_ENCRYPTION_KEY` is recommended not required, `WORKERS` constraint clarified), `ARCHITECTURE.md` (stale migration range).

---

## [4.2.1] — 2026-08-10

### Added

- **A safety backup now runs automatically right before startup migrations**, on top of the existing scheduled/manual backups. `run_backup()` (SQLite online copy / MariaDB `mysqldump`) already existed but was only ever wired as a periodic job or a manual API trigger — never invoked immediately before `run_migrations()` touches the schema. A migration that fails or misbehaves mid-run (the class of bug behind the v4.1.1 regression) previously had no recovery path short of a manual restore. Skipped on a fresh install (nothing to snapshot yet) and when `backup_enabled` is off (only the periodic-interval throttle is bypassed, not an explicit opt-out); fails open (logs and continues) so a backup problem never blocks startup.

### Changed

- **Internal cleanup, no behavior change**: deduplicated the Radarr/Sonarr API clients (shared credential-fallback, poster-extraction, connection-test, and multi-server-lookup helpers moved to `arr_clients/shared.py`), and split the two largest functions in the codebase — FastAPI's startup/shutdown `lifespan()` and the Emby scanner's `_scan_library()` — into smaller, named steps. Both were flagged by the 2026-08-09 audit as the last deferred cleanup items.

---

## [4.2.0] — 2026-08-09

### Security

- **66 known Python CVEs fixed.** `cryptography` 44.0.3→50.0.0, `pillow` 11.1.0→12.3.0, `PyJWT` 2.10.1→2.13.0, `jinja2` 3.1.5→3.1.6, `python-multipart` 0.0.20→0.0.32, `aiomysql` 0.2.0→0.3.2, and `fastapi` 0.115.6→0.141.1 (pulls a patched `starlette` 0.41.3→1.6.0 transitively). Verified clean with a live `pip-audit` run, plus the full backend test suite green against the new versions.
- **7 npm vulnerabilities fixed** (6 high, 1 moderate): `axios` bumped past the vulnerable `<1.17.0` range, `postcss` patched, `vite` 5→6 (pulls patched `esbuild`; `vitest` already required vite ^6). `npm audit` now reports 0 vulnerabilities.
- **`pip-audit`, `bandit`, and `npm audit` are now enforcing in CI** (were `continue-on-error: true` since they were added — they were finding the above issues on every run with nobody looking). Bandit's 24 SQL-identifier findings (`B608`) were reviewed individually against the actual code (identifiers are all hardcoded lists/allowlists, never user input — SQL values already went through bound placeholders everywhere) and annotated with a one-line `# nosec` justification each rather than suppressed in bulk.

### Fixed

- **The zero-config SQLite quick start (`docker compose up -d`) failed outright** with "required variable DB_MARIADB_PASSWORD is missing a value", even though the separate `mariadb` service is profile-gated (`--profile mariadb`) and never starts otherwise. Compose interpolates `:?`-required variables for every service in the file before profile filtering runs, so this broke `docker-compose.yml` on its own — not just the dev override. The "must be set" check now runs in the `mariadb` entrypoint (which only executes when that service actually starts) instead of at compose parse time.
- **A corrupted/non-numeric server id in storage crashed the entire "add media server" endpoint** while computing the next free id. Malformed entries are now skipped (with a warning logged) instead of raising.
- **The scheduler status poll (sidebar status ring) failed silently on API errors**, leaving stale scan/deletion timers on screen with no indication anything was wrong. It now flips the status ring to the existing "unknown" state, same as a server-health failure.

### Performance

- Added missing indexes on `media_queue`: `seerr_user_id`, `radarr_id`, `sonarr_id`, `tmdb_id` — queried on the Seerr enrichment and deletion-pipeline id-lookup paths without one.

### CI

- `ci.yml` no longer runs on every push to `main` and every PR — it duplicated `test.yml`'s already-comprehensive MariaDB test run for no extra signal. It now only fires on tag pushes, which is also its trigger for the docker build/release job.

### Tech debt

- **66 → 0 unused imports** (`ruff` `F401`), now enforced in CI (was explicitly disabled). The `arr_clients` re-export barrel declares an explicit `__all__`; imports that exist purely as `mock.patch(...)`/monkeypatch targets for the test suite are kept with a documented `# noqa: F401` rather than deleted.
- **`db/encryption.py` and `db/migrations.py`'s `run_migrations()` had zero direct tests** despite carrying, respectively, all API-key/webhook secret encryption and the append-only migration history responsible for the v4.1.1 regression class. New tests cover both, including the specific property that a failed migration must never be marked applied (so it retries on the next boot instead of leaving the DB half-migrated).

### Docs


**Deliberately deferred** (larger refactors, same items already deferred in the 2026-07-08 review): service layer extraction, `radarr.py`/`sonarr.py` deduplication, god-function splits (`lifespan`, `_scan_library`).

---

## [4.1.2] — 2026-07-08

### Fixed

- **The queue's "time left" label showed "Demain" on the final day even when deletion was an hour away.** `daysRemaining` used `Math.ceil` on a day-fraction, so anything under 24h rounded up to 1 day → "Demain". Time remaining is now bucketed by a pure, unit-tested helper (`utils/timeRemaining.js`): under an hour shows the imminent label, 1–23h shows `dans {n}h` (new `days.inHours` i18n key, all 8 locales), and only ≥24h shows "Demain"/`dans {n}j`.
- **A failed-then-retried deletion could send a duplicate "supprimé" Discord notification.** `DiscordNotifyStep`'s idempotency guard relied on the `now` marker written by `update_queue_status`, which only records it for the `deleted`/`deleting` statuses — a deletion that ended in `error` left no marker, so the retry re-notified. The step now persists the marker itself, right after sending.
- **The reveal (eye) toggle on the qBittorrent proxy URL and both Discord webhook fields showed the mask (`***`) instead of the real value.** The Discord fields only flipped the input `type` without fetching the secret; the proxy URL field had no eye toggle at all. Both now reveal the real stored value via `revealSetting`, like the other password fields.
- Timers are now cleared on unmount in `ToastNotification`, `QueueView`, and `IgnoredView` (stray `setTimeout`/debounce handles could fire a ghost callback after navigation).

### Changed

- **New brand logo.** Set as favicon, apple-touch icon, and PWA icons (192/512), and shown inside the sidebar status ring. The UI accent was retinted from indigo to the logo's teal/cyan (`#22c1d6`) across `style.css` and `tailwind.config.js`, plus the status-ring fallback colors. README updated to the new logo.

### Security

- **SSRF: poster/artwork fetches followed redirects without re-validation.** `collection.py`, `plex_collection.py`, and `scanner/_emby_scanner.py` fetched `poster_url` (from media metadata) with `follow_redirects=True` but no per-hop guard, so a trusted host could 30x-redirect the fetch to `127.0.0.1` or `169.254.169.254`. All four call sites now go through `guarded_image_get()` in `db/utils.py`, which re-validates every hop against loopback/link-local (RFC1918 LAN stays allowed, matching the image proxy). Covered by `tests/test_ssrf_poster_guard.py`.

### CI

- The backend coverage/lint/schema gate (`test.yml`) now runs against a live MariaDB service in addition to SQLite — previously the comprehensive gate was SQLite-only, so the dual-dialect paths that broke prod (v4.1.1) were only exercised by the separate `ci.yml` job, which runs neither coverage, lint, nor the schema check.
- Added non-blocking security scans to CI: `pip-audit` (Python deps), `bandit` (backend code), and `npm audit` (frontend). Drop `continue-on-error` to make them enforcing once the baseline is clean.

---

## [4.1.1] — 2026-06-23

### Fixed

- **Sidebar lost the version number, the next-scan/next-deletion countdown, and the library tree after the v4.x token-storage migration.** `status.js`'s `start()` and `AppSidebar.vue`'s `onMounted()` still gated on `localStorage.getItem('hygie_token')` — a key the access token stopped being written to once it moved to in-memory storage + an httpOnly refresh cookie (see 4.0.x security hardening). The guard was therefore always false even when logged in, so `servers.fetch()`, `fetchScheduler()`, and the `/version` fetch never ran. Both now gate on the real auth state (`useAuthStore().isLoggedIn`). `PublicView.vue`'s admin-bypass-the-public-password check had the same stale-key bug, fixed the same way (`tokenStore.getToken()`).
- **`POST /api/auth/logout` could 500 with a MariaDB `ER_CHECKREAD` (1020, "Record has changed since last read … try restarting transaction")** on `revoke_refresh_token` under concurrent REPEATABLE-READ transactions — same error class as the 4.0.6 `REPLACE INTO` fix, on a plain `UPDATE` this time. `DbConn.execute`/`execute_write` now retry the statement (up to 2 attempts) on error 1020 specifically, since MariaDB's own message names the correct remedy.
- **`seerr_user_rules.name` was missing from the MariaDB schema** — `seerr_rules.create_rule`/`update_rule` write it on every request, so creating or editing a per-user Seerr grace-period rule 500'd with "Unknown column" on any MariaDB deployment. New migration `m015` backfills it (and four other columns present in the SQLite DDL but absent from MariaDB's, found via a new schema-parity test) on existing databases; both dialects' DDL now match.

### Security

- **SSRF (authenticated): `/api/settings/test-arr`, `/sync-arr-from-seerr`, and `/media-servers/{id}/test` accepted any URL** — unlike the image proxy these aren't whitelisted (testing a not-yet-saved server is the point), so a compromised admin session could use the server to probe loopback addresses or the cloud metadata endpoint (`169.254.169.254`) and read the response. Now blocked the same way the image proxy blocks DNS rebinding; RFC1918 LAN addresses stay allowed. `sync_arr_from_seerr` additionally re-validates every redirect hop (it sets `follow_redirects=True`), closing a bypass where the initial-URL check alone could be sidestepped by a 302.
- **Plex webhook had no rate limit** on the secret comparison — every other sensitive endpoint (login, refresh, setup) already did. Brute-forcing `plex_webhook_secret` is now rate-limited like the rest.
- **`HYGIE_TRUST_PROXY` misconfiguration behind a reverse proxy/tunnel now logs a warning** the first time an `X-Forwarded-For` header arrives while untrusted — `StartupValidator` only caught this via `HYGIE_ALLOWED_ORIGINS`, which stays unset on deployments (e.g. behind a Cloudflare Tunnel) that don't need CORS configured.
- Public dashboard slug comparison now uses `hmac.compare_digest`, for consistency with the password check next to it.

### Tests

- New: `tests/test_schema_parity.py` (diffs every shared table's declared columns between the SQLite and MariaDB DDL), `tests/test_db_retry.py` (MariaDB 1020 retry behavior), plus SSRF/rate-limit/slug regression tests in `tests/test_security_hardening.py` and `tests/test_auth.py`.

---

## [4.1.0] — 2026-06-18

### Fixed

- **Consolidated season/series deletion left qBittorrent, Sonarr monitoring, and Emby out of sync with what was actually deleted.** When `deletion_unit` is `season` or `series`, Hygie collapses every eligible episode into a single queue entry and bulk-deletes the files via Sonarr — but three separate bugs meant the rest of the stack never caught up:
  - `sonarr_get_torrent_hash()` resolved a qBittorrent hash by grabbing the *first* `downloadId` found anywhere in the series' Sonarr history, regardless of which episode it belonged to. For a season/series spanning more than one download (season packs, per-episode grabs, replaced releases), this could "delete" a torrent unrelated to any of the files actually removed — qBittorrent's delete endpoint returns 200 even for a hash matching no torrent, so Hygie logged success while the real torrent(s) sat untouched on disk. Replaced with `sonarr_get_torrent_hashes_for_group()`, which maps episodeFile → episode → history correctly and returns every distinct hash actually backing the group; `QbitStep` now acts on all of them.
  - `sonarr_delete_series()` / `sonarr_delete_season()` wiped the episode files but left the series/episodes `monitored=true` in Sonarr, so Sonarr could re-grab the now-"missing" episodes on its next RSS sync — silently undoing the deletion. Both now unmonitor after a successful file wipe (series: full series object PUT; season: bulk `episode/monitor` PUT for just that season).
  - `MediaServerStep` skipped Emby entirely for consolidated entries ("synthetic entries have no media server file" — false for a real series), leaving stale library entries behind. It now resolves the real Series/Season item by its on-disk path (`emby_client.find_item_by_path()`, exact-path-verified) and deletes it.
- **`_delete_from_arr()` could misroute a single per-episode deletion into a whole-season wipe.** A normal `deletion_unit=episode` row carries `sonarr_id` (its own episode file id) *and* `sonarr_series_id`/`season_number` — the scanner sets all three together for every regular episode — so the season/series branches (keyed only on `sonarr_series_id`/`season_number`) could fire for a single-episode delete and call `sonarr_delete_season()`, removing every file in that entire season. Found via code review while fixing the above; the dispatcher now requires `sonarr_id` to be absent before treating a row as consolidated.

### Tests

- New regression coverage: `tests/test_sonarr_consolidated_deletion.py`, `tests/test_deletion_pipeline_consolidated.py`, `tests/test_delete_from_arr_dispatch.py`, plus `find_item_by_path()` cases in `tests/test_emby_client.py`.

---

## [4.0.6] — 2026-06-18

### Security

- **MariaDB rate limiting no longer falls back to per-process memory** — in multi-worker deployments (the documented production topology), failed-login rate limiting silently used an in-memory counter per worker instead of the shared `rate_limit` table, multiplying the effective limit by the worker count and resetting it on every restart. Now backed by the database on MariaDB too, in its own module (`backend/_rate_limit_backend.py`) so the raw-driver `%s` placeholders stay out of the dialect-translated query layer.
- **Image proxy: the DNS-rebinding check now re-runs on every redirect hop**, not just the initial request — a whitelisted host's DNS could be rebound between the first request and a followed redirect.
- **Emby circuit breaker wiring completed** — `get_library_user_data` and `get_play_activity` (both scan-critical) now route through the same per-server circuit breaker as the rest of the Emby client, matching the documented architecture and avoiding unbounded retry storms when Emby is down mid-scan.
- **REPLACE INTO replaced with INSERT ... ON DUPLICATE KEY UPDATE for MariaDB** — `REPLACE INTO` does DELETE+INSERT internally; under REPEATABLE-READ with multiple Uvicorn workers, concurrent transactions on the settings table caused `ER_READ_CHANGED_ROW` (error 1020). Also adds rollback in `get_db()` so failed MariaDB transactions are cleaned up before the connection returns to the pool.
- **Frontend: access token moved out of localStorage** — it now lives in memory only (`api/tokenStore.js`) and is re-minted from the httpOnly refresh cookie on page load via a silent `/auth/refresh` call, closing the gap where any injected script could read it from localStorage.
- **Frontend: dynamic `:href` bindings now validate the URL scheme** (`utils/safeUrl.js`) before rendering — Vue does not auto-escape `:href`, so an unsanitized `javascript:` URL in a Seerr request link or media-server URL would have executed in the authenticated origin.
- **Legacy fallback UI (`frontend/static/js/libraries.js`)**: two library-name interpolations were unescaped (a `data-n` attribute and an `<option>` body) — a stored DOM-XSS path, now escaped consistently with the rest of the file.
- **Dependency: `npm audit fix`** — patched the `form-data` CRLF-injection advisory pulled in transitively via axios.
- **Dockerfile: dashboard icon downloads are now sha256-verified**, matching the integrity checking already in place for the bundled Font Awesome assets.

### Fixed

- **`CREATE INDEX IF NOT EXISTS` on MariaDB** — that syntax only exists on MariaDB ≥ 10.5 and is a hard syntax error on MySQL and older MariaDB, which could break schema init outright on those versions. Indexes are now created unconditionally with the "already exists" error tolerated in code, giving the same idempotency across every MariaDB/MySQL version.
- **New indexes**: composite `media_queue(status, delete_at)` (the hottest query in the app) and `libraries(server_id)`.
- **Seerr/Jellyseerr pagination** — `_seerr_pages` no longer raises `AttributeError` if a Seerr instance returns a bare JSON array instead of `{results, pageInfo}` (seen on some older/proxied variants); it now treats that page as the final one instead of aborting the whole request-cache build.
- **Deletion stats for multi-Radarr/Sonarr setups** — `SizeLookupStep` queried only the legacy default server for file size, so it could silently report 0 (or the wrong movie/series) when `radarr_id`/`sonarr_series_id` belonged to a different configured server. New `radarr_get_any()` / `sonarr_get_series_by_id_any()` helpers check every configured server, the same way `radarr_get_torrent_hash_any()` already did.
- **Deletion: exceptions escaping `asyncio.gather` are no longer dropped silently** — they're now logged and counted as errors instead of just being absent from the success count.
- Minor robustness fixes: `overlay.py` used the deprecated `asyncio.get_event_loop()`; `collection.py` could raise on a malformed Emby `/Users` response; `services/arr_service.py` swallowed the masked-API-key lookup error with a bare `pass` instead of logging it; `db/repositories.py` no longer silently swallows a failed rollback in the batch-insert error path.

### Frontend

- Removed the "X au total" sub-label under the dashboard's "En attente" stat — it always echoed the same total as the pending count and added no information.
- 429 (rate-limited) API responses are now surfaced to the user as a toast instead of failing silently.

### Tests

- Added a `_reset_circuit_breakers` autouse fixture (`tests/conftest.py`) — the circuit-breaker registry is process-global and wasn't reset between tests, so a breaker tripped OPEN by one test's failure simulation could leak into an unrelated later test sharing the same service name.

---

## [4.0.5] — 2026-06-15

### Security

- **HSTS header added** — `Strict-Transport-Security: max-age=63072000; includeSubDomains` is now sent by the application layer so that direct access (without Cloudflare/Nginx in front) is also protected.
- **Public dashboard: password no longer accepted via query parameter** — the `?password=` query param was leaking the credential in reverse-proxy and Cloudflare access logs. Password must now be supplied via the `X-Dashboard-Password` HTTP header.
- **Plex webhook: path-based endpoint added** — a new `POST /api/plex/webhook/{token}` endpoint is available as the recommended URL for new Plex webhook installations. The legacy `?secret=` form remains for backward compatibility. Both still appear in access logs — use HTTPS (Cloudflare tunnel) and restrict log access.
- **Refresh token removed from JSON response body** — `login`, `setup`, and `change-password` no longer return `refresh_token` in the JSON body. The token is delivered exclusively via the httpOnly cookie (`hygie_refresh`), preventing XSS exfiltration from JavaScript. The `/api/auth/refresh` endpoint still accepts a body token as fallback for programmatic clients.
- **Backup path validation** — `backup_path` in settings now rejects paths targeting system directories (`/etc`, `/root`, `/proc`, `/sys`, `/dev`, etc.) to prevent an authenticated admin from using the backup write path as a filesystem primitive.
- **jobs/history limit bounded** — `GET /api/jobs/history?limit=` is now capped at 1 000 (was unbounded); requests with higher values return 422.
- **Startup warning: HYGIE_TRUST_PROXY not set with public origins** — Hygie now logs a WARN at startup when `HYGIE_ALLOWED_ORIGINS` contains a non-localhost domain but `HYGIE_TRUST_PROXY` is not enabled. Without this, rate limiting uses the shared proxy IP instead of real client IPs.
- **qBittorrent compose healthcheck** — the Docker Compose healthcheck for the `qbittorrent` service no longer embeds `${QB_PASSWORD}` in the command (visible via `docker inspect`); replaced with a credential-free HTTP connectivity check.

---

## [3.6.3] — 2026-06-11

### Fixed

- **Discord IDs from Seerr came back empty for every user** — recent Seerr/Jellyseerr versions replaced the single `discordId` string with a `discordIds` list in `/api/v1/user/{id}/settings/notifications`; Hygie still read the legacy field, so auto-detected Discord IDs (used for mentions in deletion notifications) silently disappeared. The new list format is now read (first entry wins), with fallback to the legacy `discordId` string for older Seerr versions. Affects both the Seerr users listing (`seerr_get_users`) and the per-user mention resolution (`_resolve_discord_id`).

---

## [3.6.2] — 2026-06-11

### Fixed

- **Series were silently excluded from scans whenever a Seerr user filter was active (CRITICAL)** — `seerr_user_id` was resolved from the item's own `ProviderIds.Tmdb`, but Emby/Jellyfin **Episode** items never carry the series-level TMDB id (only episode Tvdb/Imdb ids), while the Seerr request cache is keyed by the series `tmdbId`. The lookup therefore always returned `None` for episodes, and any expert rule with a `seerr_user_id IN […]` condition or library `user_include`/`user_exclude` filter excluded **all series** — movies were unaffected. The scanner now builds a per-library `{SeriesId → series tmdb}` map (fetched lazily on the first episode encountered, circuit-breaker protected, fail-soft) and resolves episodes through their parent series. Queue entries for episodes now also store the series TMDB id, fixing the Seerr request link and the poster fallback for series.

---

## [3.6.1] — 2026-06-10

### Fixed

- **MariaDB mode was broken for every runtime write (CRITICAL)** — MariaDB is documented as fully supported, but the database initialised and then failed on the first write. Three independent bugs, none caught because no test ever wrote to a live MariaDB (the schema tests are parse-only and the migration tests are dry-run):
  - **SQLite-only upsert syntax** — `INSERT OR REPLACE` / `INSERT OR IGNORE` raise `ERROR 1064` on MariaDB. `DbConn` now rewrites them to `REPLACE` / `INSERT IGNORE`. This affected saving any setting, saving media servers, ignoring media, and threshold notifications.
  - **Reserved word `key`** — the `settings.key` column was referenced unquoted in runtime queries (`settings_store`, `encryption`, `media_servers`, `migrations`), a syntax error on MariaDB. Now backtick-quoted (valid on both dialects).
  - **Startup ordering** — `init_db()` and `run_migrations()` ran before `init_db_pool()`, so `get_db()` raised "pool not initialized" on MariaDB before any table was created. The pool is now initialised first; schema/migrations are skipped (with a clean CRITICAL) if it fails.
  - Literal `%` (LIKE wildcards baked into SQL) is now doubled to `%%` so aiomysql's printf-style query formatting doesn't fail.
  - A live MariaDB service was added to CI so these write paths are exercised on every run.
- **qBittorrent torrent matched by name substring** (`qbit_client.py`) — `qbit_find_by_path` matched a torrent whenever its name was a substring of the file path (e.g. torrent "Dune" matched `/movies/Dune Part Two/…`). Since the resulting hash is used to tag or delete the torrent, this could act on the wrong torrent. Matching is now exact on `content_path` or file-inside-folder only.

### Security

- **Public dashboard password no longer sent in the query string** (`PublicView.vue`) — the password was passed as `?password=…`, leaking into server access logs, browser history and the Referer header. It now travels in the `X-Dashboard-Password` header (already supported server-side).

---

## [3.6.0] — 2026-06-10

### Security

- **SSRF hardening of the image proxy** (`proxy.py`) — The whitelist now matches `(host, port)` instead of hostname alone, closing a port-scanning oracle through whitelisted hosts. Redirects are followed manually (max 3 hops) with every hop re-validated against the whitelist — a whitelisted host can no longer redirect the proxy to an internal target. The poster proxy no longer follows redirects at all.
- **Plex webhook is now fail-closed** (`plex_webhook.py`) — Events are rejected with 403 until `plex_webhook_secret` is configured; previously an unconfigured secret accepted any caller, letting anyone forge scrobble events and shift `last_played` to delay or prevent deletions. Secret comparison now uses `secrets.compare_digest` (constant-time). **Action required:** if you use the Plex webhook, set a secret in Settings and append `?secret=<value>` to the webhook URL in Plex.
- **Refresh token moved to an httpOnly cookie** (`routers/auth.py`, frontend) — The 30-day refresh token no longer touches `localStorage` where any XSS could read it. It is delivered as an `httpOnly` `SameSite=Strict` cookie scoped to `/api/auth` (`Secure` on HTTPS), **rotated on every refresh** with the previous token retired after a 60-second grace window for concurrent tabs. Existing sessions are migrated transparently; the JSON body field is kept one release for backward compatibility.
- **LIKE wildcard injection in search inputs** (`media.py`, `ignored.py`, `logs.py`) — User search strings containing `%` or `_` are now escaped (`ESCAPE '!'`, portable across SQLite and MariaDB).
- **CDN asset integrity at build time** (`Dockerfile`) — Font Awesome CSS and fonts are pinned by sha256; dashboard icons are pinned to an immutable upstream commit; any failed or tampered download now fails the build instead of being silently ignored.

### Fixed

- **Dry-run no longer marks items as deleted** (`deletion.py`, `media.py`) — Both the scheduled deletion job and the delete-now endpoint previously set `status='deleted'` in dry-run mode without deleting any file, permanently removing the item from the pipeline. Dry-run now simulates only: items stay `pending`, and delete-now returns `{"status": "dry_run"}`.
- **Double-deletion race between the deletion job and delete-now** (`deletion.py`) — The scheduled job now claims each item atomically (`pending → deleting`) before deleting, like the endpoint already did. Items left stuck in `deleting` by a crash mid-deletion are recovered to `pending` at startup.
- **Sidebar scan/deletion countdowns missing after login** (`App.vue`) — `status.start()` only ran on mount, which never re-executes on SPA navigation; after a fresh login the scheduler polling never started until a full page reload. A watcher on the login state now starts/stops polling correctly.
- **`fetch_one` corrupted non-SELECT statements** (`db/engine.py`) — `LIMIT 1` was appended to any statement lacking the word LIMIT, breaking `PRAGMA` queries and misfiring on literals containing "limit". It now applies only to SELECT/CTE statements, checked outside string literals.
- **`database is locked` under parallel library scans** (`db/engine.py`) — SQLite connections now set `PRAGMA busy_timeout=5000`.
- **Event-loop stalls during authentication** (`routers/auth.py`, `auth.py`) — Argon2 verification (~170 ms CPU) and the synchronous SQLite rate limiter now run in worker threads via `asyncio.to_thread`; the in-memory rate-limit fallback is protected by a lock for thread safety.

### Changed

- **Single rule evaluation engine** (`rules/`) — Per-library legacy conditions are now converted on the fly into expert rules and evaluated by `rules/engine.py`, the same engine used by expert rules on Emby/Jellyfin and Plex. Legacy edge-case semantics are preserved and pinned by tests (never-watched items always satisfy `days_not_watched`; unknown fields evaluate to false). The duplicated comparison logic in `legacy_conditions.py` is gone.
- **Circuit breakers fully wired** (`arr_clients/`, `db/utils.py`) — Radarr, Sonarr and Seerr calls now route through their circuit breakers via `with_retry(service=...)` / the `seerr` breaker (Emby and Plex were already wired). When a service is down, scans fast-fail instead of hammering it; breaker states are visible in `/health` under `circuit_breakers`.
- **Reproducible frontend builds** (`Dockerfile`) — `npm install` replaced by `npm ci`.

### Added

- **`never_watched` as a first-class expert rule field** — Usable in the expert rule builder (all 8 languages), populated by both the Emby/Jellyfin and Plex scanners (`1`/`0`, operator `=`).

---

## [3.4.3] — 2026-06-09

### Security

- **API keys in query parameters** (`unmonitored.py`, `storage.py`) — Radarr and Sonarr API keys were appended to URLs as `?apikey=…`, making them visible in proxy and server access logs. Replaced with `X-Api-Key` header via the existing `_arr_auth()` helper.
- **MySQL password exposed in process list** (`backup.py`) — `mysqldump` was called with `--password=<value>`, making the password visible in `ps aux` and `/proc`. Now writes credentials to a `0600` temp file passed via `--defaults-extra-file`, deleted in a `finally` block.
- **Unauthenticated Prometheus `/metrics` endpoint** (`metrics.py`) — Protected by an optional Bearer token. If `prometheus_bearer_token` is configured in settings the header is required; otherwise the endpoint stays open (backward-compatible).
- **Dashboard password in query parameter** (`public.py`) — The public dashboard password can now also be supplied via the `X-Dashboard-Password` HTTP header as an alternative to the query param.
- **Missing `public_dashboard_enabled` default** (`settings_store.py`) — The key was absent from `DEFAULT_SETTINGS`, causing a `KeyError` on fresh installs before the setting was explicitly saved.

### Fixed

- **Emby collection image not refreshing after overlay sync** (`collection.py`) — The collection mosaic was being overwritten by an internet-fetched poster because `ReplaceAllImages=true` was passed to the Refresh endpoint. Fixed by setting `ReplaceAllImages=false` so Emby regenerates the mosaic from the freshly-uploaded overlaid item posters. Added a 1-second pause before the refresh to let Emby commit uploaded images, changed `MetadataRefreshMode` from `None` to `Default`, and added warning-level logging on unexpected HTTP status codes.
- **Emby item poster upload sending base64 string instead of bytes** (`_emby_scanner.py`) — Poster content was encoded to a base64 ASCII string before uploading. The Emby Images API expects raw binary; fixed by passing `pr.content` (bytes) directly.
- **qBittorrent `delete_files` action not recognized** (`deletion.py`) — The value `delete_files` was not handled alongside `delete_torrent`, causing the deletion logic to silently do nothing. Both values now trigger the delete path.
- **Double-delete race condition in `DELETE /media/{id}/delete-now`** (`media.py`) — Two concurrent requests could both pass the `SELECT … WHERE status=pending` check and trigger deletion twice. Fixed with an atomic `UPDATE … SET status='deleting' WHERE status='pending'` using `execute_write()` rowcount check.

### Performance

- **Sequential per-user notification fetches in `seerr_get_users`** — Replaced with `asyncio.gather` + `Semaphore(10)`.
- **Sequential episode-file fetches in `build_sonarr_path_cache`** — Replaced with `asyncio.gather` + `Semaphore(8)`.
- **N+1 DB writes in `enrich_seerr` and `regenerate_posters`** — All updates batched into a single `get_db()` context after the loop.

---

## [3.4.2] — 2026-06-06

### Fixed

- **qBittorrent v5+ authentication** (`qbit_client.py`) — qBit v5 with bypass-auth returns HTTP 204 (empty body) instead of `200 "Ok."`. Auth now accepts both; cookie detection extended to `QBT_SID_<PORT>` naming used by v5+.
- **Double "v" prefix in qBit version string** — Version was displayed as `vv5.2.1`; fixed to `v5.2.1`.
- **Missing version label on proxy UI test result** — qBit version is now shown in the proxy test feedback.
- **`_sid_cookie` could be `None` when bypass-auth returns no cookie** — Request was built with `{"SID": None}`; fixed to send an empty cookie dict when no SID is present.

### Added

- **Credential reveal endpoint** (`GET /api/settings/reveal/{key}`) — Returns the decrypted plaintext value of a stored credential for display in the UI.
- **Eye button in settings tabs** — Radarr, Sonarr, Seerr, and qBittorrent tabs now have a reveal button to display stored credentials (uses `useRevealSetting` composable).

### Refactored

- Extracted `_extract_sid()` helper in `qbit_client.py` for SID / `QBT_SID_*` cookie detection.

---

## [3.4.1] — 2026-06-03

Fixes for issues identified during a full code audit.

### Fixed

- **Init order for DB pool (MariaDB)** — `init_db_pool()` would crash with a raw traceback if `DATABASE_URL` was malformed or the server unreachable, *before* the `StartupValidator` could produce a structured CRITICAL message. Errors are now caught and properly injected into the validator.
- **Fragile MariaDB URL parsing** — Naive `split("@")` parsing broke on IPv6 addresses, percent-encoded special characters in passwords (e.g. `p%40ss`), and non-standard ports. Replaced with `urllib.parse.urlparse` + `unquote`.
- **Circuit breakers not wired for Emby + Plex** — The circuit breaker existed in `arr_clients/circuit_breaker.py` and was used for Radarr/Sonarr, but `emby_client.py` and `plex_client.py` did not use it. If Emby/Plex was down, every item would attempt a connection up to the 2h job timeout.
  - `get_users()` and `get_items_in_library()`: breaker per `server_id` (threshold 5 failures, recovery 120s)
  - `PlexClient._get()`: all Plex requests now go through the breaker
- **Pipeline step failure visibility** — `SizeLookupStep` and `TorrentHashStep` logged their failures at `DEBUG` level (invisible in production). Promoted to `INFO` + recorded in `ctx.step_warnings`. The pipeline now logs a consolidated `WARNING` at the end of a deletion run if any soft-failed steps occurred.

### Changed

- `StartupValidator` now accepts a `db_pool_init_error` parameter to cleanly relay MariaDB pool initialization errors.

### Tests

- +4 tests for `_parse_mariadb_url` (special characters, multiple schemes, default port handling)
- +2 tests for `StartupValidator` (pool error injection, normal connectivity check)
- Total: **352 passed** (was 346 in v3.4.0)

---

## [3.4.0] — 2026-06-03

Release focused on security and performance audit fixes.

### Security (CRITICAL)

- **SSRF** — `POST /api/settings/sync-arr-from-seerr` was missing URL scheme validation (the `test-arr` SSRF fix from v3.3.0 was not applied to this endpoint).
- **Timing attack on login** — Non-existent usernames responded ~170ms faster (no dummy hash was being computed/verified). A dummy hash is now always verified.
- **Rate limit bypass** — `rate_limit` was called *after* password verification, allowing an attacker to alternate success/failure to bypass the block. It is now called *before*.
- **Missing rate limit on refresh** — The `/api/auth/refresh` endpoint had no rate limiting.
- **Non timing-safe comparison** — Public dashboard password check used `!=` instead of `hmac.compare_digest`.

### Security (P0)

- **WORKERS > 1** — Startup with multiple workers was only logging a warning but still started the app. Now calls `sys.exit(1)` if `WORKERS > 1` (asyncio locks do not cross OS process boundaries).
- **Default MariaDB passwords** — `hygie_secret` / `root_secret` removed from docker-compose fallbacks. `DB_MARIADB_PASSWORD` is now strictly required with a clear error message.

### Fixed

- **CORS wildcard** — Fallback `["*"]` changed to explicit `["http://localhost:8000", "http://localhost:5173"]`.
- **Double-scheduled cleanup** — `_internal_cleanup` was scheduled twice (12h interval + 3am cron). Now only the 3am cron remains.
- **Fire-and-forget storage task** — `asyncio.create_task()` without error callback; exceptions are now logged via `add_done_callback`.
- **`library_id` sort** — `library_id` was missing from `_SORT_MAP`, causing silent fallback to `delete_at`. Fixed.

### Performance

- **N×M → N+M HTTP calls in `reevaluate_library_queue`** — Per-item `get_user_data(uid, emby_id)` × per-user replaced by a single batch `get_library_user_data` before the loop.
- **N+1 DB queries for expert rules** — `get_expert_rules()` was called per evaluated item. Now loaded once per scan and passed via cache.
- **Discord rate limiting** — `send_alert` now has a minimum 220ms spacing between calls to avoid webhook blacklisting during batch deletions.

### CI / Quality

- **Coverage measurement** — `pytest --cov=backend --cov-fail-under=50` added to CI (current: ~50%).
- **Strict frontend lint** — Removed `continue-on-error: true` from the ESLint step.
- **pytest-cov** added to `requirements-dev.txt`.

---

## [3.3.0] — 2026-06-03

### Security

- **SSRF fix** — `POST /api/settings/test-arr` now validates the URL scheme (http/https only) using the same guard as all other server URL endpoints. `file://`, `ftp://`, and similar schemes are rejected with HTTP 422.

### Fixed

- **Race condition in manual delete** — In `POST /media/{id}/delete-now`, the row is now re-verified within the same DB context before the final `UPDATE status='deleted'`, preventing double-deletes on overlapping requests.
- **Status enum validation** — `GET /api/media` now rejects unknown `status` query values with 422 instead of running an unconstrained SQL query.
- **`nonlocal` antipattern** in `deletion.py` — Replaced `nonlocal _error_count` with an accumulator dict. Semantics unchanged; cleaner closure behavior.

### Changed

- `POST /api/settings/media-servers` now returns HTTP 201 Created.
- `stores/status.js start()` is now idempotent (calling it twice no longer stacks duplicate polling intervals).
- `ServersTab.vue` clears the `_detectTimers` map on `onUnmounted` (fixes memory leak on component remount).
- `verify_password()` in `auth.py` now logs unexpected errors at DEBUG instead of silently swallowing them.
- `db/engine.py _q()` now documents the known limitation with `?` inside string literals.
- New `backend/constants.py` module centralizing server types (`SERVER_EMBY`, `SERVER_JELLYFIN`, `SERVER_PLEX`) and media types.

### Refactored

- `_evaluate_item` in `legacy_conditions.py`: extracted `_aggregate_user_data()` and `_resolve_arr_ids()` helpers. The function is now ~80 lines shorter and individually testable.
- `_run_scan_body` in `_orchestrator.py`: extracted `_scan_single_server()` helper, reducing nesting depth.

### Tests

- +7 tests for the new `_aggregate_user_data` and `_resolve_arr_ids` helpers.
- +3 SSRF tests for the `test-arr` endpoint.
- Total: **344 passed** (was 334 in v3.2.0).

---

## [3.2.0] — 2026-06-02

This is the final v3.0.0-series stabilization release. It supersedes all prior v3 alphas and includes the complete frontend rewrite (Vue 3), MariaDB support, expert rules engine, full Plex integration, public calendar, 8-language i18n, and numerous architectural improvements.

(See the detailed "Added / Changed / Fixed" sections in the v3.0.0 entry below for the full scope. v3.2.0 focused on bug fixes, test repair, and polish after the major v3 refactor.)

---

## [3.1.x series] (summarized)

Multiple patch releases (3.1.1 through 3.1.10) addressed:

- last_played / view_count accuracy (Emby activity log retrieval and refresh on scan)
- UI improvements (sidebar collapse persistence, server status, queue indicators, scan animations, logo color reflecting connected servers)
- Icon and redirect fixes (Font Awesome 6 renames, public calendar loops)
- Rule regressions, CI lint, and release process fixes
- Public calendar admin password bypass and redirect issues
- Docker compose tag handling for auto-update scenarios
- Numerous i18n, Discord notification deduplication, and frontend refactors (removal of defineComponent/h() patterns in favor of standard templates)

Full per-version details were previously listed in release bodies and consolidated here.

---

## [3.0.0] — 2026-06-02

Major release: complete Vue 3 frontend rewrite, MariaDB support, expert rules, Plex integration, public calendar, and 8-language internationalization.

### Added (highlights)

- **Frontend**: Vue 3 + Vite + Pinia + vue-i18n (replacing vanilla JS/Jinja2). 8 languages supported.
- **Expert Rules**: Full visual builder with AND/OR condition groups, multi-library targeting, per-rule "Run" button.
- **Database**: Full MariaDB support via `DATABASE_URL`, bidirectional migration tools + UI, `DbConn` abstraction.
- **Plex**: Complete client, webhook support, expert rules integration, poster overlays.
- **Public Calendar**: Shareable upcoming deletions view (`/<slug>`), optional password, multi-language, deep links back to the correct media server.
- **i18n**: Backend log messages via `lm()` + JSON locale files (8 languages); guard scripts for completeness.
- **Architecture**: Extracted routers for scheduler, public endpoints, database; APScheduler singleton; constants module.
- Many new tests, CI improvements, and operational features (embedded MariaDB profile, healthcheck parity, etc.).

### Changed / Fixed

(See the raw upstream CHANGELOG for the exhaustive list of refactors, bug fixes for scans, notifications, i18n escaping, double-scheduling, SSRF hardening, etc.)

---

## [2.8.0] — 2026-05-29

### Added
- Pydantic models for expert rules (`ConditionField`, `ConditionOp`, etc.).
- Rule evaluation engine (`backend/rules/engine.py`).
- `expert_rules` table + CRUD.
- Integration of expert rules into the scanner.
- Notifications deduplication table.
- Per-library stats.

---

## [2.7.0] — 2026-05-28

### Added
- Repository pattern.
- Async generators for paginated Seerr data.
- Custom exception hierarchy.

---

## [2.6.0] — 2026-05-28

### Added
- Rate limiting (SQLite-backed).
- Warnings when encryption key is missing.
- API key masking in responses.
- Global stats router.
- Migration of interval settings from hours to minutes.

---

## Older Releases (v2.4.0 and prior)

### v2.4.0 — Stability, Security & Performance

**Stability**
- Parallel deletions using `Semaphore(3)` — faster without overloading external services.
- HTTP retry with exponential backoff (×3: 1s/2s/4s) on `TimeoutException` and `ConnectError`.
- 5s timeout on every WebSocket send — a slow client no longer blocks others.
- Robust `init_db()` supporting in-memory databases (`:memory:`).

**Performance**
- Three new DB indexes: `media_queue(emby_id)`, `media_queue(library_id)`, `ignored_media(emby_id)`.
- `notified_detected` and `notified_thresholds` columns promoted into the main schema (no more lazy migrations).

**Security**
- Rate limiter: dead code removed, periodic cleanup every 500 calls (bounded memory).
- `sanitize_url()`: `api_key`, `token`, `password` parameters are now masked in logs.
- Scheduler intervals clamped to `[1, 10080]` — zero or negative values no longer crash APScheduler.
- Unified password validation (frontend + backend): minimum **8 characters**.

**Code Quality**
- Shared `_path_matches()` utility for Radarr/Sonarr path matching (removes duplication).
- Enriched Discord logs: media titles are logged on webhook failure.
- Health check `/health` now detects scheduler jobs without `next_run_time` (zombie jobs).
- `http_retry()` exported from the database module for reuse by all clients.

**Discord Notifications (v2.3.3, integrated here)**
- Immediate notification on media detection (with scheduled deletion date shown).
- Configurable thresholds in the Discord settings tab (e.g. `7,1` for 7 days and 1 day before).
- Dynamic titles for any threshold (e.g. `📅 Deletion in 14 days`).
- Color-coded queue: Yellow `< 30d`, Orange `< 14d`, Red `< 7d`, animated glowing red `< 3d`.

**Tests**
- 15 new tests (`test_v240_fixes.py`): URL sanitization, HTTP retry, rate limiter, DB indexes.
- Total: 169 tests.

---

## [2.3.2]

- fix: Use calendar-date diff in UI countdown to match overlay logic (prevents 1-day overshoot).

---

## [2.3.x and earlier]

See git tags and historical release bodies for incremental fixes (Jellyfin support in v2.1, encryption hardening in v2.0, various proxy/QUI/qBittorrent integration fixes in the v1.2 series, etc.).

For the complete historical list of small patches, refer to the git tag messages or the GitHub Releases page.

---

**Note**: This CHANGELOG has been normalized to English. Original French notes from recent releases (particularly the audit series in v3.4.x) have been translated for consistency while preserving technical accuracy. For the absolute latest or raw upstream notes, see https://github.com/carryozor/hygie/releases and the raw CHANGELOG.md.