# CreatorOS 4 — Milestone 0 Technical Assessment

**Status:** Assessment only. No implementation code has been written.
**Date:** 2026-11-30
**Governing spec:** "CreatorOS 4 — Final Master Execution Instruction" (YouTube-First Free Mode, 4 platforms, X excluded)

Legend for capability status (from spec §4):
`OK` fully supported at zero cost · `BLOCKED_PLATFORM_APPROVAL_REQUIRED` · `BLOCKED_PAID_SERVICE_REQUIRED` · `UNSUPPORTED_OFFICIAL_API` · `MANUAL_ACTION_REQUIRED` · `VERIFY_LIVE` (documented, but must be confirmed with a real authorized account before it is called working)

---

## A. Project Inventory

| Item | Finding |
|---|---|
| Repository | `fadelmalaak-glitch/SafeGuard-Blocker`, branch `ccr-db993f8e-28b6wc` |
| Contents | An unrelated **Android (Kotlin) app**, "SafeGuard Blocker": `SafeGuardBlocker/app/.../SafeGuardBlocker.kt` (415 lines), Gradle files, `AndroidManifest.xml`, accessibility/device-admin XML, `README_AR.md`, plus a GitHub Actions APK build (`.github/workflows/build-apk.yml`). Top-level Gradle files duplicate those in `SafeGuardBlocker/`. |
| Existing CreatorOS work | **None.** No Python code, specs, manifests, schemas or factory folders exist in this repository. |
| Specs available | Only the Master Execution Instruction in chat. Master Engineering Specification v1.0 and Amendment v1.1 are **not in the repo**; this assessment relies on the consolidated instruction, which says it takes precedence. |
| Factory folders / `metadata.json` samples | **Not available.** Real paths and current factory output formats are unknown. |
| Dev environment | The build session runs on a Linux cloud container (Python 3.13, FFmpeg available). The target is Windows. Windows-only parts (DPAPI, Task Scheduler) cannot be run here and need Windows CI or your own PC for verification. |

**Implication:** CreatorOS 4 is a greenfield build. It should live in its own repository (recommended) or in an isolated `creatoros4/` folder. Mixing it into the Android project's root is not recommended (see Conflict C1).

---

## B. Requirements Traceability Matrix

M# = milestone (see section F). "Test" names the automated or live check that proves the requirement.

| # | Requirement (spec §) | Module(s) | M# | Verification |
|---|---|---|---|---|
| R1 | Four independent channels, each with its own folder/schedule/history (§2) | channels | 1–2 | Unit: channel isolation; data from channel A never visible in a channel-B query |
| R2 | 16 platform accounts (4×4), X excluded (§2) | accounts | 2 | Unit: platform enum has exactly 4 values; schema test rejects "x" |
| R3 | OAuth per account, DPAPI-encrypted tokens (§5) | authentication | 2 | Unit (Windows): encrypt/decrypt round trip; token never stored in plaintext (DB grep test). **Live:** connect one account per platform |
| R4 | Token refresh and revocation handling (§15) | authentication | 2 | Unit with mocked 401 / invalid_grant leads to `REAUTH_REQUIRED` state plus an alert |
| R5 | Monitor 4 factory folders (§7) | folder_scanner | 3 | Unit: new file detected; partially written file ignored until stable; restart re-scan |
| R6 | Parse `metadata.json` manifest (§7) | metadata | 3 | Unit: schema validation with good and bad fixtures; versioned schema |
| R7 | Media validation: integrity, codec, resolution, duration, streams, size, thumbnail (§7) | media_validation | 3 | Unit with sample media fixtures plus FFprobe; corrupt file rejected |
| R8 | Duplicate detection / no double publishing (§7, §15) | media_validation, publishing | 3–4 | Unit: SHA-256 plus perceptual hash; idempotency key test; publish twice gives one remote post |
| R9 | Platform-specific metadata, no LLM (§1, §4) | metadata | 3 | Unit: per-platform length and hashtag limits enforced via templates |
| R10 | Scheduling (§17 M4) | scheduling | 4 | Unit: slot allocation per channel and platform; DST and timezone tests |
| R11 | Durable job queue, retries, backoff, rate limits (§5, §15) | job_queue | 4 | Unit: job survives process kill; backoff schedule; 429/403 quota leads to pause, not a retry storm |
| R12 | Publishing state machine and reconciliation (§5, §15) | publishing | 4 | Unit: illegal transitions rejected; "published" only after a validated API response; reconciliation after a crash mid-upload |
| R13 | YouTube upload, metadata, thumbnail, scheduling (§3) | platform_adapters.youtube | 4 | Mock tests plus **Live:** unlisted test upload with `publishAt` |
| R14 | Facebook video / Reels publish (§3) | platform_adapters.facebook | 4 | Mock plus **Live** on one Page |
| R15 | Instagram Reels publish (§3) | platform_adapters.instagram | 4 | Mock plus **Live** on one professional account |
| R16 | TikTok publish where approved (§3) | platform_adapters.tiktok | 4 | Mock plus **Live** (expected: SELF_ONLY until audit) |
| R17 | YouTube Analytics daily collection (§8) | youtube_analytics | 5 | Parser tests against recorded real API responses; **Live** pull for one channel |
| R18 | Revenue metrics only when eligible, never fabricated (§8) | youtube_analytics | 5 | Unit: 403 for a non-YPP channel is stored as `UNAVAILABLE`, not zero |
| R19 | Delayed / revised data handling, provenance (§8) | statistics | 5 | Unit: re-pull overwrites with a version; `collected_at`, `period`, `source` kept |
| R20 | Deterministic decision engine with baselines and confidence (§9) | decision_engine | 6 | Golden-data tests: known inputs give known flags; insufficient data gives `INSUFFICIENT_DATA` |
| R21 | YouTube-only decision source (§3, §9) | decision_engine | 6 | Unit: engine input interface accepts only YouTube metric tables |
| R22 | Traceable factory feedback JSON plus weekly/monthly reports (§10) | factory_bridge, reporting | 6 | Unit: every recommendation links to metric row IDs and a baseline |
| R23 | Comment retrieval and classification (§11) | comments, moderation | 7 | Labeled fixture set in Arabic and English; precision/recall report |
| R24 | Suggested replies with human approval, auto-reply off by default (§11) | replies | 7 | Unit: no publish without an approval record; default config test |
| R25 | Safety circuit breaker, no auto-resume (§11) | moderation, health_monitor | 7 | Unit: each trigger leads to suspension; resume requires a manual action record |
| R26 | Social post drafts; unsupported posts become `MANUAL_ACTION_REQUIRED` (§12) | social_posts | 7 | Unit: YouTube community post is always draft only |
| R27 | Monetization risk screening (§13) | monetization_compliance | 6–7 | Unit: near-duplicate videos and titles flagged; report never says "guaranteed" |
| R28 | Dashboard, 22 sections (§14) | dashboard | 1–8 (incremental) | HTTP tests per route; HTMX partials; screenshot smoke test |
| R29 | Notifications / alerts (§14) | notifications | 4–8 | Unit: failed job leads to an alert; Windows toast is optional |
| R30 | API health monitoring (§14) | health_monitor | 4–8 | Unit: quota usage, token expiry and error-rate gauges |
| R31 | Backup, restore, integrity check (§15) | backup_recovery | 1, 9 | Unit: SQLite online backup; `PRAGMA integrity_check`; restore round trip |
| R32 | Survive Windows restart (§5) | health_monitor, installer | 1, 9 | **Manual on Windows:** reboot, then the app runs and pending jobs resume |
| R33 | Zero additional cost (§4) | all | all | Dependency audit: only OSS licenses, no paid endpoints in config |
| R34 | Runs without any AI runtime (§1) | all | all | Static check: no LLM SDKs in the dependency lock file |

---

## C. Official API Capability Matrix

Sources: official developer documentation from Google, Meta and TikTok, checked on 2026-11-30. Recent policy changes are flagged.

### C1. YouTube (Data API v3, Analytics API, Reporting API)

| Operation | Status | Notes |
|---|---|---|
| OAuth (Desktop client, loopback redirect) | OK | Scopes: `youtube.upload`, `youtube.force-ssl` (comments), `youtube.readonly`, `yt-analytics.readonly`, `yt-analytics-monetary.readonly` |
| Upload (`videos.insert`, resumable) | OK | **Changed in 2025–26:** 1 call from a separate "Video Uploads" bucket, default **100 uploads/day per project** (previously ~1,600 units, about 6/day). Max 256 GB. |
| Public uploads from an unverified (non-audited) project | OK, VERIFY_LIVE | Current official `videos.insert` page says uploads from unverified projects **are not** restricted to private. This reverses the July 2020 rule that many guides still quote. Confirm with a real upload. |
| Scheduling (`status.publishAt` with private status) | OK | Big reliability win: YouTube publishes on its own servers, **even if the PC is off**. |
| Update metadata (`videos.update`) | OK | 50 units |
| Custom thumbnail (`thumbnails.set`) | OK, with conditions | Channel must be verified (phone) to use custom thumbnails |
| Shorts | OK (implicit) | No API flag. YouTube classifies vertical/square videos ≤ 3 min as Shorts. |
| Upload status / processing (`videos.list` with `status`, `processingDetails`) | OK | 1 unit, used for reconciliation |
| Comments read (`commentThreads.list`) | OK | 1 unit/page |
| Comment reply (`comments.insert`) | OK | 50 units; human-approved only |
| Comment moderation (`comments.setModerationStatus`) | OK | |
| Community posts / polls / quizzes | **UNSUPPORTED_OFFICIAL_API** | Kept as `MANUAL_ACTION_REQUIRED` drafts |
| Analytics: views, watch time, AVD, avg % viewed, likes, comments, shares, subs gained/lost | OK | Analytics API `reports.query` |
| Audience retention (`audienceWatchRatio`, `relativeRetentionPerformance`, by `elapsedVideoTimeRatio`) | OK | Per-video queries |
| Traffic sources, geography | OK | `insightTrafficSourceType`, `country` dimensions |
| Thumbnail impressions and CTR | **VERIFY_LIVE** | Not confirmed in the Analytics API `reports.query` docs. Expected through the **Reporting API** bulk "reach" reports. If unavailable for a channel, store `UNAVAILABLE`. |
| Revenue (estimatedRevenue, adRevenue, grossRevenue, monetizedPlaybacks, adImpressions, playbackBasedCpm, Premium) | OK, **YPP only** | Requires the monetary scope **and** YouTube Partner Program membership. A non-YPP channel gets **403** and is stored as `UNAVAILABLE`. The 3 new channels will not have these at first. |
| Finalized payments | **UNSUPPORTED_OFFICIAL_API** | API data is estimated only. Payments live in AdSense. |
| Quota pricing | OK, free | 10,000 units/day for other calls is ample for 4 channels |
| OAuth token lifetime | Risk, mitigated | An app in "Testing" status gets refresh tokens that **expire in 7 days**. Use the Google Cloud **"Personal" audience mode** (no 7-day expiry, no verification) or publish the app to Production. |

### C2. Facebook (Graph API: Pages, Video, Reels)

| Operation | Status | Notes |
|---|---|---|
| OAuth (Facebook Login), Page tokens | OK | Permissions: `pages_show_list`, `pages_read_engagement`, `pages_manage_posts`, `pages_read_user_engagement`, `pages_manage_engagement`. **Standard Access** works for users who have a role on the app. You own the app and the Pages, so **no App Review is needed** for personal use. |
| Page video upload (`/{page-id}/videos`, resumable) | OK | `scheduled_publish_time` supported (10 min to 6 months) |
| Reels (`/{page-id}/video_reels`, 3-phase upload) | OK | Native Reels scheduling is inconsistent in the docs, so CreatorOS publishes at slot time locally (the PC must be on) |
| Publish status | OK | Video status fields |
| Comments read / reply | OK | Reply only with human approval |
| Live mode / public app | Not needed | Development mode is enough when only app-role users use it. A privacy policy URL is only required for Live mode. |
| Page insights | Out of scope for decisions | Spec: YouTube is the only decision source |

### C3. Instagram (Graph API: Content Publishing)

| Operation | Status | Notes |
|---|---|---|
| Account type | Requirement | Must be a **professional (Business/Creator)** account, linked to a Facebook Page when using Facebook Login |
| Publish Reels (container, then `media_publish`) | OK | **Limit: 100 API-published posts per account per rolling 24 h** |
| Upload from a local PC | OK, VERIFY_LIVE | `upload_type=resumable` to `rupload.facebook.com` sends the file **directly from disk**. Docs say this is available with **Facebook Login for Business**. The alternative `video_url` flow needs a public URL, which would mean paid hosting. **Decision: use the Facebook Login path.** |
| Native scheduling | **UNSUPPORTED_OFFICIAL_API** | CreatorOS publishes at slot time locally (the PC must be on) |
| Stories polls, quizzes, music, collab tags | **UNSUPPORTED_OFFICIAL_API** / limited | Drafts become `MANUAL_ACTION_REQUIRED` |
| Comments read / reply | OK | `instagram_manage_comments`; human-approved |

### C4. TikTok (Content Posting API)

| Operation | Status | Notes |
|---|---|---|
| OAuth (Login Kit) | OK, VERIFY_LIVE | Scopes `user.info.basic`, `video.upload`, `video.publish`. Whether a localhost redirect is allowed for a desktop flow must be checked when registering the app. |
| Direct Post, unaudited | Partial | Posts limited to **SELF_ONLY (private)**, max **5 users per 24 h**, and posting accounts must be **private**. With 4 accounts this works technically, but **nothing is public**. |
| Direct Post, public | **BLOCKED_PLATFORM_APPROVAL_REQUIRED** | Needs TikTok's audit, which is free. **Risk:** TikTok may reject apps meant only for personal or internal use, so public auto-posting may never be approved. |
| Upload to inbox / draft (`video.upload`) | OK, VERIFY_LIVE | You finish the post in the TikTok app, so it becomes `MANUAL_ACTION_REQUIRED` for the final tap. Most robust fallback. |
| File upload from disk (`FILE_UPLOAD`) | OK | `PULL_FROM_URL` needs a verified domain, so it is not used |
| Required UX (creator info query, privacy level picker, no default privacy, consent text) | Requirement | Must be built into the Publishing UI for audit compliance |
| Scheduling | **UNSUPPORTED_OFFICIAL_API** | Local scheduling only |
| Comments read / reply | **UNSUPPORTED_OFFICIAL_API** | Not offered to creator apps |
| Analytics | Out of scope | YouTube-only decisions |

---

## D. Zero-Cost Feasibility Report

**Fully achievable at zero additional cost**
- Folder monitoring, manifest parsing, FFprobe validation, duplicate detection, content library
- Local scheduling, durable queue, retries, state machine, backups, dashboard
- YouTube: upload, `publishAt` scheduling, metadata, thumbnails (verified channel), comments read, reply, moderation
- YouTube analytics: views, watch time, retention, traffic, geography, subscribers
- Deterministic decision engine and factory feedback files (Pandas/SciPy)
- Facebook Page video and Reels publishing, comments (Standard Access, own Pages)
- Instagram Reels publishing from disk (resumable), comments
- Rule- and statistics-based comment classification and template-based reply suggestions
- Monetization risk screening (perceptual hashing and text similarity, all local and OSS)

**Achievable subject to free platform approval or conditions**
- Public YouTube uploads without an audit (`VERIFY_LIVE`, currently documented as allowed)
- Custom thumbnails (channel phone verification)
- TikTok **public** Direct Post (`BLOCKED_PLATFORM_APPROVAL_REQUIRED`, audit may be refused)
- YouTube revenue metrics (each channel must be in YPP)
- Thumbnail impressions/CTR (`VERIFY_LIVE` through the Reporting API)

**Partially achievable**
- TikTok: private-only posting or inbox drafts until audited
- Instagram/Facebook/TikTok scheduling: local only, so **the PC must be on and awake** at publish time. Only YouTube schedules server-side.
- Reply suggestions without an LLM: template-quality, not free-form
- Copyright risk: local reuse detection only. Content ID results are not exposed for non-partner channels.

**Not achievable without paid services or unsupported**
- Finalized payment data (AdSense, not the API)
- YouTube Community posts, polls, quizzes via API, and Instagram Story interactive stickers
- TikTok comments
- Automatic delivery of feedback to **Instinct on WhatsApp**: the WhatsApp Business Platform charges for business-initiated messages, so it is `BLOCKED_PAID_SERVICE_REQUIRED`. Free alternative: feedback files plus a "copy to WhatsApp" text export (`MANUAL_ACTION_REQUIRED`).
- Instagram `video_url` publishing (needs a public host), so it is avoided

---

## E. Security and Reliability Assessment

| Area | Assessment / design decision |
|---|---|
| Credentials | OAuth refresh tokens encrypted with **Windows DPAPI** (`CryptProtectData`, user scope via `pywin32`). App secrets (Google client secret, Meta app secret, TikTok client secret) are also DPAPI-encrypted. Nothing secret goes in `.env`, the repo, or logs (log redaction filter plus test). |
| DPAPI caveat | DPAPI blobs are tied to the Windows user and machine. **A backup restored on another PC or user cannot decrypt tokens**, which means re-auth is needed. The restore flow detects this and marks accounts `REAUTH_REQUIRED`. Documented, not a defect. |
| Local web dashboard | Bind to **127.0.0.1 only**. CSRF tokens on all POSTs (HTMX). Random per-install session secret. Optional local PIN. No remote exposure. |
| OAuth redirects | Loopback `http://127.0.0.1:<port>/callback` with PKCE and `state` validation. Meta and TikTok localhost acceptance is `VERIFY_LIVE`. |
| Database | SQLite in WAL mode, `synchronous=NORMAL`, foreign keys on, one writer thread or process for the queue. Alembic migrations with an automatic pre-migration backup. Nightly online backup plus `PRAGMA integrity_check`. |
| Idempotency | Each publish job has a key of `sha256(file) + channel + platform + content_version`. Before re-upload after a crash, reconcile: query the platform for an existing video with a matching tag or description marker to avoid duplicates. |
| Publishing truth | A job reaches `PUBLISHED` only after a validated API response (remote ID present, status checked). Unknown outcomes (timeout mid-upload) go to `NEEDS_RECONCILIATION`, never to "success". |
| Quota / rate limits | Per-platform token buckets. 403 `quotaExceeded` or 429 is treated as a **stop until reset**, not a retry, because every call costs quota. |
| Circuit breaker | Error rate, auth changes, abnormal volume and duplicate patterns suspend that account and platform. Resume needs an explicit user action (audit-logged). |
| Restart resilience | Task Scheduler "At log on" task starts the service. Startup runs recovery: requeue `RUNNING` jobs older than a heartbeat to `NEEDS_RECONCILIATION`, then catch up missed local slots with a configurable policy (publish late vs skip vs ask). |
| Sleep / power | Windows sleep pauses everything. Mitigation: YouTube via `publishAt`; secondary platforms show "will publish when PC is awake". Optional `SetThreadExecutionState` to keep awake while jobs are pending. |
| Supply chain | Pinned dependencies (lock file with hashes), OSS licenses only. FFmpeg shipped as a separate download step (GPL/LGPL compliance, fine for personal use). |
| Privacy | All data local. Only official API endpoints contacted (allowlist in the HTTP client). |

---

## F. Milestone Implementation Plan

The spec's sequence is kept, with **three recommended adjustments** (with reasons):

1. **Start platform registrations in parallel with M1 (no code).** Google Cloud project, Meta app, TikTok app. TikTok's audit and account preparation (professional IG accounts, Page links, YouTube phone verification) have **lead times outside our control**. Starting them early prevents M4 from stalling.
2. **Add an "M2.5 Live API spike".** One real OAuth connect plus one test publish per platform (unlisted or private), before building the full queue and state machine. The biggest project risk is API behavior differing from docs (several items are `VERIFY_LIVE`), so learn this early and cheaply.
3. **Build the dashboard incrementally (shell in M1, a section per milestone)** instead of all at once in M8. M8 then becomes polish, charts, and executive views. This lets you see and test each milestone through the UI.

| M | Scope | Key acceptance criteria | Est. effort |
|---|---|---|---|
| **M0** | This assessment | Approved by you | done |
| **M1** | Foundation: repo layout, config, SQLite/WAL, SQLAlchemy models (channels, accounts, content, jobs, metrics, audit log), Alembic, structured logging, backup and integrity check, dashboard shell, Windows startup script, CI (Linux plus Windows runner) | see section H | 1 session |
| **M2** | Channels and Accounts: 4-channel CRUD, account linking UI, OAuth flows (Google/Meta/TikTok), DPAPI vault, token refresh, `REAUTH_REQUIRED` | Tokens never in plaintext; refresh tests; 4 channels isolated | 1–2 |
| **M2.5** | Live API spike (you must be present with real accounts) | Evidence log: one real upload per platform, response IDs recorded, every `VERIFY_LIVE` item resolved | 1 (with you) |
| **M3** | Factory integration: folder watcher, manifest schema v1, FFprobe validation, hashing, duplicates, content library UI | Fixture-based tests pass; partial-write safety | 1–2 |
| **M4** | Scheduling and Publishing: durable queue, state machine, retries, rate limits, YouTube adapter (`publishAt`), FB/IG/TikTok adapters, reconciliation, calendar/queue UI | Kill-and-restart test; no double publish; live publish evidence | 2–3 |
| **M5** | YouTube Analytics: daily collection, Reporting API jobs, provenance, revisions, retention curves | Parser tests on recorded real responses; live pull evidence | 1–2 |
| **M6** | Decision engine plus factory feedback plus monetization risk screening | Golden-data tests; traceability test; `INSUFFICIENT_DATA` handling | 2 |
| **M7** | Comments, classification, replies, approval center, circuit breaker, social post drafts | No-publish-without-approval test; breaker tests; Arabic/English classifier report | 2 |
| **M8** | Dashboard completion and reporting: executive overview, charts, alerts, weekly/monthly reports | All 22 sections reachable; route tests | 1–2 |
| **M9** | Reliability and final verification: regression, security review, restore drill, Windows install guide, acceptance run | Full acceptance checklist (spec §16) with evidence | 1–2 |

---

## G. Risk Register

| # | Risk | Sev | Likelihood | Impact | Mitigation |
|---|---|---|---|---|---|
| G1 | TikTok audit refused for a personal-use app, so no public auto-posting | High | Med–High | TikTok becomes semi-manual | Inbox/draft upload fallback (`MANUAL_ACTION_REQUIRED`); apply early; build the required UX for compliance |
| G2 | Documented API behavior differs from live behavior (YouTube unverified public uploads, IG resumable, CTR availability) | High | Med | Rework in M4/M5 | M2.5 live spike; `VERIFY_LIVE` flags; adapters behind interfaces |
| G3 | Google 7-day refresh-token expiry (Testing mode) | High | High if misconfigured | Silent publishing failure weekly | Use "Personal" audience mode or Production; token-health alert 48 h ahead |
| G4 | PC off or asleep at secondary-platform slot times | Med | High | Missed or late posts | YouTube via `publishAt`; catch-up policy; keep-awake while jobs pending; dashboard warnings |
| G5 | YouTube "inauthentic / mass-produced content" monetization policy hits AI-assisted factories | **Critical** (business) | Med | YPP rejection or demonetization | Monetization screening (M6); feedback stresses originality and editorial value; never claim guarantees |
| G6 | Cold start: 3 new channels have too little data for statistics | Med | Certain | Weak recommendations early | Bayesian shrinkage to channel/portfolio priors; explicit `INSUFFICIENT_DATA`; minimum-sample gates |
| G7 | Comment classification without an LLM is weak, especially on Arabic dialect | Med | Med | Poor triage | Rules plus local lightweight model (scikit-learn) trained on your labeled comments; human approval always required |
| G8 | Duplicate publish after crash mid-upload | High | Low–Med | Duplicate content (spam signal) | Idempotency keys, `NEEDS_RECONCILIATION` state, remote lookup before retry |
| G9 | Account restriction from abnormal activity | High | Low | Channel strikes | Volume limits, circuit breaker, no auto-resume, human-approved replies only |
| G10 | DPAPI tokens not portable across machines | Low | Med | Re-auth after restore | Documented; restore marks accounts `REAUTH_REQUIRED` |
| G11 | Factory output format unknown or inconsistent across 4 factories | Med | High | Ingestion failures | Versioned manifest schema plus per-factory adapters; you supply samples before M3 |
| G12 | Windows-specific code untestable in a Linux dev container | Med | Certain | Late Windows bugs | GitHub Actions `windows-latest` runner (free minutes on private repos are limited; fine at this scale); your manual reboot test in M1 and M9 |
| G13 | Platform API deprecations (Graph API versions roughly every 2 years) | Low–Med | Med | Breakage | Version pinned in config; health monitor alerts on deprecation headers |
| G14 | Revenue metrics 403 for non-YPP channels misread as zero revenue | Med | High | Wrong decisions | Store as `UNAVAILABLE` with reason; engine ignores the revenue signal when unavailable |

---

## Conflicts and Ambiguities in the Specification (need your decision)

| # | Item | Recommendation |
|---|---|---|
| C1 | Repo is the unrelated Android project. Spec root is `C:\CreatorOS4\`. | Create a **new repo `CreatorOS4`** and add it to the session. Fallback: an isolated `creatoros4/` folder here (where this report lives now). |
| C2 | "No LLM at runtime" vs "suggested reply generation" and "prepare metadata" | Metadata comes from the factory manifest plus deterministic templates; replies come from a template library selected by classifier. Confirm this is acceptable. |
| C3 | Feedback to Instinct via WhatsApp | Zero cost means **files plus copy-ready text**, no WhatsApp API. Confirm. |
| C4 | Which content goes to which platform (long videos on IG/TikTok/FB?) | Default: Shorts go to all 4; long-form to YouTube plus Facebook only. Configurable per channel. |
| C5 | Manifest: does any factory already emit `metadata.json`? | Please provide one sample output folder per factory before M3. |
| C6 | Names, niches and languages of the 3 new channels | Needed for M2 seed data and comment classifier languages |
| C7 | Thumbnail CTR is a "required" metric but may be unavailable | Treated as `VERIFY_LIVE`; the engine works without it |
| C8 | "Engagement metrics: shares" for Shorts vs long | Available, but Shorts and long-form are analyzed in separate cohorts (spec §9 already implies this) |

---

## H. Final Recommendation

**Next step: Milestone 1 — Foundation**, preceded by your answers to C1–C6 (C1 is blocking: it decides where code goes).

**Milestone 1 acceptance criteria (all must pass before M2):**
1. Project skeleton with all 24 modules as packages with defined interface stubs. Each module documents its responsibility; no business logic yet.
2. `pyproject.toml` with pinned OSS-only dependencies; no LLM SDK present (automated check).
3. SQLite database created in WAL mode with foreign keys on; initial Alembic migration creates the core tables (channel, platform_account, content_item, media_asset, publish_job, job_event, metric_snapshot, audit_log, setting).
4. Platform enum contains exactly YouTube, Facebook, Instagram and TikTok (test).
5. Four channels can be seeded and remain isolated (test).
6. Structured JSON logging with secret redaction (test proves a token string never reaches the log).
7. Backup command produces a consistent online backup; `integrity_check` returns ok; restore round trip test passes.
8. Dashboard shell runs on `127.0.0.1` only, with CSRF middleware, navigation for all 22 sections (placeholders clearly labeled "Not implemented"), and a health endpoint.
9. Windows startup script plus Task Scheduler registration script (PowerShell). Verified on your PC by reboot (manual evidence), because it cannot be verified in this container.
10. `pytest` suite green on Linux CI **and** on a Windows runner; test report attached.
11. Milestone report: changed files, test output, failures, deviations.

**Parallel actions for you (no code, start now because of lead times):**
- Create a Google Cloud project and enable YouTube Data API v3, YouTube Analytics API and YouTube Reporting API. Set the OAuth audience to Personal/Production (not Testing).
- Phone-verify all 4 YouTube channels (custom thumbnails).
- Convert all 4 Instagram accounts to Professional and link each to its Facebook Page.
- Create a Meta developer app (Development mode) and add yourself as admin.
- Create a TikTok developer app with Content Posting API enabled, and plan the audit submission.

**STOP: awaiting your explicit approval of this assessment and answers to C1–C6.**
