# JustInTime — Design Documentation

## At a glance

| | |
| --- | --- |
| **Architecture** | Android app (Kotlin, Jetpack Compose, MVVM: screen → ViewModel → repository) and a Django REST server on Render with Neon Postgres. The server computes every alarm and is the only part that calls Kakao, Seoul transit and the LLM (2.1). |
| **On the phone** | `AlarmManager` alarms that survive reboot and a dead server; a trip-tracking service that decides departure and arrival on the phone and uploads only times and decisions, no coordinates; WorkManager queues for offline uploads (2.2.1). |
| **On the server** | Alarm = event start − learned buffer − τ-quantile of (prep + corrected travel). Prep from dismissal-to-departure gaps; travel corrected per route, time of day and walking speed; buffer adjusted nightly by a GitHub Actions job (2.2.6). |
| **AI** | Learned estimates above, bounded and with fallbacks; a weekly summary written by an OpenAI-compatible LLM from the week's figures only, checked for invented numbers and replaced by a template when it fails (2.2.2, 2.2.6). |
| **Data** | 26 tables in the schema diagram; the key ones are `Event`, `PlanRevision`, `AlarmLog`, `TripObservation`, `WeeklySummary`, `LlmCall`, `ApiRequestLog` (2.2.4); REST API in 2.2.5. |
| **Patterns** | Strategy (prep sources), Chain of Responsibility (computing a plan), Factory (faster-route alternative), Repository + DI + Observer (app ViewModels) (2.3). |
| **Final build** | `main` `d32ea2e`: app 0.19.2 (versionCode 22), server code 0.23.0 with account deletion (2.2.9). |

## 1. Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-09-30 | Iteration 1. The system as of 0.9.0 |
| 1.1 | 2026-10-07 | Updated to 0.10.0 (`main` `0682182`): sign-up checks, per-event alarm switch, address search, UI-driven QA run |
| 1.2 | 2026-10-08 | Reorganized along the course template: external libraries and where each is used, architectural decisions compared with alternatives, app and server class diagrams, database schema with constraints, learning, caching, offline sync and concurrency rules. The verification section was removed; testing belongs in the Testing Documentation |
| 2.0 | 2026-10-18 | Iteration 2 (app 0.11.0, `main` `8148108`). Added the OpenAI-compatible LLM (through OpenRouter) as an external service for the weekly summary, with the decisions around it. New server modules: risk options, plan history, weekly summary and LLM client, request log middleware. New tables `PlanRevision`, `AlarmLog`, `ApiRequestLog`, `WeeklySummary`, `LlmCall` and new columns `Event.destination_is_home`, `TripObservation.entered_at`, `AlarmPlan.travel_sample_count`. New endpoints `GET events/{id}/risk-options` and `POST alarm-logs/batch`; route candidates grouped by mode. Arrival on the first fix within 100 m; same-day switch reset on manual creation. New app screens (⑤ options, ⑬-e route map, ⑨ day detail) and the alarm log queue. Logging and retention rules |
| 2.1 | 2026-10-23 | Checked against `main` `e3698d7`. Weekly recurring events (`EventRecurrence`, `Event.recurrence` and `recurrence_date`, `repeat_weekdays`). Calendar link (⑱, `CalendarLinkStore`). Route paths for every mode. Daily training on GitHub Actions, learning from the decision-time raw route minutes in `PlanRevision`. A failed route lookup on recompute keeps the last plan. Coarse-fix departure. CI with the emulator job |
| 3.0 (draft) | 2026-10-30 | Iteration 3, in progress: server side checked against `main` `af9f8c7` (source 0.14.0). Kakao and Google ID-token sign-in (`SocialAccount`, PyJWT and cryptography) and refresh-token revocation (SimpleJWT `token_blacklist`). New tables `BufferAdjustment`, `SocialAccount`; new columns `Event.include_prep`, `Event.skipped_at`; a manual arrival may come without a location; `PlanRevision.trigger` adds `learning`. New endpoints `POST auth/logout`, `POST auth/me/logout-all`, `POST auth/social/{provider}`, `POST DELETE auth/me/social/{provider}`, `POST DELETE events/{id}/skip`; `PATCH events/{id}` recomputes by what changed. Learning: safety buffer from lateness, prep time from GPS departures, block taps filtered by range, alarms refreshed after training without a route lookup. Route choice: up to five transit routes, routes differing only by bus merged, a default from past choices. App: missed-alarm notice and the five-route limit; _the app screens for the rest are to be added_ |
| 3.0 | 2026-11-06 | Checked against `main` `5dc51ef` (server 0.20.0). App side of Iteration 3 (section 2.2.1): event edit, include-prep switch, "not attended", manual arrival, reroute when late and the route check before leaving, arrival and trip state restored after a restart, Kakao and Google SDK sign-in, server logout with Keystore-encrypted tokens, other homes on the phone, password reset and change, the logo. Server: tables `SavedPlace`, `EmailCode`, `UserTravelProfile`, `TripReroute`; columns `User.email_verified_at`, `Event.origin_place`, `Event.prep_learning_excluded_at`, `Event.client_request_id`, `EventTag.user`, `PlanRevision.walk_minutes_raw`. Endpoints for password reset and change, email verification, saved places, user event types and reroutes; `routes/live` judges lateness. Travel learning split into route correction, time-of-day factor and walking speed; the buffer starts at 5 minutes; up to seven transit routes; event creation that survives a crash; the LLM call capped at 15 s |
| 4.0 (draft) | 2026-11-16 | Iteration 4, in progress. App checked against `main` `d296ce4` (the app on `front-iter4` `a52d9b2` is the same); server checked against `back-iter4` `86a1293` (source 0.21.0, **not deployed yet**: the shared server is still 0.20.0). App (section 2.2.1): a bottom tab bar (Home · Trip · Report · Me) with one back stack per tab, Home redrawn, a Trip tab, the weekly report as a tab that opens on this week, a Me tab with Homes and Permissions sub-screens, a first-run intro, a Home coachmark, a help screen with a contact sheet, the on-time probability sheet, wheel pickers in place of the clock dial, an alarm-time sheet in place of ⑤ options, a recurring-edit scope sheet that turns on with server 0.21.0, renaming and deleting own event types, nickname errors at the field, a learning-reset dialog and a Sunday-noon weekly report reminder. Server (back-iter4): new tables `LoginAttempt`, `Inquiry` (new app `support`); new columns `Profile.intro_seen_at`, `coachmark_seen_at`, `learning_reset_at`, `EventRecurrence.until`, `split_from` and fifteen alarm-control columns on `AlarmPlan`. New endpoints `PUT DELETE events/{id}/alarm/time`, `POST events/{id}/alarm/confirm`, `POST events/{id}/alarm/proposal/{accept,reject}`, `POST auth/me/learning/reset`, `POST support/inquiries`, `GET routes/history`; `PATCH DELETE events/{id}` take `scope`; `auth/token` locks an email after 5 wrong passwords (423); saved-place names may not repeat or be "집"; server sentences in the polite 해요 style, with the LLM summary checked for it (`PROMPT_VERSION` 4) |
| 4.0.1 (draft) | 2026-11-16 | Corrections after an independent check against the code: an own time raises a proposal on any recompute (2.2.6); `recommended_key` falls back to the profile's default τ; an own time must be after now; which packages are new in 4.0; which new columns carry `db_default`; why login lock answers 423 |
| 4.0.2 (draft) | 2026-11-16 | Section 2.3: the planned Iteration 5 refactoring of `HomeViewModel` (target, pattern, rationale), to be agreed with the app owner |
| 4.0.3 (draft) | 2026-11-16 | Server 0.21.0 deployed on 11-16 (`back-iter4` merged into `main` `a175b4d`): the "not deployed yet" notes replaced, the contracts link points at `main` |
| 4.1 | 2026-11-19 | Iteration 4 final. The page now reflects the Iteration 4 final code on `main` `16b232e` (app 0.15.1, server 0.21.0). App (section 2.2.1, "Added or changed in 4.1"): the three app commits after `d296ce4` — `fffab60` (11-17) and `e598e97`, `4ecf9bc` (11-18) — add the "알람 추가" (add alarm) bottom sheet with its required-field rule, past-time rule and origin sheet, the alarm confirmation sheet, the user's own alarm time with revert and confirm (`UserAlarmRule`), change proposals as a card with a heads-up and a deadline alarm on the phone (`AlarmProposal`, `ProposalCard`, `ProposalHeadsUp`, `ProposalDeadlineReceiver`), the login-lock countdown (`LoginLock`), saved-home name checks (`SavedHomeLabel`), recent destinations from the route history (`RouteHistoryApi`, `RecentDestinations`), ④ and ⑬ Route choice redrawn (`AlarmDecisionLogic`, `RouteChoiceLogic`, `RoutePrefill`), trip tracking that resumes after the app is killed (`ActiveTripStore`, `TripResume`, `TripWatchdog`), an offline copy of the way there (`RouteSegmentsStore`), one clock format (`ClockText`) and plain wording on most older screens; no new package. The class diagrams and the API and alarm-control notes (2.2.5, 2.2.6) say what the app now calls; 2.3 gives `HomeViewModel`'s size and direct `ApiClient` calls at the final code. Server: one fix, `82e044e` in `planning/risk_options.py` (quick picks get a probability when only one of prep and travel has a spread); the version string stays 0.21.0 |
| 4.2 | 2026-11-20 | Iteration 4 final: `main` `9496202`. The three app-only commits after `16b232e` (`0a15bc5`, `17816cd`, `0b3d308`; app still 0.15.1, server unchanged) are described in section 2.2.1, "Added or changed in 4.2": the token refresh on its own OkHttp dispatcher (also under Concurrency), a problem-report entry reusing the contact sheet (`Inquiry.Source`), system back that follows the on-screen ‹ (`SystemBack`, `AuthViewModel.SystemBack`), an alarm screen that hands over to a second alarm (`AlarmHandover`), a retry card on ④ (`AlarmDecisionRules`), add-sheet endpoint rules (`AddEndpoints`), code-point text limits (`TextLimit`), measured text widths (`TextWidth`), `NavState.push` and `close`, one server probability for the time that rings (the alarm-time sheet no longer reads the distribution, 2.2.5 and 2.2.6) and the release signing config; 2.3 gives `HomeViewModel`'s size and direct `ApiClient` calls at `9496202` |
| 4.3 | 2026-11-20 | Server 0.22.0 on `back-iter4` (`0a66637`; 14 commits by Park Junha on top of `main` `1179ab8`), **not merged or deployed**: `main` and the shared server stay at 0.21.0, and the merge and deployment are planned after UAT cycle 2 (11-23). Described as such in 2.2.2 (new modules `planning/on_time.py` and `routing/timing.py`), 2.2.4 (migration `planning 0015_alarm_probability_precise`: four nullable decimal probability columns on `AlarmPlan`), 2.2.5 (new fields and `routes/candidates?arrive_by=`) and 2.2.6 (one on-time probability formula, never 100%; the prep minutes of the time that rings; the AI summary for thin and unfinished weeks and one record count for the summary and the verdict; the default route from the last trip from the same origin). Nothing else changed |
| 5.0 (draft) | 2026-11-30 | Iteration 5, checked against `main` `38b3a69` (app 0.18.0, server changes merged but not deployed). Section 2.3 Design Patterns written: Strategy (prep-time sources), Chain of Responsibility (alarm plan computation), Factory (faster-route alternative), Repository and dependency injection with Observer (app feature ViewModels), each with where, why, alternatives, roles, code and benefits, and the outcome of the refactoring planned in 4.0.2. New 2.2.9 lists the other Iteration 5 changes; sections 2.1–2.2.8 still describe 4.3 |
| 5.0.1 (draft) | 2026-12-03 | Weekly summary: `PROMPT_VERSION` 6 (`fc9021e`), prompt rules 10–12 and the template changes |
| 5.0.2 (draft) | 2026-12-03 | Section 2.2.9, "After the alpha test": app 0.19.0 (versionCode 20) and server 0.23.0 on `main` `fc9021e`. The alarm sounds from a foreground service; a second, "late" alarm at `last_depart_at`; transit candidates without a cap (`extra`); `scope` on the alarm time of repeating events; weekdays per routine block; the new fields, endpoints and migrations |
| 5.1 (draft) | 2026-12-04 | Cross-checked the design inventory against main 8744879: no mismatches found. Added the Iteration 4.3 baseline note to 2.2.1; updated 2.2.9 to record the shared-server 0.23.0 deployment and the onboarding back-path change, with physical-phone verification still pending |
| 6.0 (draft) | 2026-12-11 | Final: checked against `main` `839b2ac` (app 0.19.0 / versionCode 20 with no version bump since, server 0.23.0). 2.2.9 adds the four app commits after `8744879`: `26efed3` (12-06) removes the Trip tab (three tabs; the `TripTabScreen` composable is deleted, its file kept for ④'s "가는 길" card), adds the round + button on Home, drops the Trip tab from the coachmark and Home's [이 알람 확인]; `d143bd1` tidies the evidence boxes and fixes a server test; `acc2714` (12-09) removes ④'s [이 알람 확인] and slims the evidence boxes, form fields and weekday row; `839b2ac` (12-10) only adds boarding and transfer stops on route cards; the affected rows of 2.2.1 and 2.2.7 point there. Live position fixed in 2.1.1, 2.1.3, 2.2.1, 2.2.3, 2.2.5, 2.2.6, 2.2.7 and 2.3.3: since `3ad4929` (11-28) the app no longer calls `routes/live` and sends no position while moving (the 5.1 cross-check missed this). Inventory: Firebase Crashlytics and `requests` added to 2.1.2; the Iteration 5 columns added to the 2.2.4 diagram; five Iteration 5 migrations missing from 2.2.9 added; the planned `upstream_ms` noted as not implemented; deployment notes in 2.2.9 made factual, with TBDs; a leftover 5.0 sentence removed from 2.2.9. Endpoints, server version, app version and the 2.3 pattern locations match the code |
| 6.1 (draft) | 2026-12-13 | Covers `main` up to `09d2f47` (Kim Sooyeon, 12-12; app still 0.19.0 / versionCode 20, server `APP_VERSION` still 0.23.0, no migration). 2.2.9 adds it as the fifth commit after `8744879`: in-app account deletion (Me › 설정 › 회원 탈퇴, `POST auth/me/delete`), "현재 위치 사용" on ⑭, "캘린더 변경 · 추가" on calendar import, shorter terms links and social sign-up text, larger screen headers and shorter Settings text. Its server part was missing on the shared server earlier on 12-13 (404) and is there later that day (401 without sign-in), still under 0.23.0. Later on 12-13, `d32ea2e` (app 0.19.2, versionCode 22; the evaluated build and the submitted APK) changes the place picker (2.2.9). Also: rows for account deletion and the current-location home in 2.2.1; `views_delete.py` / `AccountDeleteView` in the 2.2.2 table and diagram; `POST auth/me/delete` in the 2.2.5 Auth row with its contract; the 2.2.9 version table and latest-migration line; in 2.3.4, `HomeViewModel`'s size and a note that `DeleteAccountViewModel` calls `ApiClient` without a repository |
| 6.2 | 2026-12-13 | "At a glance" summary added at the top; final evaluated build `d32ea2e` recorded in 2.2.9 |

---

## 2. System Design

### 2.1 System Architecture

#### 2.1.1 Overview

JustInTime is a client–server system. The Android app follows MVVM: Compose screens
observe `StateFlow` state from ViewModels, ViewModels call repositories, and repositories
talk to the server and to local storage. The server is a Django REST API that computes
every alarm, stores all data and is the only part that calls external services.

```mermaid
flowchart LR
  subgraph phone [Android app]
    ui["Compose screens<br/>(View)"] -->|"user actions"| vm["ViewModel"]
    vm -->|"StateFlow"| ui
    vm --> repo["Repository<br/>(Model)"]
    repo --> local["Room cache · SharedPreferences"]
    platform["AlarmManager · trip-tracking service · WorkManager"] --> repo
  end
  repo -->|"HTTPS · JSON · JWT"| api["Django + DRF<br/>Render (Docker)"]
  api --> db[("Neon Postgres")]
  api --> kakao["Kakao<br/>routes · places · reverse geocoding · static maps"]
  api --> seoul["Seoul subway · bus<br/>real-time arrivals"]
  api -.->|"weekly figures only"| llm["OpenAI-compatible LLM<br/>(OpenRouter)<br/>weekly summary"]
```

| Part | Stack |
| --- | --- |
| App | Kotlin, Jetpack Compose, minSdk 34 / targetSdk 37 |
| Server | Python, Django 5.2, Django REST Framework, SimpleJWT, gunicorn |
| Database | Neon Postgres — one database for development and deployment; tests use in-memory SQLite |
| Hosting | Render free plan, Docker, Singapore. Sleeps after 15 min idle |
| CI | GitHub Actions: backend tests · app–server contract check · app tests + lint + build · app integration tests on an emulator. A second workflow trains the models every day |

**Principles**

- **The server computes every alarm and decides which ones ring.** The app caches and
  displays. One formula in one place, so there is never a question of which side is right.
  From 4.0 (back-iter4) the user can set their own alarm time; the server stores it next to
  the recommended one and still says which time rings (`effective_alarm_at`).
- **The app never calls external APIs.** A key shipped in an APK can be extracted, so the
  server proxies, throttles and budgets calls (Kakao's free quota is 1,000 per day).
- **No movement traces.** Only the fix that decided a departure or arrival is stored.
  The server does not keep the live route or the positions sent while moving. Since Iteration 5
  the phone decides departure and arrival itself and uploads no coordinates at all (time,
  accuracy and distance only; `observations 0008` erased the stored ones), and since `3ad4929`
  (11-28) it sends no position while moving (2.1.3).
- **No invented numbers.** Without evidence a value stays blank and the screen says why.
- **The LLM only words what was computed.** It receives the week's aggregate figures, and
  a sentence that states any other number is thrown away for a fixed template. Every
  figure on screen still comes from our own code.

#### 2.1.2 External libraries and services

**App**

| Library | Used for | Where |
| --- | --- | --- |
| Jetpack Compose (BOM) + Material 3 | Every screen | `ui/` |
| AndroidX Lifecycle (ViewModel) + Kotlin coroutines and Flow | Screen state as `StateFlow`; network and disk work off the main thread | `HomeViewModel`, `AuthViewModel` |
| Retrofit + Gson converter | REST client; JSON to Kotlin data classes | `data/remote/*Api.kt`, `ApiClient` |
| OkHttp logging interceptor | HTTP log in debug builds, with password fields masked | `ApiClient` |
| OkHttp interceptor (own) | Sends `X-App-Version` on every request so the server log can tell app versions apart | `AppVersionInterceptor` |
| Room (+ KSP) | Read-only offline cache of events, profile and routine blocks | `JitDatabase`, `CacheDao`, `OfflineCache` |
| WorkManager | Observation and alarm-log upload, plan sync every 6 h, route refresh every 15 min | `background/` (`JitWork`, three workers) |
| Google Play services Location (fused provider) | Location fixes for trip tracking and "use current location" | `TripTrackingService`, `CurrentLocation` |
| Kakao SDK 2.26.0 (3.0) | Kakao sign-in; the app sends only the ID token to the server | `ui/auth/SocialSignIn.kt`, `JitApplication` |
| Credential Manager 1.6.0 + googleid 1.1.1 (3.0) | Google sign-in for an ID token, with the server's web client ID as the audience | `ui/auth/SocialSignIn.kt` |
| Firebase Cloud Messaging | Declared only; no messaging service yet (push is planned for group rooms). The Sunday report reminder of 4.0 is a local alarm instead (section 2.2.7) | `build.gradle.kts` |
| Firebase Crashlytics (team request A-6, `10cbd5a`, 11-22) | Crash reports. Only the server's numeric user id and three keys (app version, server version, screen) are attached, and values shaped like emails, tokens or coordinates are filtered out. Off on the `e2e` build and while device tests run | `diagnostics/CrashReport.kt`, `JitApplication` |
| JUnit 4, kotlinx-coroutines-test | JVM unit tests | `src/test` |
| AndroidX Test, Compose UI Test, Room | Device integration tests with fake APIs (`integration` package) | `src/androidTest` |
| UI Automator | Instrumented end-to-end flows on the `e2e` build (`com.swpp.wakeup.qa`) | `src/androidTest` |

Android platform APIs are used directly, without a wrapper library: `AlarmManager.setAlarmClock`,
full-screen-intent notifications, a foreground service of type location, broadcast
receivers for boot, app update and clock changes, and the calendar provider for the
calendar list (⑱, ⑯) and import. Since 3.0 the Android Keystore holds an AES-256/GCM key that
encrypts the tokens (`TokenCipher`); `androidx.security:security-crypto` was not used because it
is deprecated. Since 4.0 `AlarmManager.setWindow` (a 15-minute window, not an exact alarm) wakes the
weekly report reminder, which posts on its own notification channel. Iteration 4 added no new
library on either side; Crashlytics followed on 11-22 (table above).

**Server**

| Library | Used for | Where |
| --- | --- | --- |
| Django 5.2 | ORM, migrations, admin, settings | all apps |
| Django REST Framework 3.18 | Views and serializers, per-scope throttling, pagination (20 per page), one error format | `apps/*/views.py`, `apps/common/errors.py` |
| SimpleJWT 5.3 | Access tokens (30 min) and refresh tokens (14 days); since 3.0 its `token_blacklist` app keeps revoked refresh tokens | `accounts/views.py` (`LoginView`, `LogoutView`, `LogoutAllView`), `accounts/tokens.py`, settings |
| PyJWT + cryptography (3.0) | Verifies Kakao and Google ID tokens (RS256) against the providers' public keys | `accounts/social.py` |
| requests | Fetches the providers' public keys (JWKS) for that check; also used by the team's `scripts/check_*.py` | `accounts/social.py`, `scripts/` |
| django-cors-headers | CORS headers | settings |
| dj-database-url + psycopg 3 | `DATABASE_URL` parsing; Postgres driver with persistent connections (600 s) and health checks | settings |
| python-dotenv | Loads `backend/.env` in development | settings |
| gunicorn | WSGI server in the Docker image (2 workers, 60 s timeout; migrations run at start) | `Dockerfile` |
| whitenoise | Static files (admin) in production | prod settings |
| pytest + pytest-django | Backend tests | `apps/*/tests` |

HTTP calls to Kakao, the Seoul APIs and the LLM use the standard library (`urllib`) in
`routing/clients.py`, `routing/realtime.py` and `reports/llm.py`; there is no LLM SDK.
Distributions are our own code (`planning/distributions.py`), not numpy.

**External services**

| Service | Used for | Called from |
| --- | --- | --- |
| Kakao APIs | Route candidates (transit, walk, bicycle, car), place and address search, reverse geocoding, static map images | `routing/clients.py` |
| Seoul Open Data | Real-time subway and bus arrivals shown on route candidates | `routing/realtime.py` |
| Kakao Login, Google Sign-In (3.0) | Social sign-in: the app sends the provider's ID token, and the server checks it against the provider's public keys (`kauth.kakao.com/.well-known/jwks.json`, `www.googleapis.com/oauth2/v3/certs`) and the audience in `KAKAO_NATIVE_APP_KEY` / `GOOGLE_WEB_CLIENT_ID`. The app gets the token from the Kakao SDK or Credential Manager | `accounts/social.py`, app `ui/auth/SocialSignIn.kt` |
| SMTP mail (3.0) | Password-reset and email-verification codes. Set by `EMAIL_HOST` and the related variables; without them the mail goes to the server log. From 4.0 (back-iter4) also the team notice for each in-app inquiry, sent to `SUPPORT_INBOX_EMAILS` with the user's reply address as `Reply-To`; with no inbox set, or a console or dummy backend, nothing is sent and the inquiry is only stored | `accounts/codes.py`, `support/notify.py`, Django mail |
| OpenAI-compatible chat completions (OpenRouter, `openai/gpt-4.1-mini`) | The weekly report's plain-language summary. Any compatible endpoint works through `OPENAI_BASE_URL`, `OPENAI_MODEL` and `OPENAI_API_KEY`; with none set, the template is used | `reports/llm.py`, called from `reports/summary.py` |
| Neon | Postgres database | Django ORM |
| Render | Hosting (Docker, free plan) | `render.yaml` |
| GitHub Actions | CI, and the daily `train_models` run against the production database (secret `TRAINING_DATABASE_URL`) | `.github/workflows/ci.yml`, `train-models.yml` |

#### 2.1.3 Architectural decisions

| Decision | Alternatives considered | Why |
| --- | --- | --- |
| Native Android (Kotlin, Compose) | Flutter, React Native | Exact alarms, full-screen intents and re-registration after boot need direct platform access; a plugin layer makes them hard to debug |
| Client–server, with every alarm computed on the server | Computing on the phone | One formula in one place. The phone would need the same estimators, route data and learned values, and two copies drift. Cost: unchecking a block needs a round trip (N10) |
| The server proxies every external API | The app calls Kakao directly | A key in an APK can be extracted, and only the server can throttle and budget the shared free quota |
| REST with JSON over HTTPS | GraphQL, WebSocket | Every interaction is a request and a response on a few resources. The only live data was the position while moving, sent once a minute to `routes/live`, so polling was enough. Since `3ad4929` (11-28) the app no longer calls `routes/live` (`EventRepository.liveRoute` returns no route without a request), and the position stays on the phone, so nothing live is sent at all. The free server sleeps when idle, which suits short requests rather than held connections. Push, when needed, is planned through FCM |
| JWT access and refresh tokens | Server sessions with cookies | Stateless for a mobile client, and background workers can call the API with the stored token. A network failure during refresh keeps the user signed in (AT-14) |
| One shared Neon Postgres for development and deployment | A local SQLite per developer; Render Postgres | Separate databases drifted apart. Render's free database expires after 30 days, and when declared in `render.yaml` it attached itself and broke sign-in. Tests still use in-memory SQLite |
| Store only the chosen route's key | Store the chosen route's minutes | Minutes go stale when timetables change and could be forged; the key is resolved again on every computation |
| Read-only offline cache | Offline editing with later sync | The server is the source of truth for alarms, so offline edits would need conflict rules. What matters offline is reading: the event list and why each alarm is set, and the alarms already registered keep ringing |
| Background work on the phone (WorkManager) and a foreground service for trips | Server cron jobs; background location permission | Render's free plan has no cron. A foreground service started at dismissal needs no background-location permission |
| Daily training as a scheduled GitHub Actions workflow (2.1) | Render Cron Job; Celery Beat; running it by hand | Free, no Redis or second worker on Render. A `verify` job runs the learning tests first, and the training job connects only to the database in its secret, with its own settings and no server keys. GitHub may delay a scheduled run, which a daily batch tolerates |
| Weekly repeat as one rule plus ordinary events per occurrence, created 7 days ahead (2.1) | One event with a repeat rule; creating every occurrence up front | Every occurrence needs its own plan, switch, observations and report row, which already hang off `Event`. Creating only the next 7 days keeps Kakao calls bounded; a deleted date is stored as an exception so it doesn't come back |
| The LLM is called only by the server, sees only aggregate figures, and its sentence is checked; a template is the fallback (2.0) | The app calls the LLM; the LLM computes the report; no fallback | A key in the APK could be extracted and spent. Titles, places and coordinates are personal (N19, N47). An LLM can state a wrong number fluently, so the numbers come from our code and a sentence with any other number is dropped (N49). With the template, the report never depends on an outside service being up or paid for |
| An OpenAI-compatible HTTP endpoint, configured by base URL, model and key | A provider SDK; a fixed provider | One small `urllib` client works with OpenAI, OpenRouter or a course-provided endpoint; the team key is an OpenRouter key. No new dependency in the image |
| Arrival on the first valid fix within 100 m (2.0) | 50 m for 2 minutes | Indoors, accuracy often gets worse than 50 m, those fixes are dropped, and the 2-minute stay never completed, leaving "confirming arrival" on screen. Campuses and apartment complexes are larger than 50 m. Cost: passing within 100 m on the way counts as arriving again, which the 2-minute stay had prevented, and the arrival is recorded at the edge of the radius rather than at the door. The time the radius was entered is stored separately, so both can be measured later |
| Risk choice stored in the existing `tau_override` (2.0) | A new "risk level" field | The plan already computes from τ, and the DB already constrains it to 0.5–0.999; a second field would need its own precedence rules |
| A manual event resets that day's switches (2.0) | Keep every manual switch until the user changes it | Decided at the [Oct 12 meeting](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Oct-12-Meeting-Log): once an event is added, the day should follow the first-alarm rule again, since earlier manual choices were made for a different set of events. Calendar import is excluded because it runs in bulk and isn't a decision about that day |
| The user's own alarm time, its confirmation and change proposals live on `AlarmPlan`; `alarm_at` stays the recommended time and a new `effective_alarm_at` says what rings (4.0, back-iter4) | Change the meaning of `alarm_at`; a separate table for user choices | The heuristic evaluation rated "the alarm can't be changed or approved" a major problem (3). `depart_by`, `prep_minutes`, the plan history and travel learning are all computed from the recommended time, so redefining `alarm_at` would skew them, and older apps keep ringing at the recommended time. The event list already reads the plan with `select_related`, so columns on it cost no extra query |
| The server has no scheduler or push, so the deadline of an unanswered proposal is applied lazily by the server and on time by the phone (4.0, back-iter4) | A server cron or FCM push at the deadline | Render's free plan has no cron and FCM isn't set up. The server sends the deadline (`answer_by`) and settles an expired proposal whenever it next reads or recomputes the plan, as of the deadline, not of the read; the app schedules the same switch on the phone. Both reach the same answer without talking to each other |
| Login attempts counted per email on the server, in the database (4.0, back-iter4) | Counting in the app; a counter in the cache | A count kept in the app is reset by reinstalling or by another phone. The production cache is a `/tmp` file that a restart clears, which would quietly lift a lock. Unknown emails are counted the same way, so the answer doesn't reveal which accounts exist |
| New app features that need a newer server turn on by the server's `version` from `/api/health` (4.0) | Ship the app only after the server; feature flags on the server | The app and server are released separately, and an older server silently ignores an unknown field such as `scope`, which would save something other than what the user chose. The recurring-edit scope sheet appears only from server 0.21.0 (`RecurrenceScope.SINCE_SERVER`) |

---

### 2.2 Design Details

#### 2.2.1 App components

**Baseline.** This subsection describes the Iteration 4.3 app structure. Iteration 5 changes are recorded in 2.2.9, with design patterns in 2.3. Since 6.0, an italic note at the end of a row or bullet says where the code on `main` (`839b2ac`, and since 6.1 up to `09d2f47` of 12-12) no longer matches it.

```
ui/              Compose screens
  ↑ StateFlow  ↓ actions
HomeViewModel · AuthViewModel
  ↓
data/repository  → data/remote (Retrofit) · data/local (Room cache, SharedPreferences)
domain/model     pure calculations — progress, ETA, lateness outlook, map camera — JVM-tested
alarm/           setAlarmClock, full-screen alarm, re-registration after boot, update, clock change
sensing/         TripTrackingService (foreground, location) and TripGeofence (departure/arrival)
background/      workers — observation and alarm-log upload, plan sync (6 h), route refresh (15 min, events within 3 h)
reminder/        Sunday-noon weekly report reminder — setWindow alarm, receiver, worker (4.0)
```

Screens added in 4.0 go into four new packages, `ui/trip`, `ui/me`, `ui/help` and `reminder`, and
into existing ones: `ui/nav` (tab bar), `ui/onboarding` (until 4.0 an empty placeholder) and
`ui/settings` (Homes, Permissions). 4.1 adds no package: its new files go into `ui/events` (the add
sheet and its rules, the origin and alarm confirmation sheets, route choice logic and prefill),
`ui/alarm` (④'s logic, the proposal card), `ui/home` (the add-sheet rule), `ui/common` (form
pieces, label layout, sheet scroll guard), `alarm` (proposal heads-up and deadline), `sensing`
(trip watchdog), `data/local` (active trip, route segments), `data/remote` (route history) and
`domain/model`. 4.2 adds none either: `alarm/AlarmHandover`, `ui/auth/AuthFieldRules`,
`ui/common/TextWidth`, `ui/home/AddEndpoints`, `AlarmDecisionRules` and `SystemBack`, and
`domain/model/TextLimit`.

New in 2.1: `ui/calendar/CalendarLinkScreen` (⑱) and `CalendarSourceList` (the calendar list
shared by ⑱, ⑯ and import), `data/local/CalendarLinkStore`, `ui/home/OnboardingQueue` (⑭ → ⑮ →
⑱ order), and the weekday chips on ⑫.

New in 2.0: `ui/alarm/RiskChoiceScreen` (⑤ options and distribution),
`ui/events/RoutePreviewScreen` (⑬-e, opened inside ⑬), `ui/report/WeeklyReportScreen`
(rebuilt) and `ReportDayScreen` (⑨), `ui/common/JitTimePickerDialog` (the dial shared by ⑮
and ⑫), `data/repository/RiskOptionsMapping` and `ReportMapping` (DTO → screen state, so
screens never format server values), `alarm/AlarmLogQueue` and
`data/remote/AppVersionInterceptor`.

- Dependencies point one way: ui → ViewModel → repository → remote/local. The platform
  packages use repositories directly because they must run without a screen.
- `LoginActivity` holds sign-in and sign-up; `MainActivity` holds every other screen;
  `AlarmActivity` is separate so it can open over the lock screen even when the app
  isn't running.
- Navigation is a small stack (`AppRoute`) held by `HomeViewModel`, not Navigation Compose.
  Since 4.0 there is one stack per bottom tab (`AppTab`, `NavState.tabStacks`): switching tabs
  keeps each tab's screens, and the alarm screen and sign-in stay outside the tabs.
  There is no DI framework yet: `ApiClient` is an object and constructor defaults are the
  test seam.

**Screens, state and data**

```mermaid
classDiagram
  class LoginActivity
  class MainActivity
  class AuthViewModel {
    +state: StateFlow~UiState~
    +login()
    +signup()
    +onPasswordChange(value)
    +onSystemBack()
  }
  class HomeViewModel {
    +nav: StateFlow~NavState~
    +state: StateFlow~UiState~
    +plan: StateFlow~AlarmPlanView~
    +refresh()
    +setAlarmEnabled(id, enabled)
    +submitAdd()
    +recomputePlan(eventId)
    +loadRiskOptions(eventId)
    +openAlarmTimeSheet(eventId)
    +saveAlarmTimeOption(eventId, key)
    +saveAlarmTimeCustom(eventId, minutes)
    +revertAlarmTime(eventId)
    +confirmAlarm(eventId, ringAt)
    +answerProposal(eventId, proposal, accept)
    +openAddEvent()
    +restartOngoingTracking()
    +deleteEvent(id, scope)
    +onAddDestinationHome()
    +openRoutePreview(key)
    +selectTab(tab)
    +loadReport(week)
    +openReportWeek(week)
    +openReportDay(date, eventId)
    +markBlockDone(blockId)
    +finishIntro()
    +dismissCoachmark()
    +openHelp(topic)
    +askLearningReset()
    +sendInquiry(message, email, source)
    +retryPlan(eventId)
    +closeScreen(match)
    +logout()
  }
  class AuthRepository {
    +register()
    +login()
    +checkPassword()
    +logout()
  }
  class EventRepository {
    +loadHome()
    +createEvent()
    +setAlarmEnabled()
    +loadPlan()
    +recomputePlan()
    +loadRiskOptions()
    +saveRiskOption(tau)
    +setUserAlarm(id, alarmAt)
    +clearUserAlarm(id)
    +confirmAlarm(id, alarmAt)
    +answerAlarmProposal(id, accept)
    +routeCandidates()
    +liveRoute()
    +importCalendar()
    +updateEvent(scope)
    +deleteEvent(id, scope)
    +renameTag(key, label)
    +deleteTag(key)
    +markGuideSeen()
  }
  class RoutineRepository {
    +blocks()
    +createBlock()
    +updateBlock()
    +eventBlocks()
    +setEventBlocks()
  }
  class ReportRepository {
    +weekly(week)
    +calibration()
  }
  class ReportMapping {
    <<mapping>>
    +toView(WeeklyReportDto)
  }
  class RiskOptionsMapping {
    <<mapping>>
    +toView(RiskOptionsDto)
  }
  class ApiClient {
    <<object>>
    +auth: AuthApi
    +events: EventsApi
    +profile: ProfileApi
    +routines: RoutinesApi
    +observations: ObservationsApi
    +alarmLogs: AlarmLogsApi
    +reports: ReportsApi
    +health: HealthApi
    +support: SupportApi
    +routeHistory: RouteHistoryApi
  }
  class FirstRunGuideStore {
    +introShown()
    +markIntroShown()
    +coachmarkDone()
    +markCoachmarkDone()
    +wipe()
  }
  class TokenStore {
    +save()
    +updateAccess()
    +clear()
  }
  class OfflineCache {
    +saveEvents()
    +events()
    +event()
    +saveProfile()
    +saveBlocks()
    +wipe()
  }
  class JitDatabase {
    <<Room>>
  }
  class CacheDao {
    <<DAO>>
  }
  LoginActivity --> AuthViewModel
  MainActivity --> HomeViewModel : renders nav and state
  AuthViewModel --> AuthRepository
  HomeViewModel --> EventRepository
  HomeViewModel --> RoutineRepository
  HomeViewModel --> ReportRepository
  AuthRepository --> ApiClient
  AuthRepository --> TokenStore
  EventRepository --> ApiClient
  EventRepository --> OfflineCache
  RoutineRepository --> ApiClient
  RoutineRepository --> OfflineCache
  ReportRepository --> ApiClient
  ReportRepository ..> ReportMapping
  EventRepository ..> RiskOptionsMapping
  ApiClient --> TokenStore : interceptor and authenticator
  OfflineCache --> JitDatabase
  JitDatabase --> CacheDao
  HomeViewModel --> FirstRunGuideStore : intro and coachmark seen on this phone
  HomeViewModel ..> ApiClient : learning reset and inquiry (4.0), route history (4.1), problem report (4.2), without a repository
```

**Alarm, trip tracking and background work**

```mermaid
classDiagram
  class AlarmScheduler {
    +sync(schedules)
    +snooze(schedule, minutes)
    +restoreAll()
    +cancelAll()
    +registered()
  }
  class ScheduledAlarmStore {
    +all()
    +replaceAll(schedules)
    +find(eventId)
  }
  class AlarmReceiver {
    <<BroadcastReceiver>>
  }
  class BootReceiver {
    <<BroadcastReceiver>>
  }
  class AlarmActivity {
    -dismiss()
    -snooze()
    #onNewIntent(intent)
  }
  class AlarmHandover {
    <<value>>
    +next: AlarmSchedule
    +unanswered: AlarmSchedule
    +of(showing, incoming, silencedKeys, rungKeys)
  }
  class TripTrackingService {
    <<foreground Service>>
  }
  class TripGeofence {
    +offer(fix)
    +finalizeArrival()
  }
  class TripLiveState {
    <<object>>
    +snapshot: StateFlow
    +arrival: StateFlow
    +liveRoute: StateFlow
  }
  class TripObservationQueue {
    +enqueue()
    +flush()
  }
  class BlockObservationQueue {
    +enqueue()
    +flush()
  }
  class AlarmLogQueue {
    +record(kind, schedule)
    +flush()
  }
  class LiveRouteStore
  class MorningSessionStore
  class JitWork {
    <<object>>
    +requestObservationUpload()
    +ensurePeriodicSync()
    +cancelAll()
  }
  class ObservationUploadWorker {
    <<Worker>>
  }
  class PlanSyncWorker {
    <<Worker, 6 h>>
  }
  class RouteRefreshWorker {
    <<Worker, 15 min>>
  }
  class EventRepository
  class HomeViewModel
  class WeeklyReportReminder {
    <<object>>
    +scheduleNext()
    +setEnabled(on)
  }
  class WeeklyReportReminderReceiver {
    <<BroadcastReceiver>>
  }
  class WeeklyReportReminderWorker {
    <<Worker>>
  }
  class ProposalDeadlineReceiver {
    <<BroadcastReceiver>>
  }
  class ProposalHeadsUp {
    <<object>>
    +notifyNew(events)
  }
  class ActiveTripStore {
    +current()
    +save(schedule)
    +clear(eventId)
  }
  class TripWatchdog {
    <<object>>
    +schedule(deadline)
    +resumeIfCut(reason)
  }
  class TripWatchdogReceiver {
    <<BroadcastReceiver>>
  }
  AlarmScheduler --> ScheduledAlarmStore
  AlarmScheduler ..> AlarmReceiver : PendingIntent
  AlarmReceiver --> AlarmActivity : full-screen intent
  BootReceiver --> AlarmScheduler : restoreAll
  AlarmActivity --> AlarmScheduler : snooze
  AlarmActivity --> TripTrackingService : start on dismiss
  AlarmActivity --> MorningSessionStore : start session
  AlarmScheduler --> AlarmLogQueue : alarm time set or changed
  AlarmReceiver --> AlarmLogQueue : fired
  AlarmActivity --> AlarmLogQueue : dismissed, snoozed, silenced
  AlarmActivity ..> AlarmHandover : another alarm while on screen (4.2)
  AlarmActivity --> ScheduledAlarmStore : find, and handledKeys (4.2)
  ObservationUploadWorker --> AlarmLogQueue
  TripTrackingService --> TripGeofence
  TripTrackingService --> TripLiveState : publish
  TripTrackingService --> TripObservationQueue
  TripTrackingService --> LiveRouteStore
  TripTrackingService --> EventRepository : reroute only, no live route since 3ad4929
  JitWork --> ObservationUploadWorker
  JitWork --> PlanSyncWorker
  JitWork --> RouteRefreshWorker
  ObservationUploadWorker --> TripObservationQueue
  ObservationUploadWorker --> BlockObservationQueue
  PlanSyncWorker --> EventRepository
  PlanSyncWorker --> AlarmScheduler
  RouteRefreshWorker --> EventRepository
  RouteRefreshWorker --> AlarmScheduler
  RouteRefreshWorker ..> TripLiveState : skips the tracked event
  HomeViewModel ..> TripLiveState : observes
  HomeViewModel --> AlarmScheduler : sync after a fresh load
  HomeViewModel --> BlockObservationQueue : one tap per block
  BootReceiver --> WeeklyReportReminder : scheduleNext
  WeeklyReportReminder ..> WeeklyReportReminderReceiver : setWindow, Sunday noon
  WeeklyReportReminderReceiver --> WeeklyReportReminderWorker : enqueue
  WeeklyReportReminderWorker --> WeeklyReportReminder : notify, then the next Sunday
  AlarmScheduler ..> ProposalDeadlineReceiver : exact alarm at answer_by (4.1)
  ProposalDeadlineReceiver --> AlarmScheduler : settleProposal, the earlier time
  PlanSyncWorker --> ProposalHeadsUp : new proposal
  RouteRefreshWorker --> ProposalHeadsUp : new proposal
  TripTrackingService --> ActiveTripStore : save on start, clear on a normal stop
  TripTrackingService --> TripWatchdog : check every 10 min
  TripWatchdogReceiver --> TripWatchdog : resumeIfCut
  BootReceiver --> TripWatchdog : resumeIfCut after a reboot or update
  HomeViewModel --> TripWatchdog : resumeIfCut on opening
  TripWatchdog --> ActiveTripStore
  TripWatchdog --> TripTrackingService : resume
```

**Added or changed in 3.0**

- **Missed alarm notice.** `ScheduledAlarmStore` keeps a copy of the registered alarms on disk,
  and `MissedAlarms` finds one whose time passed without ringing (a force stop clears the
  app's alarms) before its planned departure time. Home shows it on opening, without waiting
  for the server, so trip tracking can still start that morning
- **Home list kept current.** Home reloads on returning to it (`onForeground`), asks the server
  for events from 5 hours ago, and filters again locally at the next start time while open
  (`HomeList`)
- **Event edit and include prep.** ⑫ (`AddEventScreen`) runs in an edit mode. `EventEditPatch`
  builds the `PATCH` and sends a real `null` to clear a field (Gson drops nulls by default); a new
  place or origin asks for the route again. The include-prep switch sets `include_prep`
- **"Not attended".** `skip` and undo from the morning screen, ④, Home and ⑨; `AlarmSyncPlan`
  leaves skipped events out of the phone's alarms
- **Manual arrival.** `ManualArrival` uploads a `manual` arrival with the last fix, from the trip
  card or the tracking notification, and the button disappears once an arrival exists
- **Restart recovery.** `ArrivalStore` and `ArrivalLedger` keep the arrival and reconcile it with
  `GET observations?event=`; `TripProgressStore` keeps the trip state (moving since, alerts
  already shown) so a restarted `TripTrackingService` resumes, and reloads the live route. Copies
  for another event or older than 6 hours (trip) or 3 days (arrival) are dropped
- **Morning record closes on departure.** `MorningClose` closes the session once a departure
  or arrival is queued, so taps after leaving can't count as prep
- **Reroute.** `RerouteAlert` and `LiveRouteDecision` read the server's `switch_suggestion` from
  `routes/live`: one heads-up notification per route and `RerouteCard`, and [바꾸기] posts
  `events/{id}/reroute` for this trip only. Before leaving, `PreDepartureCheck` calls
  `routes/live` at dismissal and 10 minutes before departure, and Home and ④ show a faster
  alternative before the alarm. _Since `3ad4929` (11-28) the app no longer calls `routes/live`, so
  the in-transit alerts and the pre-departure checks don't run (the code paths remain, with no data);
  the plan's faster alternative still shows on ④ and the alarm confirmation sheet, no longer on Home_
- **Accounts.** `SocialSignIn` (Kakao SDK, Credential Manager) and a terms screen for new social
  accounts; `ServerLogout` revokes the refresh token, and `AuthInterceptor` saves a rotated one;
  `TokenCipher` encrypts the tokens with a Keystore key; password reset and change screens,
  `EmailRule`, and `LastEmailStore` for the last email used
- **Other homes.** `SavedHomesStore` keeps up to five on the phone; they head the origin search
  and switch prep on. They aren't synced with the server's saved places yet
- **Route choice.** Up to seven transit cards; `preferred_key` → `fastest_key` → first card as
  the default; merged bus variants as chips with a time range
- **Map gestures.** `MapCameraMath` commits a drag from what was on screen when it ended, so slow
  responses don't double it, and ignores pinches under 0.42 in log₂ (about 1.34×)
- **Alarm decision.** No recompute button; the applied-alarm card shows only the alarm and the
  probability; a learned buffer and the week's buffer change are labeled; the route's stops and
  the cause of lateness while moving
- **Logo.** Adaptive and monochrome launcher icons and the Android 12+ splash screen
- Tokens are masked in the debug HTTP log, and GET calls the app cancelled aren't retried

**Added or changed in 4.0** (`main` `d296ce4`; mostly the heuristic-evaluation redesign, Figma
section "피드백 적용")

| Area | Components | What they do |
| --- | --- | --- |
| Tabs | `AppTab`, `AppTabBar`, `NavState.tabStacks` | Four tabs, 홈 · 이동 · 리포트 · 내 정보, rooted at Home, Trip, WeeklyReport and Me, each with its own back stack. Home's avatar and report card are gone; their screens are tabs now. _Three tabs since `26efed3` (12-06): the Trip tab was removed (2.2.9)_ |
| Home | `HomeScreen` (rewritten), `HomeLabels`, `LineIcons` | Today's date, then the next-alarm card: alarm time, an on-time chip (a grey "계산 전" chip, `PendingProbabilityChip`, when the server sends no probability), [시각 바꾸기] to the alarm-time sheet; the whole card opens ④. Then today's and tomorrow's events (start, title, place, alarm and switch) and a floating [+ 일정 추가]. Routine and calendar entries moved to the Me tab. Line icons follow Lucide. _Since `26efed3` a round + button opens 아침 루틴 · 일정 추가 (2.2.9)_ |
| Trip tab | `TripTabScreen`, `TripTabLogic`, `HomeViewModel.tripTab` | The nearest event with a route: departure time, arrive-by and probability, then the stops of the route as a vertical timeline (the same checkpoints ④ loads), plus three empty states. Its plan is loaded apart from ④. While moving, the tab still sends the user to ④'s trip card. _Removed in `26efed3` (12-06); its "가는 길" card stays on ④ (2.2.9)_ |
| Report tab | `WeeklyReportScreen` (rewritten), `ReportTabLogic`, `ReportWeekNavigator` | Opens on the week of the phone's today (`week=<today>`), shows the server's `week_start`, and enables › only on `has_next_week`. First card "N번 중 M번 제시간" with a dot per day, then expected against actual on-time rate with that week's calibration verdict, then planned against measured prep. Every number comes from the structured fields of `reports/weekly`, never from the LLM sentence. The older cards below the fold were removed |
| Me tab | `MeTabScreen`, `MeTabLogic`, `HomesScreen`, `PermissionsScreen`, `SettingsScreen` | Grouped rows with their current value (home and other homes, prep time, routine, calendars, notifications and permissions, settings). Permissions checks notifications, full-screen alarms and precise location each time it shows, opens the matching system screen, and holds the weekly-reminder switch. Settings keeps only the account rows |
| First run | `IntroScreen`, `IntroPages`, `HomeCoachmark`, `CoachmarkLogic`, `GuideSeenRules`, `FirstRunGuideStore` | Three intro pages after ⑱ during sign-up (`OnboardingQueue`), then a coachmark over the next-alarm card, [+ 일정 추가] and the Trip tab, drawn outside the `Scaffold` so it covers the tab bar. "Seen" is kept on the phone and on the account (`intro_seen_at`, `coachmark_seen_at` by `PATCH profile`); either one counts, so an older server or no network still works. _Since `26efed3` the coachmark lights only the next-alarm card (or its empty state) and the round + button_ |
| Help | `HelpScreen`, `HelpFaq`, `OnTimeSheet` (`OnTimeProbabilitySheet`), `ContactSheet`, `Inquiry` | Eight questions with search and one open at a time; the on-time sheet draws 10 circles, rounding the probability down; the contact sheet posts `support/inquiries` (10–1000 characters, a reply email) |
| Pickers | `TimeWheel` (`JitTimeWheel`, `JitTimeWheelSheet`), `DurationWheel` (`JitDurationWheelSheet`) | Scroll wheels with snapping replace the Material clock dial (`JitTimePickerDialog` deleted): 1-minute steps for an event's start, 5 for the alarm time, and hours and minutes within 5–240 for prep. ⑮ prep was redrawn around them |
| Alarm time | `AlarmTimeSheet`, `AlarmTimeChoice`, `ProbabilityRule`, `ProbabilityColors` | Replaces ⑤ (`RiskChoiceScreen` and `AppRoute.RiskChoice` deleted). Three quick choices, 여유 있게 · 보통 · 빠듯하게 (the server's safe 0.97, normal 0.90, gamble 0.65, saved as `tau_override`), and a 5-minute wheel whose probability is read from the risk-options distribution (until 4.2; see below). Until 4.1 [맞추기] was enabled only when the wheel matched one of the three, because the app didn't call the server's own-time API yet. One color rule everywhere: under 70% red first, at or above the goal green, otherwise orange |
| Recurring edits | `RecurrenceScopeSheet`, `RecurrenceScope`, `ServerVersion.isAtLeast` | Saving or deleting an occurrence asks "이 일정만 / 이후 일정 모두"; after a weekday change only "이후 일정 모두" is offered. `PATCH` carries `scope` (and the new weekdays), `DELETE` `?scope=following`. Shown only when `/api/health` reports 0.21.0 or later, so it is off against today's shared server |
| Event types | `TagAddDialog`, `EventRepository.renameTag` / `deleteTag` | Own types can be renamed and deleted from the type list (`PATCH` `DELETE events/tags/{key}`) |
| Sign-up | `NicknameField`, `NicknameRule`, `SignupErrorCard` | 1–20 characters counted as code points like the server; the reason under the field, and the server's 400 reason there and in a card |
| Learning reset | `LearningResetDialog`, `LearningReset` | Me › account › 기록 초기화: what is erased and what stays, then `auth/me/learning/reset`; a 404 from a server without it says "아직 서버에서 지원하지 않아요" |
| Account deletion (`09d2f47`) | `DeleteAccountScreen`, `DeleteAccountViewModel` (`DeleteAccountState`), `AppRoute.DeleteAccount`, `HomeViewModel.openDeleteAccount`, `AuthApi.deleteAccount` | Me › 설정 › "회원 탈퇴" (small grey text at the bottom): a screen that lists what is erased, needs a check box, and asks the password again for an account with one (`login_methods` has `password`; not for a social-only account), then posts `auth/me/delete`. The phone is cleaned (`HomeViewModel.logout()`) only after the server's 204; any failure deletes nothing on the phone, and a 404 or 405 says "아직 지원하지 않는 기능이에요…". _Added after 4.3, in `09d2f47` (12-12); its server part isn't deployed yet (2.2.9)_ |
| Weekly reminder | `reminder/` (`WeeklyReportReminder`, `…Receiver`, `…Worker`, `…Logic`) | A heads-up notification on Sundays at 12:00 that opens the Report tab on that week; details in section 2.2.7 |

Not in the app at `d296ce4`, although the server had it since 0.21.0: ringing at
`effective_alarm_at`, the own-time save, confirmation and change proposals, the login-lock screen,
saved-home name errors at the name field, the 254-character limit on the inquiry email, and the
route history. All of these are in the app since 4.1 (below), except the most-used routes.

**Added or changed in 4.1** (`main` `16b232e`: `fffab60` of 11-17, the merge of `front-iter4`
`76e7799`, then `e598e97` and `4ecf9bc` of 11-18; app 0.15.1)

| Area | Components | What they do |
| --- | --- | --- |
| Add alarm | `AddEventSheet`, `AddEventScreen` (`inSheet`), `AddRequired` / `AddRequiredRule`, `SameEndpoints`, `PastTimeRule`, `AddSheetRule`, `OriginSheet`, `JitForm` | A new event is made in a `ModalBottomSheet` over the current tab's root (Figma `545:192`) instead of the ⑫ screen, which stays for editing. Three required fields: where (search, map, two recent places and [집]), arrive by (today · tomorrow · another day and the time wheel) and route; the origin comes from a chip that opens the origin sheet (`658:2177`); title, type and repeat are optional. `AddRequiredRule.missing` turns [알람 맞추기] off and names what is missing; `SameEndpoints` blocks the same place on both ends (within 50 m, as on the server); `PastTimeRule` blocks a past time and a time the chosen route can't make when leaving now, and deletes a just-made event whose computed alarm has already passed (the server accepts a past one-off event). After 10 s of saving the sheet may be closed (`AddSheetRule`); the request keeps running in the ViewModel |
| Alarm confirmation | `AlarmConfirmSheet`, `AlarmConfirm` (`AlarmConfirmText`, `AlarmConfirmView`) | Shown once after a create whose plan has a future ring time (`547:2095`): "내일 오전 8:25에 깨워 드릴게요", a prep · travel · buffer bar over wake · leave · arrive · start, the origin, route and margin, and a faster-route card from the create response. [이 시각으로 알람 맞추기] posts `alarm/confirm` with the ring time shown; closing otherwise leaves it unconfirmed |
| Own alarm time | `UserAlarmRule`, `AlarmTimeSheet`, `AlarmTimeChoice.wheelStep`, `EventRepository.setUserAlarm` / `clearUserAlarm` / `confirmAlarm` | The sheet's [맞추기] takes one of the paths of `UserAlarmRule.choose`: a preset time → `PATCH tau_override` as before; any other time → `PUT events/{id}/alarm/time` with an offset, as the nearest such time before the start; a server below 0.21.0 → refused with a line. A time at or after the start is refused in the app (`AfterStart`). [추천 시각으로 되돌리기] sends `DELETE …/alarm/time`, from the sheet or ④. `AlarmPlanDto.ringAt` (`effective_alarm_at`, else `alarm_at`) is what the phone registers and every screen shows. The wheel is 1-minute when a preset or the current alarm isn't on a 5-minute mark, and "추천" uses the server's `recommended_key` (the app's own guess was removed) |
| Change proposals | `AlarmProposal`, `AlarmProposalRule`, `ProposalCard`, `ProposalHeadsUp`, `ProposalDeadlineReceiver`, `AlarmScheduler.settleProposal`, `AlarmSchedule.proposedAlarmAtMillis` / `proposalAnswerByMillis` | `alarm_plan.alarm_proposal` becomes a card under Home's next-alarm card and ④'s alarm card with the server's reason, both probabilities and [앞당기기 · 늦추기] / [그대로 두기] (`proposal/accept`, `reject`; a 409 reloads). `PlanSyncWorker` and `RouteRefreshWorker` post a heads-up once per proposal (keyed by event and `created_at`) while the app isn't visible. `AlarmScheduler` sets an exact alarm at the server's `answer_by`; if no answer came, `ProposalDeadlineReceiver` re-registers the earlier of the two times (unless it is less than 1 minute ahead) and notifies, without calling the server, which reaches the same result on its next read |
| Alarm decision | `AlarmDecisionScreen` (rewritten), `AlarmDecisionLogic`, `LabelLayout` (`PlacedLabels`) | ④ redrawn to `545:920`: an event card, the alarm card with a "추천" or preset pill, the time and [시각 바꾸기], the own-time gap and revert, the proposal card, "왜 오전 7:40인가요?" with a prep · travel · buffer bar whose tick labels are placed from measured text widths, then four icon tiles (edit, prep items, not going, delete). The per-line measured / fixed notes and the τ line of 4.0 are no longer drawn; only the buffer note follows `buffer_source`. No confirm button and no "확인 전" state (left out after the users' feedback of 11-16) |
| Route choice | `RouteChoiceScreen` (rewritten), `RouteChoiceLogic`, `RoutePrefill` | ⑬ redrawn to a draft of 11-18: "어떻게 갈까요?" with "origin → destination · by 9:00", mode tabs and, in transit, 전체 · 버스 · 지하철 · 버스+지하철 tabs; each row has the badges, minutes with transfers, leave–arrive times for the arrive-by time and the fare only when the server's summary line has one, a walking-total / rides / waiting-total bar and the rides by line name. `RoutePrefill` fetches candidates in the background once both ends are set and fills the add sheet's route field only when the server's default is based on the same destination (`preferred_basis == same_destination`), within 10 s and only if the user hasn't picked a route meanwhile |
| Recent destinations | `RouteHistoryApi`, `RecentDestinations`, `ApiClient.routeHistory` | Opening the add sheet calls `GET routes/history?sort=recent&limit=10` and keeps the first two destinations that are places, not home, one per place (same Kakao id or within 50 m). A non-2xx answer (404 before 0.21.0), an error or no usable row keeps the two chips picked from Home's event list |
| Trip resume | `ActiveTripStore`, `TripResume`, `TripWatchdog` (`TripWatchdogReceiver`), `TripTrackingService.resume`, `LocationPermissions.backgroundGranted` | `TripTrackingService` saves the schedule it tracks and clears it on every normal stop (arrival, deadline, user stop and logout all pass `onDestroy`); a killed process leaves it behind. `TripWatchdog.resumeIfCut` restarts tracking from that copy when the app opens, from an exact alarm every 10 minutes while tracking, and after a reboot or app update, unless tracking already runs, has arrived or is past its deadline. In the background the service needs location "항상 허용"; without it the service stops quietly instead of crashing, and tracking resumes when the app opens. Home shows the rung, unfinished morning as a "진행 중" card with [기록 다시 시작] |
| Trip tab and map | `RouteSegmentsStore`, `TripTabLogic.savedRouteLabel`, `TripProgressCard` (redrawn), `RouteMapCard` | The way there's segments are kept per event and route key (without real-time arrivals, dropped after 3 days) and shown offline as "오프라인 · N분 전 정보". The Trip tab gets the faster-route card. The map joins the route's ends to the origin and destination with gray dotted walking lines. _The Trip tab is gone since `26efed3`; the stored segments now serve ④'s "가는 길" card_ |
| Sign-in and homes | `LoginLock`, `AuthViewModel` (lock state kept in `jit_login_lock` preferences), `SavedHomeLabel`, `HomeSetupErrors` | 401 `remaining_attempts` → "N번 더 틀리면 15분 동안 잠겨요"; 423 `locked_until` (or `retry_after_seconds`) → a countdown card and [로그인] off for that email, kept across restarts and cleared by a finished reset. Saved-home names are checked with the server's key (NFKC, no format characters, spaces collapsed, case ignored) before sending, and a 409 `saved_place_label_duplicate` or a 400 on `label` goes under the name field; `bulk`'s `renamed` is announced once |
| Home from current location (`09d2f47`) | `HomeSetupScreen` ("현재 위치 사용"), `HomeViewModel.useCurrentLocationForHome`, `HomeLocationFill` (`HomeLocateFailure`, `HomeLocationMessages`) | On ⑭ (also used to change the home or add another one), a button above the address search takes a fresh fix, turns it into an address with `places/reverse` and selects it as the home. Without precise location, a fix or an address, the selection is left as it was and a line under the button says why and to search instead. _Added after 4.3, in `09d2f47` (12-12; 2.2.9)_ |
| Smaller changes | `Inquiry.isReplyEmailValid`, `LearningReset` and the queues' `dropBefore`, `MeTabLogic` / `PermissionsScreen`, `WeeklyReportScreen`, `ClockText`, `ProbabilityRule.displayPercent`, `JitRetryButton`, `SheetScroll` | The inquiry email is checked like the server (254 code points, no control, format or space characters, no quoted local part). After a learning reset the trip, alarm-log and block queues drop records older than `reset_at`. Me › 알림·권한 adds background location and the battery-optimization exemption. The Report tab shows the server's summary sentence again. One clock format, "오전 8:13", everywhere. Probabilities are shown as sent (the 90% display cap of `fffab60` was lifted in `4ecf9bc`); an unknown one leaves its place empty. Retry is a gray button; a sheet's inner scroll no longer passes a leftover fling to the sheet. Most "~함 / ~음" lines moved to the 해요 style |

`HomeViewModel` grew to about 6,200 lines, and it calls `ApiClient` directly for the learning reset,
the inquiry and the route history instead of going through a repository.

**Added or changed in 4.2** (`main` `9496202`: `17816cd` and `0b3d308` of 11-19 on `front-iter4`,
with `0a15bc5` of 11-18 merged in as `8595842`; app still 0.15.1, no server change). Much of
`17816cd` carries over fixes from the `fix/iter4-he-bugs` branch, adapted to the redrawn screens.

| Area | Components | What they do |
| --- | --- | --- |
| Token refresh | `OkHttpClient.forTokenRefresh` (`AuthInterceptor.kt`), `ApiClient.tokenRefreshAuth` | `0a15bc5`: `TokenRefreshAuthenticator` sends its refresh call through a copy of the client with its own `Dispatcher` and no authenticator. On the shared client, five requests getting 401 at once took all five of OkHttp's per-host slots; one held the refresh lock while its refresh waited behind the other four, which waited for the lock, so every later request, sign-in included, hung until the app was killed (Concurrency in 2.2.7; `TokenRefreshDeadlockTest`) |
| Problem report | `Inquiry.Source` (`CONTACT`, `PROBLEM_REPORT`), `Inquiry.requestOf` / `bodyFor` / `maxFor`, `ContactSheet(source)`, `MeTabScreen` (`onSendReport`) | Team request A-7: Me › 도움 › "문제 신고" opens the same contact sheet with its own title and subtitle. `requestOf` is the one place that puts "[문제 신고] " before the message, so a report is limited to 992 characters and the whole message still fits the server's 1000. Same `POST support/inquiries` (`ProblemReportTest`, device `ProblemReportRowTest`) |
| System back | `SystemBack`, `systemBackOf`, `waitingOn` (`ui/home`), `AuthViewModel.SystemBack` (`UiState.systemBack`, `onSystemBack`), `NavState.push` / `close`, `HomeViewModel.closeScreen` | One `BackHandler` in `MainHost` and one in `AuthHost` follow a pure decision that does what the screen's ‹ does: stay while the top screen's save or a sign-in request runs, close an overlaid block form or route preview, skip ⑱ or ⑮ as "나중에", close ⑰ with its cleanup, pop, or leave it to the system on ① and on Home's root. Sign-up now returns to ① instead of closing the app. `push` ignores a second tap on the screen already on top; `close(match)` closes only the screen whose save finished, even when another opened above it meanwhile (`SystemBackTest`, `AuthSystemBackTest`, `AuthBackWiringTest`, `NavPushCloseTest`) |
| Alarm screen | `AlarmHandover`, `AlarmActivity` (`schedule` as Compose state, `silencedKeys`) | `AlarmActivity` is a single instance, so a second alarm arrives through `onNewIntent`. `AlarmHandover.of` switches only to a different alarm: not for the same one arriving again (full-screen intent and direct start, or a tapped notification), not back to one already handed over, and for the same event only if it really rang at another time (`ScheduledAlarmStore.handledKeys`). On a switch the screen redraws, the first alarm is logged `silenced` once, and the sound and the 5-minute auto-stop start again (`AlarmHandoverTest`, `AlarmHandoverWiringTest`) |
| Alarm decision | `AlarmDecisionRules` (`PlanLoadError`, `forEvent`, `messageFor`, `planLoadReasonOf`), `HomeViewModel.planError` / `editLoadingId` / `deletingEventId` / `retryPlan`, `AlarmDecisionScreen`, `TripProgressCard.stageHint` | A failed plan load becomes a card with [다시 시도] instead of a spinner that never ended, with "인터넷 연결을 확인하고 다시 시도해 주세요" for a network failure; ④ draws only its own event's plan and error. The edit and delete tiles read "불러오는 중…" / "삭제하는 중…" and ignore a second tap; a failed delete is a snackbar. ④'s clock redraws every 30 s, and the trip card says when location permission is missing instead of promising to record (`AlarmDecisionRulesTest`, `StageHintPermissionTest`) |
| On-time probability | `AlarmTimeChoice.shownProbability`, `AlarmPlanDto.toConfidence`, `AlarmTimeSheet(currentProbability)` | `0b3d308`: the sheet shows only values the server sent, the current alarm's (`ringProbability`), a quick pick's, or 0 at or after the start, and otherwise no result line; `AlarmTimeChoice.estimate`, which read the distribution, is deleted. ④'s `toConfidence` now uses `ringProbability` too (`effective_on_time_probability` when `effective_alarm_at` is set), so Home, ④ and the sheet agree (`AlarmTimeChoiceTest`, `LateAlarmProbabilityTest`, `ConfidenceCopyTest`) |
| Add sheet, homes and lists | `AddEndpoints` (`sameEndpoint`, `sameDestination`, `sameOrigin`, `candidatesApply`, `homeMoved`, `afterHomeMoved`, `routeCacheStaleAfterHomeMove`), `HomeViewModel.reconcileDraftsWithHome`, `savedHomesSyncApplies`, `keepSelections` and `CalendarImportState.waitingForPlaces` / `importError`, `RoutineEditorState.acceptsBlocksFor` | Picking the same destination or origin again keeps the chosen route (the same Kakao id when both have one, else the same coordinates). Route-candidate responses carry a generation, and a late one doesn't refill a list that was cleared. When the account's home moves, an unsaved add draft follows it: a [집] destination points at the new home, a route from or to the old home is dropped, and a saved-home origin that is now the default home becomes a home origin (with prep) or loses its link (without prep); candidates built from the old home are dropped. A current-location result is applied only to the form that asked for it. A saved-home list fetched before this phone changed its homes is ignored. Calendar import keeps the user's unchecked events across reloads and waits for the places of the checked ones; a block list that arrives after another block screen opened is dropped (`AddEndpointsTest`, `SavedHomesSyncRaceTest`, `CalendarImportKeepTest`, `RoutineBlockTest`) |
| Text and layout | `TextLimit` (`codePointLength`, `takeCodePoints`), `TextWidth` (`rememberTextWidth`), `AuthFieldRules` (`emailFormatErrorVisible`), `PasswordCheckResponse.extraReason`, `PasswordChangeState.sameAsCurrent`, `ServerVersion.BEHIND_USER_LINE`, `TripTabLogic.savedRouteLabel` / `savedRouteBody` | The social sign-up nickname and saved-home names are cut by code points like the server, so an emoji isn't split. Home's start-time column and the Trip tab's stop times are at least as wide as the widest value at the current font scale, so "오전 11:00" isn't cut. The email-format line also shows for a filled-in value the user hasn't touched; sign-up and password change name a common password and a new password equal to the current one. Home's server-behind note is a user sentence, with the versions only in the log. The offline way there reads "네트워크가 없어 받아 둔 경로를 보여 줘요" with the time it was received. More "~함 / ~음" lines in the 해요 style (`ReportMapping`, `RoutineBlock.DropCost`, `RouteProgress`, the morning and intro screens) (`TextLimitTest`, `AuthReasonLinesTest`, `SavedRouteTest`) |
| Activity and build | `MainActivity.onSaveInstanceState`, `build.gradle.kts` (`releaseSigning`), `scripts/coverage_summary.py` | When the system re-creates `MainActivity`, it reopens only a screen a notification asked for that hasn't been opened yet, instead of the original intent's morning record, ④, report week or welcome line. A release build is signed when `local.properties` has all four `release*` values and the key file exists, and stays unsigned otherwise (team request A-5). The coverage summary counts `reminder` as Platform |

`HomeViewModel` is 6,284 lines at `9496202` (6,179 at `16b232e`).

#### 2.2.2 Server components

| Django app | Responsibility |
| --- | --- |
| `accounts` | User (email login, terms consent), Profile (home, prep time, default τ), sign-up, live password check, JWT; since 3.0 Kakao and Google sign-in (`SocialAccount`, `social.py`), logout with refresh-token revocation (`tokens.py`), password reset and change and optional email verification (`views_password.py`, `codes.py`, `EmailCode`), and saved homes (`saved_places.py`, `SavedPlace`); since 4.0 (back-iter4) the login lock (`login_lock.py`, `LoginAttempt`, also on the admin login form), the guide-seen fields on the profile, the learning-reset endpoint (`views_learning.py`) and the saved-home name rule (`label_key`); on `main` since `09d2f47` (12-12; not deployed, 2.2.9) account deletion (`views_delete.py`, `AccountDeleteView`) |
| `events` | Event, Place, EventTag, weekly recurrence (`EventRecurrence`, `recurrence.py`), calendar import, alarm switch, the first-alarm-of-the-day rule and its same-day reset; home as destination; place search (addresses first, then place names), static maps, route candidates grouped by mode, live route, risk options; since 3.0 edits recomputed by what changed (`edits.py`), "not attended" (`EventSkipView`), the default route from past choices (`route_preference.py`), user event types (`tags.py`), reroutes (`EventRerouteView`) and retry-safe creation; since 4.0 (back-iter4) "this / following" edits and deletes of a weekly series (`recurrence.split_following`, `delete_following`, with row locks over the whole series), and the route history (`route_history.py`, `RouteHistoryView`); on `back-iter4` (0.22.0, not deployed) the default route from the last trip from the same origin (`route_preference.last_trip_route`) and `arrive_by` on route candidates (`RouteCandidateView`) |
| `planning` | AlarmPlan and the alarm computation (`compute_and_store`), distributions, estimators, risk options, plan history (PlanRevision); since 3.0 the safety buffer from lateness (`buffers.py`, BufferAdjustment), prep samples from GPS departures (`prep_observations.py`), recomputes without a route lookup (`refresh.py`), the in-transit lateness check (`live_switch.py`) and `manage.py exclude_prep_mornings`; since 4.0 (back-iter4) alarm control — the user's own time, confirmation and change proposals (`alarm_control.py`, its views and URLs under `events/{id}/alarm/`) — and the learning reset (`learning_reset.py`); since 4.1 (`82e044e`) the quick-pick options carry a probability when only one of prep and travel has a spread (`risk_options.py`); on `back-iter4` (0.22.0, not deployed) one on-time probability formula for the plan, the options, the wheel table, an own time and proposals (`on_time.py`), and the prep minutes of the time that rings (`alarm_control.present`) |
| `routing` | Kakao client, Seoul real-time arrivals, RouteCorrection; since 3.0 time-of-day factors, walking speed (`UserTravelProfile`) and the bike-road share of cycling routes; on `back-iter4` (0.22.0, not deployed) times for an arrival target (`timing.py`) and the "지하철만 이용" (subway only) badge (`clients.py`) |
| `routines` | Routine blocks, per-event selection, block observations; since 4.0 (back-iter4) block records made before a learning reset are ignored |
| `observations` | Departure and arrival observations; alarm log (ring, snooze, dismiss, silence, switch changes); since 3.0 manual arrivals and reroutes (`TripReroute`); since 4.0 (back-iter4) uploads recorded before a learning reset are accepted but not stored (`ignored`) |
| `prediction` | Learning from observations (`manage.py train_models`, daily on GitHub Actions), ModelArtifact; since 4.0 (back-iter4) a last step that redoes the reset for users who reset during the run |
| `reports` | Weekly report and calibration, derived from observations; weekly summary (LLM or template), LLM call records; since 3.0 the `wake` and `buffer` blocks and a 15 s limit on the whole LLM call; since 4.0 (back-iter4) sentences in the 해요 style and an LLM sentence check for it (`PROMPT_VERSION` 4); on `back-iter4` (0.22.0, not deployed) the AI summary for thin and unfinished weeks (`PROMPT_VERSION` 5) and one record count for the summary and the verdict |
| `support` (4.0, back-iter4) | In-app inquiries (`Inquiry`), their checks, the team mail sent after commit (`notify.py`) and the admin screen for answering them |
| `common` | Error format, service-area checks, API request log middleware, log retention (`manage.py purge_logs`); since 4.0 (back-iter4) the 해요-style generic error messages, a separate cache for throttle records, and the purge of stale login attempts |

Every view is scoped to the requesting user. Boxes below are modules; their members are the
view classes or the main functions.

```mermaid
classDiagram
  class accounts_views {
    <<views>>
    RegisterView
    LoginView
    PasswordCheckView
    MeView
    ProfileView
    LearningResetView
    AccountDeleteView
  }
  class events_views {
    <<views>>
    EventListCreateView
    EventDetailView
    EventRecomputeView
    EventRiskOptionsView
    EventCalendarImportView
    EventTagListView
    PlaceSearchView
    PlaceStaticMapView
    PlaceReverseView
    RouteCandidateView
    RouteHistoryView
    RouteLiveView
  }
  class planning_views {
    <<views>>
    AlarmTimeView
    AlarmConfirmView
    AlarmProposalView
  }
  class support_views {
    <<views>>
    InquiryCreateView
  }
  class planning_alarm_control {
    <<module>>
    +after_compute(event, plan, before)
    +effective_alarm_at(plan, start_at)
    +preset_chosen(event)
    +clear_user_choices(event_ids)
    +present(plan)
  }
  class planning_learning_reset {
    <<module>>
    +reset_learning(user)
    +redo_after_nightly(run_started)
    +drop_nightly_proposals(run_started)
  }
  class accounts_login_lock {
    <<module>>
    +begin(email)
    +succeed(email)
    +clear(email)
  }
  class events_route_history {
    <<module>>
    +history(user, sort, limit)
  }
  class planning_on_time {
    <<module>>
    +precise_of(total, minutes)
    +whole(precise)
    +stored(precise, whole)
    +table(total)
  }
  class routing_timing {
    <<module>>
    +with_times(candidate, arrive_by)
  }
  class support_notify {
    <<module>>
  }
  class routines_views {
    <<views>>
    RoutineBlockListCreateView
    RoutineBlockDetailView
    EventBlockSelectionView
    BlockObservationBatchView
  }
  class observations_views {
    <<views>>
    ObservationBatchView
    ObservationListView
    AlarmLogBatchView
  }
  class reports_views {
    <<views>>
    WeeklyReportView
    CalibrationView
  }
  class events_alarms {
    <<module>>
    +alarm_states(user)
    +reset_alarm_overrides(event)
  }
  class planning_risk_options {
    <<module>>
    +build_risk_options(event)
  }
  class planning_history {
    <<module>>
    +record_revision()
    +decision_revisions(event_ids)
  }
  class events_recurrence {
    <<module>>
    +attach(event, weekdays)
    +expand(rule_id)
    +expand_for_user(user)
    +delete_occurrence(event)
    +split_following(event)
    +delete_following(event)
  }
  class reports_summary {
    <<module>>
    +summary_for(user, report)
    +build_facts()
    +check_text()
    +render_template()
  }
  class reports_llm {
    <<module>>
    +configured()
    +chat()
  }
  class ApiRequestLogMiddleware {
    <<middleware>>
  }
  class planning_services {
    <<module>>
    +compute_and_store(event)
    +recompute_for_user(user)
  }
  class planning_estimators {
    <<module>>
    +estimate_prep()
    +estimate_travel()
    +compute_alarm_math()
  }
  class planning_distributions {
    <<module>>
    Normal
    Empirical
    Mixture
    +convolve()
    +blend()
  }
  class routing_clients {
    <<module>>
    +route_candidates()
    +resolve_route()
    +best_route()
    +search_places()
    +static_map()
    +coord_to_address()
  }
  class routing_realtime {
    <<module>>
    +enrich_candidates()
    +subway_arrivals()
    +bus_arrivals()
  }
  class reports_services {
    <<module>>
    +weekly()
    +calibration()
    +lateness_causes()
  }
  class prediction_learning {
    <<module>>
    +update_route_corrections()
    +build_artifact()
    +save_artifact()
  }
  class train_models {
    <<command>>
  }
  accounts_views --> planning_services : home or prep change recomputes up to 50 events
  events_views --> planning_services : create, patch, recompute, import
  routines_views --> planning_services : PUT event blocks
  events_views --> events_alarms : alarm_on, is_first_alarm
  events_views --> routing_clients : search, static map, reverse, candidates, live route
  planning_services --> routing_clients : resolve_route or best_route
  planning_services --> planning_estimators
  planning_estimators --> planning_distributions
  routing_clients --> routing_realtime : real-time arrivals on candidates
  reports_views --> reports_services
  reports_views --> reports_summary : summary on top of the figures
  reports_summary --> reports_llm : only when configured and under the limits
  events_views --> planning_risk_options : GET risk-options
  events_views --> events_alarms : reset on manual creation
  planning_risk_options --> planning_estimators
  planning_services --> planning_history : every computation
  train_models --> prediction_learning
  prediction_learning --> planning_history : plan in force at the first ring
  events_views --> events_recurrence : create, list, delete
  events_recurrence --> planning_services : first plan of a new occurrence
  planning_views --> planning_alarm_control : own time, confirm, accept or reject
  planning_services --> planning_alarm_control : after every computation
  events_views --> planning_alarm_control : tau choice clears the own time
  events_views --> events_route_history : GET routes/history
  accounts_views --> accounts_login_lock : POST auth/token
  accounts_views --> planning_learning_reset : POST auth/me/learning/reset
  planning_learning_reset --> planning_services : remix without Kakao, through refresh.py
  train_models --> planning_learning_reset : users who reset during the run
  accounts_views --> accounts_login_lock : POST auth/me/delete drops the login failures
  support_views --> support_notify : mail after commit
  planning_estimators --> planning_on_time : plan probability
  planning_risk_options --> planning_on_time : options, wheel table
  planning_alarm_control --> planning_on_time : own time, proposals
  events_views --> routing_timing : arrive_by on candidates
```

The boxes added in 4.0 (`planning_views`, `support_views` and the five modules after them) came with
server 0.21.0 (built on `back-iter4`, deployed on 11-16). `planning_on_time` and `routing_timing`
(4.3) are server 0.22.0 on `back-iter4` (`0a66637`), not merged into `main` or deployed; the
merge and deployment are planned after UAT cycle 2 (11-23).
`AccountDeleteView` (`accounts/views_delete.py`) is on `main` since `09d2f47` (12-12) and on
the shared server since later on 12-13 (2.2.9). It revokes the user's refresh tokens (`tokens.revoke_all`),
deletes the user and clears the email's login failures (`login_lock.clear`) in one transaction.

`ApiRequestLogMiddleware` wraps every `/api/` request rather than any one view, so it has
no edge above. It writes one `ApiRequestLog` row after the view returns, and a failure to
write never changes the response.

#### 2.2.3 Data flow

1. The app creates or edits an event. The server stores it and runs `compute_and_store`:
   route from Kakao → prep and travel distributions → τ-quantile → `AlarmPlan`, returned
   with the event. Each computation also appends a `PlanRevision` when the decision or its
   raw inputs changed. Listing events never triggers a computation (Kakao quota), except
   the first plan of a weekly occurrence that has just entered the 7-day window. A
   manually created event resets that day's other switches to automatic in the same
   transaction; calendar import doesn't. A recompute (the 15-minute refresh or "다시
   계산") whose route lookup fails keeps the last good plan instead of clearing it; any
   change to the event's inputs still clears it (2.1).
2. The app caches the response in Room and registers with `setAlarmClock` only the alarms
   the server marks on (`alarm_on`) for the next 7 days, up to 20.
3. Flipping an alarm switch on Home sends `alarm_enabled`. The server re-decides which
   alarm comes first that day; the app reloads the list and re-registers. The server logs
   the switch change as an `AlarmLog` row.
4. ⑤ reads `GET events/{id}/risk-options`, computed from the latest revision's raw route
   minutes without calling Kakao again. Choosing an option `PATCH`es `tau_override`, which
   recomputes the plan; the app re-registers the alarm.
5. Ringing, snoozing, dismissing and auto-silencing are written to `AlarmLogQueue` on the
   phone as they happen, then uploaded.
6. Dismissing the alarm starts the morning session (one tap per block) and trip tracking:
   30 s low-power fixes while at home, 10 s high-accuracy fixes in transit.
7. While moving, the position stays on the phone. Until `3ad4929` (11-28) the app posted it
   to `routes/live` every minute and drew the fastest route for the chosen mode from there
   (the server answered without storing either); since then it calls `routes/live` no more,
   and ④ shows the stored route and its stops. The first valid fix within 100 m of the
   destination is the arrival, decided on the phone; it stays on screen after tracking ends.
8. Departure, arrival (with `entered_at`), block durations and alarm logs are queued on
   disk and uploaded in batches.
9. Block observations feed the next computation directly. Route corrections update when
   `train_models` runs, every day at 23:17 KST on GitHub Actions; existing events pick them
   up at their next recompute.
10. ⑧ asks `GET reports/weekly`. The server computes the figures from observations at
    request time, then adds the summary: a stored LLM sentence for the same figures, a new
    LLM call if allowed, or the template. ⑨ uses the same response.

Added in 4.0 (server 0.21.0; the app calls step 13 but not 12):

11. Every computation in step 1, the 15-minute refresh and the nightly recompute ends in
    `alarm_control.after_compute`, which keeps a time the user set, re-prices it, and decides
    whether a move of the recommended time is applied at once or asked about (section 2.2.6).
    Event responses carry the recommended time (`alarm_at`), the time that rings
    (`effective_alarm_at`), the confirmation state and any open proposal. The app is meant to
    register `effective_alarm_at`; the app on `main` still registers `alarm_at`. _Since 4.1 the
    app registers `effective_alarm_at` (else `alarm_at`, `AlarmPlanDto.ringAt`) and calls step 12
    (2.2.1, 2.2.5)_
12. The user's answers go to `events/{id}/alarm/…` (own time, back to recommended, confirm,
    accept, reject). None of them calls Kakao.
13. A learning reset deletes the user's records and learned values in one transaction and
    remixes the next 200 events from the stored raw route minutes, without Kakao. Uploads still
    queued on the phone with an older timestamp are accepted and dropped.

#### 2.2.4 Data model

```mermaid
erDiagram
  User ||--|| Profile : has
  User ||--o{ Event : owns
  Place |o--o{ Event : "destination of"
  EventTag |o--o{ Event : "sets tau of"
  Event ||--o| AlarmPlan : "computed into"
  User ||--o{ RoutineBlock : defines
  RoutineBlock |o--o{ RoutineBlock : "precondition of"
  Event ||--o{ EventBlockSelection : uses
  RoutineBlock ||--o{ EventBlockSelection : "chosen in"
  RoutineBlock ||--o{ BlockObservation : "timed by"
  Event |o--o{ BlockObservation : "morning of"
  Event ||--o{ TripObservation : "depart or arrive"
  User |o--o{ ModelArtifact : "personal (none = global)"
  Event ||--o{ PlanRevision : "history of its plan"
  User ||--o{ EventRecurrence : repeats
  EventRecurrence |o--o{ Event : "occurrence of"
  Event |o--o{ AlarmLog : "rang, snoozed, switched"
  User ||--o{ WeeklySummary : "one per week"
  User ||--o{ LlmCall : "counts toward limits"
  User |o--o{ ApiRequestLog : "made (none = anonymous)"
  User ||--o{ BufferAdjustment : "buffer changes"
  User ||--o{ SocialAccount : "signs in with"
  User ||--o{ SavedPlace : "other homes"
  SavedPlace |o--o{ Event : "origin of"
  User ||--o{ EmailCode : "reset or verify"
  User ||--o| UserTravelProfile : "walking speed"
  User |o--o{ EventTag : "own types (none = built-in)"
  Event ||--o{ TripReroute : "switched in transit"
  EventRecurrence |o--o{ EventRecurrence : "split from (4.0)"
  User ||--o{ Inquiry : "asks (4.0)"

  User {
    bigint id PK
    string email UK
    string password "hash"
    string nickname
    datetime terms_agreed_at
    datetime email_verified_at "optional (3.0)"
    string registration_app_version "telemetry (Iteration 5)"
    bool is_active
    datetime date_joined
  }
  Profile {
    bigint id PK
    bigint user_id FK "one per user"
    float home_lat "pair with home_lng"
    float home_lng
    string home_label
    float default_tau "0.90"
    int onboarding_prep_min
    datetime shadow_started_at
    string timezone
    datetime intro_seen_at "first-run intro seen (4.0)"
    datetime coachmark_seen_at "Home coachmark seen (4.0)"
    datetime learning_reset_at "last learning reset (4.0)"
  }
  Place {
    bigint id PK
    string name
    float lat
    float lng
    string address
    string kakao_place_id UK "null for plain addresses"
    datetime created_at
  }
  EventTag {
    bigint id PK
    bigint user_id FK "null = built-in (3.0)"
    string key UK
    string label
    float default_tau
    string penalty_shape
    int order
  }
  Event {
    bigint id PK
    bigint user_id FK
    bigint place_id FK
    bigint tag_id FK
    string source
    string external_id "calendar id"
    string title
    datetime start_at
    bool alarm_enabled "null = first-alarm rule"
    float tau_override
    string route_key
    bool destination_is_home "resolved from the profile"
    bigint recurrence_id FK "null = single event"
    date recurrence_date "original slot"
    float origin_lat "null = home"
    float origin_lng
    string origin_label
    bigint origin_place_id FK "saved home (3.0)"
    bool include_prep "null = by origin (3.0)"
    datetime skipped_at "not attended (3.0)"
    datetime prep_learning_excluded_at "(3.0)"
    string client_request_id "retry-safe create (3.0)"
    string creation_app_version "telemetry (Iteration 5)"
    datetime trip_closed_at "closed without arrival (Iteration 5)"
    datetime created_at
    datetime updated_at
  }
  AlarmPlan {
    bigint id PK
    bigint user_id FK
    bigint event_id FK "one per event"
    string status "ok no_home no_place route_failed"
    datetime alarm_at
    datetime depart_by
    datetime last_depart_at "late alarm (Iteration 5)"
    datetime arrive_at
    int prep_minutes
    int travel_minutes
    int buffer_minutes
    float tau_used
    int on_time_probability "null = learning"
    float on_time_probability_precise "one decimal (4.3, back-iter4)"
    string confidence_basis
    string prep_source
    json prep_breakdown
    float total_quantile_minutes
    string travel_mode
    string travel_source
    int travel_sample_count "trips behind the correction"
    string route_summary
    string route_key
    string route_detail
    json route_path
    int route_distance_m
    string alt_route_key
    string alt_route_label
    int alt_faster_minutes
    json alt_route_path
    datetime computed_at
    datetime user_alarm_at "own time (4.0)"
    string user_alarm_reason "picked or kept (4.0)"
    int user_alarm_probability "(4.0)"
    float user_alarm_probability_precise "(4.3, back-iter4)"
    datetime user_alarm_start_at "event start when set (4.0)"
    datetime confirmed_alarm_at "time confirmed (4.0)"
    datetime confirmed_at "(4.0)"
    datetime held_alarm_at "kept while asking (4.0)"
    string proposal_kind "recommended_moved or user_low_probability (4.0)"
    datetime proposed_alarm_at "(4.0)"
    datetime proposed_at "(4.0)"
    string proposal_reason "(4.0)"
    string proposal_reason_text "(4.0)"
    int proposal_keep_probability "(4.0)"
    int proposal_change_probability "(4.0)"
    float proposal_keep_probability_precise "(4.3, back-iter4)"
    float proposal_change_probability_precise "(4.3, back-iter4)"
    datetime rejected_alarm_at "not asked again (4.0)"
  }
  RoutineBlock {
    bigint id PK
    bigint user_id FK
    bigint precondition_id FK
    string name
    int default_min_minutes
    int default_max_minutes
    string drop_cost
    bool parallelizable
    bool included_by_default
    json weekdays "0 = Monday (Iteration 5)"
    int order
    datetime created_at
    datetime updated_at
  }
  EventBlockSelection {
    bigint id PK
    bigint event_id FK
    bigint block_id FK
    bool checked
    datetime updated_at
  }
  BlockObservation {
    bigint id PK
    bigint user_id FK
    bigint block_id FK
    bigint event_id FK
    date observed_on
    float duration_minutes
    float slack_minutes "slack at block start"
    bool was_parallel
    string client_uuid
    datetime client_recorded_at
    datetime server_received_at
  }
  TripObservation {
    bigint id PK
    bigint user_id FK
    bigint event_id FK
    string kind "depart or arrive"
    string detector "gps or manual"
    datetime observed_at
    float lat "always null since Iteration 5"
    float lng
    float accuracy_m
    float distance_m
    int dwell_seconds "0 since 2.0"
    datetime entered_at "radius entered"
    string client_uuid
    string app_version "uploading app (Iteration 5)"
    datetime created_at
  }
  PlanRevision {
    bigint id PK
    bigint user_id FK
    bigint event_id FK
    datetime computed_at
    string trigger "create update recompute import profile blocks"
    string status
    datetime alarm_at
    datetime depart_by
    datetime arrive_at
    int prep_minutes
    int travel_minutes
    int buffer_minutes
    float tau_used
    int on_time_probability
    string travel_source
    int travel_sample_count
    string route_key
    string requested_route_key
    int route_minutes_raw "Kakao minutes before correction"
    int walk_minutes_raw "walking part (3.0)"
    datetime event_start_at
  }
  AlarmLog {
    bigint id PK
    bigint user_id FK
    bigint event_id FK "null once deleted"
    string kind "scheduled fired snoozed dismissed silenced late_fired enabled disabled auto"
    datetime occurred_at
    datetime alarm_at
    int snooze_minutes
    string source "app or server"
    string client_uuid
    string app_version "uploading app (Iteration 5)"
    datetime created_at
  }
  WeeklySummary {
    bigint id PK
    bigint user_id FK
    date week_start
    string facts_hash
    json facts "figures sent"
    text text
    string model
    datetime updated_at
  }
  LlmCall {
    bigint id PK
    bigint user_id FK
    date day
    date week_start
    string outcome "pending ok invalid or a failure"
    string model
    string facts_hash
    int duration_ms
    datetime created_at
  }
  ApiRequestLog {
    bigint id PK
    bigint user_id FK
    datetime created_at
    string method
    string route "URL pattern"
    bigint object_id
    int status_code
    int duration_ms
    string app_version
    json query "secrets and coordinates removed"
    json request_body
    json response_body
    string error_code
  }
  EventRecurrence {
    bigint id PK
    bigint user_id FK
    datetime start_at
    string timezone
    json weekdays "0 = Monday"
    json template "title, origin, route, tau"
    bigint place_id FK
    bigint tag_id FK
    json excluded_dates "deleted occurrences"
    date until "last day, null = no end (4.0)"
    bigint split_from_id "rule it was split from, no DB constraint (4.0)"
    int alarm_lead_minutes "own alarm lead for following occurrences (Iteration 5)"
    date alarm_lead_from "(Iteration 5)"
  }
  RouteCorrection {
    bigint id PK
    string route_signature "empty = global"
    string mode
    int hour_bucket "-1 = all hours"
    string weekday_type
    float factor
    float sd_minutes
    int sample_count
    datetime updated_at
  }
  ModelArtifact {
    bigint id PK
    bigint user_id FK "null = global"
    string version
    json payload
    int sample_count
    bool is_active
    datetime created_at
  }
  BufferAdjustment {
    bigint id PK
    bigint user_id FK
    int previous_minutes
    int minutes "the latest row is the buffer"
    string reason "late_more or unused"
    int sample_count
    int late_count
    float expected_late "sum of 1 - on-time probability"
    float mean_slack_minutes
    float tightest_slack_minutes
    float median_late_minutes
    datetime created_at
  }
  SocialAccount {
    bigint id PK
    bigint user_id FK
    string provider "kakao or google"
    string subject "provider's user id"
    string email
    datetime created_at
    datetime last_login_at
  }
  SavedPlace {
    bigint id PK
    bigint user_id FK
    string client_uuid
    string label
    string name
    string address
    float lat
    float lng
    datetime created_at
  }
  EmailCode {
    bigint id PK
    bigint user_id FK
    string purpose "reset or verify"
    string code_hash
    datetime expires_at
    int attempts
    datetime used_at
    datetime created_at
  }
  UserTravelProfile {
    bigint id PK
    bigint user_id FK "one per user"
    float walk_ratio "actual / Kakao walking"
    int walk_samples
    datetime updated_at
  }
  TripReroute {
    bigint id PK
    bigint user_id FK
    bigint event_id FK
    string from_route_key
    string to_route_key
    string reason
    float route_minutes_raw
    float walk_minutes_raw
    string travel_mode
    datetime rerouted_at
  }
  LoginAttempt {
    bigint id PK
    string email UK "normalized; not a user FK (4.0)"
    int failures "in a row"
    datetime locked_until
    datetime last_attempt_at
  }
  Inquiry {
    bigint id PK
    bigint user_id FK
    text message "10-1000 characters"
    string reply_email
    string app_version
    string device
    string status "open answered closed"
    text note "team note"
    datetime created_at
    datetime handled_at
  }
```

`User` also owns `AlarmPlan`, `BlockObservation`, `TripObservation`, `PlanRevision` and
`AlarmLog` rows directly (`user_id`), so every query can be scoped to the requesting user;
those edges are left out of the diagram. `RouteCorrection` has no owner: corrections are
per route and shared. The five tables added in 2.0, `EventRecurrence` (2.1) and the new
columns are all new tables or columns with a database default, so older rows and older app
versions keep working (N37). The same holds for 3.0: `BufferAdjustment`, `SocialAccount`,
`SavedPlace`, `EmailCode`, `UserTravelProfile`, `TripReroute`, SimpleJWT's two
`token_blacklist` tables (outstanding and revoked refresh tokens; not in the diagram) and the
new columns. Time-of-day factors need no table: they are global `RouteCorrection` rows with
`hour_bucket` 6, 9, 17 or 20.

4.0 (server 0.21.0, deployed on 11-16) adds two tables, `LoginAttempt` and `Inquiry`, and only
nullable or defaulted columns, in the migrations `accounts 0008_login_attempt_and_guide_seen`,
`accounts 0009_profile_learning_reset_at`, `events 0015_recurrence_until`,
`events 0016_recurrence_split_from`, `planning 0014_alarm_control` and `support 0001_initial`.
Every new column is nullable or has a database default (`db_default`, 9 of the 20 new columns on
existing tables, among them the four text columns of `planning 0014`), so the 0.20.0
code could keep writing to the same database while the migration was applied. The saved-home name rule needs no
migration: it is checked in code, and names that already repeat stay as they are.

4.3 (server 0.22.0 on `back-iter4`, not merged or deployed) adds one migration,
`planning 0015_alarm_probability_precise`: four nullable `FloatField`s on `AlarmPlan`
(`on_time_probability_precise`, `user_alarm_probability_precise`,
`proposal_keep_probability_precise`, `proposal_change_probability_precise`), the same probabilities
with one decimal (0.1–99.9; 0.0 at or after the start) beside the integer columns, which stay
integers (`planning/models.py:98, 257, 284, 287`). Rows written by 0.21.0 have them empty until their
next recompute. A decimal is used only when it rounds to the integer column beside it
(`on_time.stored`), because a 0.21.0 server on the same database rewrites only the integers;
otherwise the integer is used, a stored 100 read as 99.9 / 99.

Iteration 5 (server 0.23.0) adds no table. Its columns, marked
"(Iteration 5)" in the diagram, are all nullable or have a database default. `observations 0008`
also erases every stored observation coordinate and has no reverse operation. The migrations are
listed in 2.2.9.

**Rules beyond the columns**

| Table | Constraints and rules |
| --- | --- |
| Profile | Home coordinates both set or both empty, inside Korea (validated on save); τ 0.5–0.999. A new home or prep time recomputes up to 50 future events |
| Place | Shared across users; latitude and longitude in range; `kakao_place_id` unique when set |
| EventTag | `key` unique; τ 0.5–0.999. class 0.90 · exam 0.99 · presentation 0.98 · train/flight 0.99 · part-time 0.95 · meetup 0.85 |
| Event | (user, external_id) unique when imported from a calendar; τ override empty or 0.5–0.999; origin coordinates both or neither; index (user, start_at). τ = override → tag → profile. Only the chosen route key is stored, never its minutes. `alarm_on` and `is_first_alarm` are computed per response, not stored. `destination_is_home` requires an empty `place`; home is read from the profile at each computation, so no copy of it is stored. Origin and destination must be at least 50 m apart, both inside Korea. `lateness_sensitivity` (high ≥ 0.95, normal ≥ 0.85, else low) is derived from τ per response. `recurrence` and `recurrence_date` both set or both empty; (recurrence, recurrence_date) unique, so an occurrence is never created twice |
| EventRecurrence | Keeps the time zone of the profile when created. Occurrences are created from today 00:00 to 7 days later, under a row lock on the rule; existing ones are never recreated or recomputed, and filling them in doesn't reset manual switches. `PATCH` and `DELETE` act on one occurrence; a deleted date goes into `excluded_dates`. Past occurrences stay for the report but leave the list. Since 4.0 (back-iter4) `scope: "following"` ends the old rule the day before (`until`) and starts a new one from this occurrence (or edits the rule in place when this is its first occurrence) with its current values plus the edit, overwriting later occurrences that had been edited one by one and clearing their own alarm times; per-day marks ("not attended", the alarm switch) stay on their day. Past occurrences never change, and the whole series is locked in id order so two edits queue |
| AlarmPlan | One per event. Status `ok` requires the times and minutes; index (user, alarm_at) |
| RoutineBlock | (user, name) unique; min ≤ max ≤ 480; a block can't be its own precondition, and precondition cycles are rejected |
| EventBlockSelection | (event, block) unique |
| BlockObservation | (user, client_uuid) unique, so resends add no rows; duration 0–480 |
| TripObservation | (user, client_uuid) unique; accuracy and distance ≥ 0. One fix per decision, no trace. Since 2.0 an arrival has `entered_at == observed_at` and `dwell_seconds == 0`; `dwell_confirmed` stays only to read older 2-minute rows |
| PlanRevision | Appended by `compute_and_store` when the decision fields, the requested route key, the raw route minutes or the sample count changed; index (event, computed_at). Risk options read the latest revision's raw minutes and refuse when it no longer matches the plan. Since 2.1 travel learning reads the revision in force at the first ring (or else the first departure) and learns from its raw minutes. The report doesn't read it yet |
| AlarmLog | (user, client_uuid) unique, so resends add no rows; index (user, occurred_at) and (event, kind). Travel learning uses the first `fired` row to pick the plan in force (2.1). The event is set to null when it is deleted, and a deleted event in a batch doesn't reject the rest |
| WeeklySummary | (user, week_start) unique. Stores only the LLM's sentence and the figures it was given; the report's figures are always recomputed |
| LlmCall | One row per call, written as `pending` before calling and updated with the outcome; indexes (day) and (user, day). The daily limits count these rows. Kept 90 days |
| ApiRequestLog | One row per `/api/` request that matched a URL pattern; anonymous requests at most 2,000 a day per process. Passwords, tokens and coordinates are removed, `routes/live` responses aren't kept. Kept 30 days |
| RouteCorrection | (route_signature, mode, hour_bucket, weekday_type) unique; factor 0.25–4.0; sd ≥ 0. Written by `train_models`; a full run deletes learned rows (`sample_count` > 0) it no longer produces and keeps hand-made ones (`sample_count` 0). Training and lookup read hour and weekday in the same local time (Asia/Seoul), so a UTC and a KST timestamp of the same moment pick the same row |
| ModelArtifact | (user, version) unique; at most one active artifact per user and one active global artifact. Written by `train_models`; no endpoint serves it yet |
| BufferAdjustment (3.0) | A row only when the buffer changes; with no row the buffer is the default (5 minutes since 11/02, 10 before). Stores the figures it decided on, so the reason stays readable after the rule changes; index (user, created_at). Written by `train_models` |
| SocialAccount (3.0) | (provider, subject) unique and (user, provider) unique. An email already used by another sign-in method is never merged automatically (409) |
| SavedPlace (3.0) | (user, client_uuid) unique; at most 5 per user; each more than 50 m from the others and from the default home, which stays in the profile. Deleting one keeps the coordinates of events that left from it (`origin_place` set to null) |
| EmailCode (3.0) | Six digits stored only as a salted hash; valid 10 minutes; 5 wrong tries void it; a new request voids the old one; index (user, purpose) |
| UserTravelProfile (3.0) | One per user. Learned only from walking events; applied as 1 + w × (ratio − 1) with w = n / (n + 5), clipped to 0.7–1.5, to walking routes and to the walking legs of transit |
| TripReroute (3.0) | One row per switch the user accepted; index (event, rerouted_at). The event's chosen route and alarm stay. A switch after the GPS departure takes that trip out of travel learning (the decision-time minutes belong to the old route); switches made only before leaving are learned against the last new route's raw minutes |
| LoginAttempt (4.0, back-iter4) | One row per normalized email (trimmed, lowercased; longer than 254 characters → `sha256:<hex>`), unique; no user FK, so unknown emails are counted the same way. Five failures in a row lock it for 15 minutes (`LOGIN_MAX_FAILURES`, `LOGIN_LOCK_SECONDS`); a success, a finished password reset or deleting the row in admin clears it; 15 minutes without a try forgets the count. Kept in the database, not the cache, because the production cache is cleared on restart. Rows neither locked nor tried in the last 15 minutes are purged daily with the logs |
| Inquiry (4.0, back-iter4) | Message 10–1000 code points after trimming; reply email up to 254 characters, dot-atom local part, no control or invisible characters; app version and device are cut to 32 and 120 characters rather than refused. Status `open` → `answered` or `closed` in admin only, which also sets `handled_at`. Index (user, created_at). Deleted with the user |

_3.0 changes to existing tables:_ `Event.include_prep` (null = prep only when leaving from
home or a saved home) and `Event.skipped_at` ("not attended"; plans and observations are kept,
and readers leave the event out). `Event.origin_place` marks a departure from a saved home.
`Event.prep_learning_excluded_at` takes a morning out of prep learning only
(`manage.py exclude_prep_mornings`). `Event.client_request_id` is unique per user when set, so a
resent creation returns the first event. `EventTag.user` makes a type private to its user (up
to 20). A `manual` `TripObservation` is accepted without a location, but only as a fallback: a
GPS observation for the same event wins, and travel learning reads GPS only.
`PlanRevision.trigger` adds `learning` for the recompute after training, and
`PlanRevision.walk_minutes_raw` keeps the walking part for the walking-speed factor.

_4.0 changes to existing tables (server 0.21.0):_

- `AlarmPlan` holds the alarm-control state: the user's own time with its reason (`picked` on the
  wheel, `kept` after refusing a proposal), its probability and the event start it was set for; the
  confirmed time; a time held while a proposal waits; the proposal itself; and the last refused
  proposal, which isn't asked again within 5 minutes. `alarm_at` keeps meaning the recommended
  time. Confirmation isn't a flag: the plan is confirmed only while `confirmed_alarm_at` equals
  the time that rings (`CONFIRM_TOLERANCE` 0). The state goes away with the plan
- `EventRecurrence.until` ends a series on a day (inclusive, in the rule's time zone); `expand`
  creates nothing after it. `EventRecurrence.split_from` points to the rule a "following" edit
  split off, so the rules of one series can be found and locked together. It has no database
  constraint, so older code deleting the parent isn't blocked; a dangling id ends the chain
- `Profile.intro_seen_at` and `coachmark_seen_at` are when the first-run intro and the Home
  coachmark were finished; a `PATCH` that changes only these (or τ, time zone or home name) doesn't
  recompute. `Profile.learning_reset_at` is the time of the last learning reset; uploads recorded
  before it are dropped
- `SavedPlace.label` may not be "집" or repeat another of the user's names, compared after NFKC,
  removing format characters, collapsing spaces and ignoring case (`label_key`). `bulk` renames
  instead of failing ("본가 2"), and a home moved off the default by `make-default` keeps its old
  name or becomes "예전 집"

**On the phone**

| Store | Kind | Contents |
| --- | --- | --- |
| `cached_event` | Room (`jit_cache.db`) | id, ownerEmail, startAtEpochSecond, payload (the server's event JSON), cachedAt; index (ownerEmail, startAtEpochSecond) |
| `cached_profile` | Room | ownerEmail, payload, cachedAt |
| `cached_block` | Room | id, ownerEmail, sortOrder, payload, cachedAt; index (ownerEmail, sortOrder) |
| `TokenStore` | SharedPreferences `jit_auth` | Access and refresh tokens, email, nickname. Since 3.0 the tokens are encrypted with AES-256/GCM under an Android Keystore key (`KeystoreTokenCipher`); plain tokens from older versions are moved on first read (N23) |
| `ScheduledAlarmStore` | SharedPreferences | The alarms registered with AlarmManager, read again after a reboot |
| `TripObservationQueue` | SharedPreferences | Departure and arrival records waiting for upload, at most 100 |
| `BlockObservationQueue` | SharedPreferences | Block records waiting for upload, at most 200 |
| `AlarmLogQueue` | SharedPreferences `jit_alarm_log_queue` | Alarm events (set, fired, snoozed, dismissed, silenced) waiting for upload, at most 100 |
| `MorningSessionStore` | SharedPreferences | The morning session in progress; stale after 6 h |
| `LiveRouteStore` | SharedPreferences | The latest live route while moving; ignored once older than 5 min, excluded from backups. Since `3ad4929` nothing writes it: tracking clears it when it starts, and logout wipes it |
| `CalendarLinkStore` | SharedPreferences `jit_calendar_link` | The linked calendar ids and whether ⑱ was shown. Calendar ids mean something only on this phone, so they stay off the server and out of backups (2.1) |
| `ArrivalStore` | SharedPreferences `jit_arrivals` | Arrivals already confirmed, so a restart doesn't lose them; dropped after 3 days or when more than 10 minutes in the future (3.0) |
| `TripProgressStore` | SharedPreferences `jit_trip_progress` | The trip in progress (moving since, reroutes already offered, missed departure), so a restarted tracking service resumes; dropped for another event or after 6 h (3.0) |
| `SavedHomesStore` | SharedPreferences `jit_saved_homes` | Other homes (up to 5) (3.0). Since `e024b4d` (11-06) the list is uploaded once with `saved-places/bulk` and then changed through the saved-places API |
| `LastEmailStore` | SharedPreferences `jit_last_email` | The last email that signed in by password, filled in on ① (3.0) |
| `FirstRunGuideStore` | SharedPreferences `jit_first_run_guide` | Whether this phone finished the first-run intro and the Home coachmark, and a pending coachmark, stamped with the owner and wiped on logout. Read together with the account's `intro_seen_at` and `coachmark_seen_at`, so an older server or no network still works (4.0) |
| `WeeklyReportReminderStore` | SharedPreferences `weekly_report_reminder` | The reminder switch (on by default) and the last week notified, so the same Sunday isn't notified twice (4.0) |

#### 2.2.5 API

Everything is under `/api/`, with `Authorization: Bearer <access>` except health,
password check, sign-up, token, social sign-in, logout and password-reset endpoints.

| Area | Endpoints |
| --- | --- |
| Auth | `POST auth/password/check` · `POST auth/register` · `POST auth/token` · `POST auth/token/refresh` · `GET auth/me` · `POST auth/logout` · `POST auth/me/logout-all` · `POST auth/social/{kakao,google}` · `POST` `DELETE auth/me/social/{provider}` · `POST auth/password/reset` · `POST auth/password/reset/confirm` · `POST auth/me/password` · `POST auth/me/email/verify` · `POST auth/me/email/verify/confirm` · `POST auth/me/learning/reset` (4.0) · `POST auth/me/delete` (`09d2f47`, not deployed) |
| Profile | `GET` `PATCH` `PUT profile` · `GET` `POST saved-places` · `POST saved-places/bulk` · `PATCH` `DELETE saved-places/{id}` · `POST saved-places/{id}/make-default` |
| Events | `GET` `POST events` · `GET` `PATCH` `DELETE events/{id}` · `POST events/{id}/recompute` · `GET events/{id}/risk-options` · `POST` `DELETE events/{id}/skip` · `POST events/{id}/reroute` · `POST events/import` · `GET` `POST events/tags` · `PATCH` `DELETE events/tags/{key}` · `GET` `PUT events/{id}/blocks` |
| Alarm control (4.0) | `PUT` `DELETE events/{id}/alarm/time` · `POST events/{id}/alarm/confirm` · `POST events/{id}/alarm/proposal/accept` · `POST events/{id}/alarm/proposal/reject` |
| Places | `GET places/search` · `GET places/staticmap` · `GET places/reverse` |
| Routes | `GET routes/candidates` · `POST routes/live` (current position, while moving; still served, but the app hasn't called it since `3ad4929`) · `GET routes/history` (4.0) |
| Support (4.0) | `POST support/inquiries` |
| Observations | `POST observations/batch` · `GET observations` · `POST alarm-logs/batch` |
| Routines | `GET` `POST routines/blocks` · `GET` `PATCH` `DELETE routines/blocks/{id}` · `POST routines/observations/batch` |
| Reports | `GET reports/weekly` · `GET reports/calibration` |
| Health | `GET health` — version and real-time availability |

Errors are `{"error": {"code", "message", "details"}}`. Another user's id returns 404,
not 403. Batch uploads are idempotent on `(user, client_uuid)` because the app resends
records queued while offline.

- `auth/password/check` runs the sign-up validators and returns `min_length`,
  `letters_and_digits` and `messages`. The app calls it on every keystroke, so its
  throttle is generous: 600 per minute per IP
- Event responses carry `alarm_on` and `is_first_alarm`; `PATCH events/{id}` accepts
  `alarm_enabled`
- `places/search` returns complete road-name or lot-number address matches first (with a
  null `kakao_place_id`), then falls back to place names

Added or changed in 2.0:

- `auth/register` is limited to 10 attempts per hour per IP, successful or not; the 11th
  gets 429 `throttled` with a Korean message and `Retry-After`
- `PATCH profile` rejects `onboarding_prep_min` outside 5–240 with 400 and the reason in
  `error.details.onboarding_prep_min`; nothing else in that request is saved
- `POST events` and `PATCH events/{id}` accept `destination_is_home` (not together with a
  `place`) and reject an origin and destination less than 50 m apart (400 in
  `error.details.destination`). `alarm_enabled: null` restores the automatic rule.
  Responses carry `lateness_sensitivity` and the plan's `travel_sample_count`
- `routes/candidates` keeps `results` and adds per-mode lists `car` (up to 4; one for now),
  `transit` (3), `walk` (1), `bicycle` (1), plus `fastest_key`. Each item has a `guide`
  sentence; transit items carry `badges` and `alt_vehicles`, walking items `steps` and
  `kcal`, walking and cycling items a `path` for the map preview (every mode since 2.1)
- `events/{id}/risk-options` returns `options` (`safe` 0.97, `normal` 0.90, `gamble` 0.65,
  each with `alarm_at` and `probability`; since 4.1 the probability is filled even when only one of
  prep and travel has a spread), `selected_key`, `auto_adjusted` with its
  reason, `distribution` (`bins` of modeled mass, `p50`, `p90`, `source: "model"`) and an
  `unavailable_reason` when there is no spread. It never calls Kakao
- `reports/weekly?week=YYYY-MM-DD` (last week by default) adds `by_weekday`,
  `late_causes`, `target_rate` and `target_met`, `previous_week`, `deviation`, `learning`
  (how many plans came from the user's own records), per-event `outcomes`, `summary` and
  `summary_source` (`llm` or `template`)
- `alarm-logs/batch` takes `{event, kind, occurred_at, alarm_at, snooze_minutes,
  client_uuid}` records with the app's kinds (`scheduled`, `fired`, `snoozed`,
  `dismissed`, `silenced`); the switch kinds are written by the server. Idempotent on
  (user, client_uuid) like the other batches
- Every request may send `X-App-Version`; it is stored in the request log

Added or changed in 2.1:

- `POST events` accepts `repeat_weekdays` (0 = Monday … 6 = Sunday; duplicates merged, other
  values 400). Responses add `recurrence_id`, `recurrence_date` and `repeat_weekdays`.
  `GET events` creates missing occurrences in the 7-day window, and lists a series only
  inside that window; `PATCH` and `DELETE events/{id}` change one occurrence
- `routes/candidates` gives a simplified `path` to every candidate, so car and transit
  routes open the map preview too; Kakao isn't called more often

Added or changed in 3.0 (the app uses all of these except where noted):

- `auth/social/{provider}` takes `{id_token, terms_agreed, nickname}`: 200 for a linked
  account, 201 for a new one, 400 `social_terms_required` without consent, 409
  `social_email_in_use` when the email belongs to another sign-in method (never merged), 401
  for a bad token and 503 when the provider's key isn't set. `/api/health` adds
  `social: {kakao, google}`. Contract: [`docs/iter3/social-login-api.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/social-login-api.md)
- `auth/logout` takes `{refresh}` without an access token and revokes it (204, also when
  already revoked); `auth/me/logout-all` revokes every live refresh token of the user.
  Rotation (`JWT_ROTATE_REFRESH_TOKENS`) stays off until the app version that saves the rotated
  token is installed everywhere.
  Contract: [`docs/iter3/token-security-api.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/token-security-api.md)
- `PATCH events/{id}` compares values, not the fields sent: a new origin, destination or
  route looks the route up again; a new time, τ or `include_prep` recomputes from the stored
  route minutes; a title, label or switch doesn't recompute. Moving an event to another day
  resets that day's manual switches. Contract: [`docs/iter3/event-edit-api.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/event-edit-api.md)
- `POST events` and `PATCH events/{id}` accept `include_prep` (`true`, `false`, `null`);
  responses add `include_prep` and `prep_applies`. Contract: [`docs/iter3/include-prep-api.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/include-prep-api.md)
- `POST events/{id}/skip` marks an event as not attended and `DELETE` undoes it; responses
  add `skipped` and `skipped_at`, and `reports/weekly` adds `skipped_count`. Contract:
  [`docs/iter3/skip-event-api.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/skip-event-api.md)
- `observations/batch` accepts `detector: "manual"` arrivals without a location
- `routes/candidates`: `transit` holds up to 7; badges add "최소 도보" (least walking), at most
  three per card, compared among the routes shown; candidates carry `member_keys` and
  `minutes_max` when routes differing only by the bus were merged; `preferred_key`,
  `preferred_mode` and `preferred_basis` give the default from past choices; cycling items
  carry `bike_road_percent` (BE-14); the walking candidate is always sent. Notes:
  [`docs/iter3/transit-candidates.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/transit-candidates.md)
- `routes/live` adds whether the current route would be late and, if so, a
  `switch_suggestion` that arrives earlier; the app alerts once per route, and
  `POST events/{id}/reroute` records the user's switch for this trip only. Kakao isn't called
  more often. `context: "pre_departure"` has its own throttle (the app doesn't send it yet).
  Contract: [`docs/iter3/reroute-api.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/reroute-api.md)
- Password reset by a 6-digit emailed code (the same 202 answer for any email), change with
  the current password, and optional email verification (no app screen yet). Contract:
  [`docs/iter3/password-api.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/password-api.md)
- `saved-places`: up to 5 other homes per user, `bulk` to upload the phone's list once, and
  `make-default`; events take `origin_place_id`, which counts as leaving from home. The app
  keeps its homes on the phone and doesn't call these yet. Contract:
  [`docs/iter3/saved-places-api.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/saved-places-api.md)
- `events/tags` creates, renames and deletes user event types (BE-21; the app doesn't call it
  yet). Contract: [`docs/iter3/event-tags-api.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/event-tags-api.md)
- `POST events` takes `client_request_id`: a resend returns the first event with 200. A crash
  in the alarm computation saves the event as `route_failed` instead of a 500, and every error,
  500 included, is JSON with a Korean `message` (the app doesn't send the id yet). Notes:
  [`docs/iter3/event-create-errors.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/event-create-errors.md)
- `reports/weekly` adds the `buffer` block (this week's change and its reason) and the `wake`
  block (alarms rung, snoozes, median minutes to wake, per weekday; the app doesn't draw it yet)

After the 3.0 snapshot, the app commits of 11-06 and 11-07 (merged in `86ba415`) started using
several of the endpoints marked above as not yet called: saved places (`bulk`, then the single
calls, `origin_place_id`), creating event types, `client_request_id`, the `wake` block,
`context: "pre_departure"` and email verification.

Added or changed in 4.0. All of it is server 0.21.0 (`APP_VERSION`), built on `back-iter4` and
deployed on 11-16 (`main` `a175b4d`); a server older than 0.21.0 answers 404 or leaves the new fields out.
Contracts are in [`docs/iter4/`](https://github.com/snuhcs-course/swpp-2026-project-team-18/tree/main/docs/iter4)
(`server-*.md`, Korean):

- **Alarm control** (`server-alarm-control.md`). Every event response's `alarm_plan` adds
  `alarm_source` (`recommended` or `user`), `recommended_alarm_at` (the same as `alarm_at`),
  `effective_alarm_at` (the time that rings), `effective_on_time_probability`, `user_alarm_at`,
  `user_alarm_reason`, `user_alarm_probability`, `alarm_confirmed`, `alarm_confirmed_at` and
  `alarm_proposal` (null, or `kind`, `current_alarm_at`, `proposed_alarm_at`, `move_minutes`,
  `reason`, `reason_text`, `keep_probability`, `change_probability`, `created_at`, `answer_by`).
  The new endpoints return the event and never call Kakao; another user's event is 404, and a plan
  that isn't `ok` is 409 `alarm_unavailable`.
  - `PUT events/{id}/alarm/time {alarm_at}` sets the user's own time and counts as confirmed;
    400 `invalid_alarm_time`, `alarm_time_past`, `alarm_time_too_late` (later than start − 5 min)
    or `alarm_time_too_early` (earlier than start − 24 h), with `details.earliest` and `latest`. A
    time without an offset is read in the user's time zone; picking the recommended minute stays
    `recommended`
  - `DELETE events/{id}/alarm/time` goes back to the recommended time, confirmed
  - `POST events/{id}/alarm/confirm {alarm_at?}` confirms the time that rings; 409 `alarm_changed`
    (with `details.effective_alarm_at`) when the time sent is no longer the one that rings
  - `POST events/{id}/alarm/proposal/accept` and `/reject {proposed_alarm_at?}`; 409
    `no_alarm_proposal`, `alarm_proposal_changed` or `alarm_proposal_expired` (the deadline passed
    and the server already decided)
  - `PATCH events/{id}` with `tau_override` clears the own time and any proposal but doesn't
    confirm; a new `start_at` clears them too
  - `GET events/{id}/risk-options` adds `recommended_key` (the option matching the event type's
    default τ, or the profile's default τ when the event has no type or its type has none; null
    when no option matches) and `default_tau`
- **Recurring scope** (`server-recurrence-scope.md`). `PATCH events/{id}` takes `scope`: `this`
  (or none) as before, or `following`, which alone accepts `repeat_weekdays`. `DELETE events/{id}`
  takes `?scope=following`. The response is still this occurrence; the app reloads the list. 400
  with `details.scope`, `details.repeat_weekdays` or `details.start_at` (moving the occurrence
  earlier, or past the series' end) changes nothing
- **Login lock** (`server-login-lock.md`). `POST auth/token`: 401 now carries
  `details.remaining_attempts` (4 → 1); the fifth wrong password and every try while locked get
  **423** `account_locked` with `details.locked_until`, `retry_after_seconds` and `Retry-After`. A
  separate IP throttle (`login`, 60 per hour) answers 429 `throttled` and isn't counted as a
  failure. `POST auth/password/reset/confirm` clears the lock. 423 keeps the lock apart from the
  throttle's 429: the app's password-reset and email-verification screens map 429 to "too many
  requests" (the sign-in screen shows the server's message for any status), and a separate code
  lets the app show the unlock time
- **Guide seen** (`server-first-run-guide.md`). `GET` `PATCH profile` add `intro_seen_at` and
  `coachmark_seen_at`; `null` clears them. `PATCH profile` now saves only the fields sent, under a
  row lock on the profile, and checks the home coordinates only when they are sent
- **Learning reset** (`server-learning-reset.md`). `POST auth/me/learning/reset` (no body) →
  200 `{deleted: {8 counts}, recomputed_plans, changed_plans, skipped_plans, reset_at}`; 5 per hour
  per user (`learning_reset`, 429). `observations/batch`, `alarm-logs/batch` and
  `routines/observations/batch` add `ignored` for records older than the reset, still 2xx
- **Inquiry** (`server-inquiry.md`). `POST support/inquiries {message, reply_email, app_version,
  device}` → 201 `{id}`; 400 `invalid` with per-field messages; 5 per hour per user
  (`support_inquiry`, 429). Signed-in users only
- **Saved-home names** (`server-saved-place-labels-and-report-tone.md` 1). `POST` and `PATCH
  saved-places` answer 409 `saved_place_label_duplicate` (with `details.label`) for "집" or a name
  the user already has, and 400 for an empty name; `bulk` renames and lists the changes in
  `renamed`. The saved-place error messages are in the 해요 style
- **Route history** (`server-route-history.md`). `GET routes/history?sort=recent|frequent&limit=1-20`
  (default `recent`, 5) → `{sort, days: 90, results: [{origin, destination, route_key, travel_mode,
  route_summary, travel_minutes, rerouted, trip_count, last_trip_at, last_event_id}]}`; reads the
  database only. Since 4.1 the add sheet reads `sort=recent&limit=10` for its recent-place chips;
  `frequent` and `route_key` aren't used by the app yet
- **Wording** (`server-saved-place-labels-and-report-tone.md` 2). The weekly summary, buffer
  reasons, `risk-options` `unavailable_reason`, `alarm_plan.status_label` and the generic error
  messages are in the 해요 style; codes and fields don't change
- `GET health` reports `version` 0.21.0, which turns on the app's recurring scope sheet and,
  since 4.1, its own-time, confirm and proposal calls

Called by the app since 4.1 (`fffab60`, `e598e97`, `4ecf9bc`): `PUT` `DELETE events/{id}/alarm/time`
(the time sent with its offset), `POST events/{id}/alarm/confirm` (from the alarm confirmation
sheet, with the ring time shown), `POST events/{id}/alarm/proposal/accept` and `/reject` (with the
`proposed_alarm_at` received; the three 409 codes reload the event), `alarm_plan.effective_alarm_at`
for the phone's alarm and every screen, `alarm_source`, `recommended_alarm_at`, `alarm_proposal`,
`risk-options` `recommended_key`, the 401 `remaining_attempts` and 423 `locked_until` /
`retry_after_seconds` of `auth/token`, 409 `saved_place_label_duplicate` and `bulk`'s `renamed`,
the learning reset's `reset_at` and `skipped_plans`, and `GET routes/history?sort=recent`.
Server change in 4.1: `82e044e` (`planning/risk_options.py`) fills each quick-pick option's
`probability` when only one of prep and travel has a spread (2.2.6); the version string stays 0.21.0

App changes in 4.2 (`17816cd`, `0b3d308`; no server change): the problem report uses the same
`POST support/inquiries` with "[문제 신고] " before the message; ④ reads `effective_on_time_probability`
when `effective_alarm_at` is set, as Home already did; and the alarm-time sheet no longer reads
`risk-options` `distribution`

On `back-iter4`, not deployed (server 0.22.0, 4.3). `back-iter4` `0a66637` answers `GET health` with
0.22.0; `main` and the shared server stay at 0.21.0 until the merge planned after UAT cycle 2
(11-23). App 0.16.0 reads none of the new fields. Contracts on the branch, in
[`docs/iter4/`](https://github.com/snuhcs-course/swpp-2026-project-team-18/tree/back-iter4/docs/iter4):
`server-alarm-control.md` (3.7, 5), `server-report-thin-weeks.md` (new) and `server-route-history.md` (4-1).

- **Probabilities** (BE-P100, BE-H3c). Every integer probability (`alarm_plan.on_time_probability`,
  `effective_on_time_probability`, `user_alarm_probability`, the proposal's `keep_probability` and
  `change_probability`, the options' `probability`, `reports/weekly` `outcomes[].on_time_probability`)
  is 1–99, or 0 for a time at or after the start, never 100. All but the report's get a one-decimal
  twin, 0.1–99.9: `on_time_probability_precise`, `effective_on_time_probability_precise`,
  `user_alarm_probability_precise`, `keep_probability_precise`, `change_probability_precise` and the
  options' `probability_precise`. The integer fields stay integers because the deployed app parses
  them as `Int?` (Gson) and `99.8` would fail. For a computed plan they are null only when neither
  prep nor travel has a spread (2.2.6)
- `risk-options` adds `probability_table` `{unit: "minutes_before_start", precise, whole,
  max_minutes}`: entry i is the probability of waking i whole minutes before the start, from 0 to the
  first minute that reaches 99.9 (at most 24 h); earlier times read the last entry. Null with
  `unavailable_reason` when neither side has a spread (`planning/on_time.py:110–129`)
- **Prep of the time that rings** (BE-H3f). `alarm_plan` adds `effective_prep_minutes` (`depart_by`
  − the time that rings, at least 0; `prep_minutes` for the recommended time) and
  `prep_margin_minutes` (the unclamped gap − `prep_minutes`: waking 3 minutes after `depart_by` with
  28 planned gives −31); both null when prep doesn't apply (`alarm_control.py:695–701`)
- **Route candidates.** `GET routes/candidates?arrive_by=<ISO 8601>` (optional) adds `depart_at` and
  `arrive_at` to each candidate and `start_at` / `end_at` to each segment, with `depart_at` =
  `arrive_by` − the segments' seconds (BE-11, `routing/timing.py`). A "+09:00" sent unencoded (read
  as a space) is repaired, and a time without an offset is read in server time (KST); a malformed or
  impossible time, or one more than 366 days from now, is 400 `invalid_arrive_by`
  (`events/views.py:1120–1144`). Routes aren't filtered by service hours: Kakao's transit API takes
  no time. The response adds `preferred_match` (`same_route`, `same_mode_fallback` or null);
  `preferred_basis` keeps its two values, but `same_destination` now comes from the last trip
  (2.2.6). Transit `badges` may include "지하철만 이용" (subway only). `fare` is unchanged (null when
  Kakao gives none) and now pinned by a test (BE-FARE)
- **Weekly report** (BE-LLM1, BE-R2). `reports/weekly` adds `judged_count` (arrivals with a plan's τ)
  and `calibration.samples_needed` (`max(0, 3 − scored_count)`). `verdict` and `mean_gap` need 3
  scored records in total instead of one τ bucket with 3, in `reports/calibration` too, and
  `target_met` needs 3 judged arrivals (`reports/services.py:540–555`, `684`). Which weeks get an
  LLM summary is in 2.2.6

On `main` since `09d2f47` (12-12). The shared server answered 404 earlier on 12-13 and has it later that day (401 without sign-in) (2.2.9).
`APP_VERSION` stays 0.23.0, so `GET health` doesn't tell whether a server has it. Contract:
[`docs/iter5/account-delete-api.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter5/account-delete-api.md) (Korean):

- **Account deletion** (`accounts/views_delete.py`). `POST auth/me/delete`, Bearer required. An
  account with a usable password (`login_methods` has `password`) sends `{password}`; a social-only
  account sends `{}` (a password is not read). 204 with no body; 400 `invalid_current_password`
  (wrong password, the same code as password change; nothing is deleted) or `invalid` (empty
  password); 401 without a valid token; 10 per hour per user (`account_delete`, 429). In one
  transaction it revokes every live refresh token of the user (sign-out on every device), deletes
  the user row and deletes the email's `LoginAttempt` rows. Every foreign key to the user in our
  apps is `CASCADE`, so the user's events, alarm plans, saved homes and places, learning records,
  routines, social links, inquiries and request logs go with it; SimpleJWT's issued-token records
  (`SET_NULL`) stay on the blacklist. An access token still held gets 401 because the user no longer
  exists, and the same email can register again. The app calls it from Me › 설정 › 회원 탈퇴 in the
  same commit (2.2.9)

#### 2.2.6 Alarm computation and learning

```
τ         = event override → event type → profile (0.90)
prep      = checked blocks: declared range → sd = (max − min) / 4, blended with observations by n / (n + 5)
            else the onboarding answer, else 30 min; since 3.0 pulled by GPS mornings by n / (n + 3).
            None if the event has its own origin, unless include_prep or a saved home says otherwise
travel    = Kakao minutes × RouteCorrection factor, sd from the correction (0 if none);
            since 3.0 (Kakao + walking × (walking speed − 1)) × time-of-day factor × route correction
buffer    = 5 min (10 until 11/02), adjusted nightly within 4–15 min from lateness (3.0)
q         = τ-quantile of (prep ⊕ travel)
alarm     = start − buffer − q
P(on time) = cdf(q + buffer) only when prep and travel both have variance, else null + reason
```

- τ is applied **once, after** combining the distributions. Adding two 0.9 quantiles
  would mean about 0.99 joint confidence and wake the user far too early.
- Normal + Normal is combined analytically; anything else uses Monte Carlo with 2,000
  samples and a fixed seed, so the same input always gives the same alarm.
- Kakao returns one `totalTime` with no variance. Until route corrections carry a spread,
  most plans have no probability, and the screen says why instead of showing a number.
- **One probability formula (server 0.22.0 on `back-iter4`, not deployed; BE-P100, BE-H3c).**
  `planning/on_time.py` prices any wake-up time T as P(prep + travel ≤ start − T), the buffer
  counting as usable time; for the recommended alarm, start − T = round(q) + buffer. The plan, the
  three options, the wheel table, an own time and both sides of a proposal all go through it, so
  one time gets one number everywhere. It is given when prep **or** travel has a spread
  (`on_time.can_tell`, `on_time.py:45–49`): the other side is held at its estimate, so the value may
  read a little high, `confidence_basis` (`travel_variance_unknown`, `prep_variance_unknown`) names
  the missing side, and the lateness it causes is the buffer's to learn. The decimal is clamped to
  0.1–99.9 (0.0 at or after the start) and the integer rounds half up to 1–99, since the model
  can't promise certainty (`on_time.py:52–67`). The bullet above then holds only for plans with
  neither spread
- Which alarms ring is decided on the server too. For each day (start date in the user's
  time zone), the earliest alarm is on unless switched off; later ones ring only when
  switched on. Switching the first one off hands the role to the next. Since 2.0,
  manually adding an event sets that day's other switches back to automatic (null). Plans
  are not recomputed for this; only the switches change, and each change is logged as
  `auto`.
- **Travel correction count (2.0).** The estimator already took a `sample_count` from the
  `RouteCorrection` row it used; the plan now stores it as `travel_sample_count` and ④
  shows "이동 기록 N회로 보정" (corrected by N trips). It is 0 with no correction or a
  failed lookup.

**Risk options (2.0).** `build_risk_options` reuses the alarm computation instead of a
second formula:

```
plan must be ok, and the latest PlanRevision must match it (else: "recompute first")
prep, travel = estimate_components(event, raw Kakao minutes from that revision)
total = prep ⊕ travel
if total.q99 ≤ total.q50: no spread → unavailable_reason, no options
for τ in safe 0.97, normal 0.90, gamble 0.65:
    alarm_at = start − (q_τ(total) + buffer),  probability as in compute_alarm_math
distribution = total's CDF in about 10 equal bins from 0, plus p50 and p90
```

- The raw minutes come from the stored revision, so opening ⑤ never calls Kakao.
- The distribution is a modeled proportion, labeled "모형 계산" (modeled), never a count of
  trips. A τ outside the three presets (an exam's 0.99) is shown as in use with no option
  selected until the user picks one.
- Choosing an option is a `PATCH` of the existing `tau_override`; no new field was needed.
- From 4.0 until 4.2 the app's alarm-time sheet (replacing ⑤) read the same `distribution` to show the
  probability of any wheel time, interpolating within a bin. On back-iter4 the server prices an own
  time with the same distribution and formula (`P(prep + travel ≤ start − T)`, the buffer counting
  as usable time), so the preview and the saved value agreed within a few points. `recommended_key`
  marks the option of the event type's default τ, falling back to the profile's default τ.
  Since 4.2 (`0b3d308`; one changed 9:21 alarm read 90% in the sheet, 97% on Home and 100% on ④)
  the sheet shows only probabilities the server sent: the current alarm's, an option's, or 0 at or
  after the start; any other wheel time gets no result line.
- Since 4.1 (`82e044e`) an option's `probability` is no longer null when only one of prep and travel
  has a spread: `compute_alarm_math` still returns no probability then (the plan's
  `on_time_probability` and `effective_on_time_probability` stay null), so `build_risk_options`
  takes `total.cdf(total_minutes)`, the share of the same distribution that fits in the option's
  prep + travel + buffer, clamped to 0–100. This is the value the wheel showed for that time until 4.2;
  it is optimistic by the missing spread. Without any spread `options` stay empty with
  `unavailable_reason`, as before.
- On `back-iter4` (0.22.0, not deployed) an option's probability is `on_time.precise_of(total,
  total_minutes)`, the plan's formula, so the special case above is gone; `options` are left out only
  when neither prep nor travel has a spread (`risk_options.py:68`), and the response adds the
  1-minute `probability_table` (`on_time.table`, 2.2.5) for the wheel.

**Alarm control (4.0, server 0.21.0).** `planning/alarm_control.py`, run by
`alarm_control.after_compute` at the end of every computation (`services._upsert`,
`refresh._remix`) under a row lock on the plan:

```
rings      = own time (user_alarm_at)  →  held time while a proposal waits  →  recommended (alarm_at)
confirmed  = confirmed_alarm_at == rings                 (CONFIRM_TOLERANCE 0 min)
own time   = now < T ≤ start − 5 min and T ≥ start − 24 h; set by PUT, kept across recomputes
1. start changed           → drop own time, proposal and refusal  (before anything else)
2. proposal past deadline  → settle it (below)
3. plan not ok             → drop the proposal, keep the own time for later
4. own time set            → re-price it; ask (user_low_probability) only if its probability < 70
                             and the new recommendation is > 5 min earlier and not refused before
5. recommended time        → if the trigger is the route refresh or the nightly learning, the old
                             time was confirmed and the new one moves > 5 min: keep the old time and
                             ask (recommended_moved); otherwise apply at once
answer_by  = min(current, proposed) − 10 min
no answer  → the earlier of the two: moving earlier is applied (unconfirmed), moving later keeps
             the time (a refused recommendation becomes an own time, "kept"); never to a time less
             than 1 min ahead — then the current time stays
```

- For a recommended time, only the two automatic triggers ask; any recompute the user caused (an
  edit, profile, blocks, routine, type, learning reset) applies the new time at once and leaves it
  unconfirmed. An own time is checked on every recompute, whatever the trigger: when its
  probability falls below 70% the server proposes the recommended time (`user_low_probability`,
  `alarm_control.py:327–345`), and a learning reset keeps such a proposal.
- Confirmation is explicit only: `confirm`, setting or clearing an own time, accepting or
  refusing. Choosing one of the three options (`tau_override`) clears the own time and proposal
  without confirming (review H3-4). Until 4.1 the app didn't call `confirm`, so proposals couldn't
  arise for it; since 4.1 it confirms from the alarm confirmation sheet after a new event, and an own
  time (`PUT`) or a revert (`DELETE`) counts as confirmed, so proposals do arise.
- Refusing a recommendation pins the time as an own time (`kept`); otherwise the 15-minute refresh
  would ask the same question again and again. [추천 시각으로 되돌리기] (`DELETE …/alarm/time`)
  releases it.
- The server has no scheduler or push, so the deadline is applied when the plan is next read
  (responses show the settled state without writing) or recomputed, judged as of the deadline,
  not of the read. Since 4.1 the app schedules the same switch on the phone at `answer_by`
  (`ProposalDeadlineReceiver`, `AlarmScheduler.settleProposal`), so the alarm moves even if the app
  isn't opened.
- The first alarm of the day and the nightly "about to ring" guard (3 hours) use the time that
  rings, not the recommended one. Plan history and travel learning still use the recommended
  plan.
- The thresholds are constants: `PROPOSAL_THRESHOLD` 5 min, `ANSWER_LEAD` 10 min,
  `USER_PROBABILITY_FLOOR` 70, `CONFIRM_TOLERANCE` 0, `SETTLE_MIN_AHEAD` 1 min.
- On `back-iter4` (0.22.0, not deployed): an own time is re-priced through `on_time`
  (`probability_function`), the < 70 check compares the decimal, `reason_text` prints it
  ("…정시 도착 확률이 69.6%예요", `on_time.label`), and a proposal stores both probabilities as decimal
  and integer (`alarm_control.py:363–377`). `present` adds `effective_prep_minutes` and
  `prep_margin_minutes` (BE-H3f, `alarm_control.py:695–701`): `depart_by` doesn't move with an own
  time, since travel and buffer are counted back from the start, so only the prep before it grows or
  shrinks (8:40 wake, 8:53 departure, 28 min planned → 13 and −15).

**Weekly summary (2.0).** `reports/summary.py`, on top of the figures that
`reports/services.py` computes:

```
facts = build_facts(report)            fixed keys, aggregate numbers only
template = render_template(facts)      always built first
if no LLM configured → template
if WeeklySummary(user, week) has the same hash (prompt version, model, facts) → stored sentence
if the week is still running, has fewer than 3 arrivals, or is older than 12 weeks → template
if the LLM is backing off, or these facts already failed the check → template
if user ≥ 30 calls today or server ≥ 100 calls today → template
LlmCall(pending) → chat(system prompt, facts) within 8 s → check_text(text, facts)
pass → store and return (llm);  fail → template, outcome recorded
```

- `check_text` requires 40–400 characters with Korean text, and rejects the word "학습"
  (learning), URLs, numbers spelled out in words, dates and clock times. Every number in
  the sentence must be one of the figures in `facts`. The template passes the same check
  (tested). Since 4.0 (back-iter4) the prompt asks for the polite 해요 style, and the check also
  rejects (`not_haeyo`) a summary in which any sentence doesn't end in "요" or "죠", which falls
  back to the template like any other failure; `PROMPT_VERSION` went from 2 to 4, so stored
  sentences are written again once per user and week.
- A thin or unfinished week gets the template on purpose: an LLM writing "target met"
  over a week the screen marks as too thin would contradict the screen.
- On `back-iter4` (0.22.0, not deployed; BE-LLM1, BE-R2) the LLM is asked for a week with at least
  1 arrival (`LLM_MIN_ARRIVALS`) and for the running week from Sunday 12:00 server time (KST), still
  within 12 weeks and the limits; the running week is asked again whenever its figures change. A thin
  week (`thin_data`: fewer than 3 arrivals with a plan's τ, the count the verdict uses, `judged_count`)
  gets its rates, target and change as null, so the number check keeps them out, and a sentence with
  "%" or "목표" (target) is rejected (`thin_judgement`). Prompt rules 8 (counts only; too early to judge
  by a rate) and 9 (say first that the week isn't over) were added and `PROMPT_VERSION` is 5, so stored
  sentences are written again (`reports/summary.py:81–86`, `278`, `305–310`, `566–567`, `583–601`;
  contract `server-report-thin-weeks.md`).
- Back-off after a failure: 10 min for a timeout, network error, 429 or 5xx; 60 min for a
  bad base URL or another 4xx. A sentence that failed the check isn't requested again until
  the figures change.
- `PROMPT_VERSION` 6 (`main` `fc9021e`, 12-03), after the human rating of 12-02: the prompt forbids
  "~답니다 / ~랍니다 / ~네요" and spelled counts, defines `top_cause_mean_min` as the step's overrun (not
  minutes late), and adds rule 10 (one late arrival or an all-late week), rule 11 (no verdict on the
  target when half or more of the events have no arrival) and rule 12 (no praise, nothing outside the
  facts). The template says "N번 모두 정시 / 모두 늦어", hedges a half-unrecorded week, and names the
  minutes when every late arrival was a travel overrun. `FACT_KEYS` and `check_text` are unchanged;
  stored sentences are written again (Testing, Iteration 5, 5.2.1).
- Changing the prompt bumps `PROMPT_VERSION`, which changes the hash and regenerates
  stored sentences.
- `manage.py probe_report_summary` sends one sample request and prints the model, host,
  latency and whether the check passed, never the key.

```mermaid
classDiagram
  class Distribution {
    <<abstract>>
    +mean
    +quantile(tau)
    +cdf(minutes)
    +sample(rng)
  }
  class Normal
  class Empirical
  class Mixture
  class PrepEstimate {
    +distribution: Distribution
    +block_count
  }
  class TravelEstimate {
    +distribution: Distribution
    +raw_minutes
    +factor
  }
  class AlarmMath {
    +prep_minutes
    +travel_minutes
    +buffer_minutes
    +total_minutes
  }
  Distribution <|-- Normal
  Distribution <|-- Empirical
  Distribution <|-- Mixture
  PrepEstimate --> Distribution
  TravelEstimate --> Distribution
  PrepEstimate ..> AlarmMath : compute_alarm_math
  TravelEstimate ..> AlarmMath : compute_alarm_math
```

**Learning**

- **Preparation** is learned per user. Each block observation (duration, and slack at the
  block's start) is used by the next computation directly: the block's declared range is
  the prior, and observations take weight n / (n + 5).
- **Travel** is learned per route, not per user: a line's morning delay is the same for
  everyone. `manage.py train_models` pairs each event's first departure and first arrival,
  takes the Kakao minutes of the plan that was in force when the alarm first rang (or else
  at the first departure) from `PlanRevision.route_minutes_raw`, drops pairs with poor
  accuracy, no such raw minutes or an implausible ratio, and writes `RouteCorrection` rows:
  factor = mean of actual ÷ raw Kakao minutes, sd = spread left after the
  correction. Rows are kept per route, mode, hour and weekday type; per route, mode and
  weekday type; per mode across all routes; and one overall row. Route rows need a minimum
  number of samples. The estimator takes the most specific row that exists and blends a
  route's row with the global one by n / (n + 5). Since 2.1 training runs every day at
  23:17 KST from `train-models.yml` on GitHub Actions, after its `verify` job; it can also
  be run by hand there (`dry-run` or `train`). Learning from the plan's corrected
  `travel_minutes` would have applied the correction twice, so trips without raw minutes
  are skipped rather than guessed.
- **ModelArtifact** is a parameters-only JSON snapshot (global and per user) written by
  `train_models`. It is meant to let the app recompute locally when a block is toggled
  (N10) and while offline, without shipping a model file. No endpoint serves it yet.

Added or changed in 3.0:

- **Safety buffer** (`planning/buffers.py`). The model already covers the spread of prep and
  travel at τ, so lateness the plan promised (1 − on-time probability) isn't the buffer's job;
  counting it twice would raise the user's τ behind their back. The nightly training looks at
  the mornings decided since the last change (the latest 10, at least 3), with the same
  lateness definition as the weekly report and the plans in force at decision time. It adds
  the median minutes late (1–5) when the user was late at least twice and at least once more
  than Σ(1 − on-time probability), takes 2 minutes off when no morning was late and every
  arrival came before the planned arrival, and otherwise leaves it. The range is 4–15 minutes
  and the start 5 (10 until 11/02). After a change it waits for 3 mornings on the new buffer,
  so a lag in the travel correction isn't counted twice. Each change is a `BufferAdjustment` row
- **Preparation from GPS departures** (`planning/prep_observations.py`). Alarm dismissal
  (`AlarmLog`) to the GPS departure from home is that morning's prep time, recorded without
  any tap. The estimate from blocks (or the onboarding value) is the prior, and the latest 30
  GPS mornings pull it with weight n / (n + 3), faster than block taps (n / (n + 5)) because a
  departure is measured rather than tapped; block taps still split the total across blocks.
  Only mornings prepared at home (or at a saved home) and within 0.5–1.5× of the prep time the
  user set are used (narrowed on 10-29 from 0.25–4×, which let in mornings when the user went
  back to sleep). Block taps outside 0.5× the block's minimum or 1.5× its maximum, later than
  the event's GPS departure, or on a "not attended" event are left out of both the alarm and the
  training
- **Travel in three factors** (`routing/models.py`, `planning/estimators.py`). The single ratio
  mixed walking speed, the time of day and the route. Now: prediction = (Kakao minutes +
  walking minutes × (walking speed − 1)) × time-of-day factor × route correction. The route
  correction is as before but no longer split by hour (rows from 3 samples, blended with the
  global row). The time-of-day factor is shared: rush hour 06–09, day 09–17, evening rush
  17–20 and night, × weekday or weekend, per kind of travel, as that slot's mean ratio ÷ the
  kind's mean. Walking speed is per user (`UserTravelProfile`), learned only from walking
  events and applied to walking routes and to the walking legs of transit, clipped to 0.7–1.5.
  New factors start at 1.0 and move toward the records by n / (n + 5). Details:
  [`docs/iter3/travel-factors.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/travel-factors.md),
  [`docs/learning-logic.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/learning-logic.md)
- **Running late in transit** (`planning/live_switch.py`). Each minute's `routes/live` checks
  whether the current route would arrive after the event start; only then does it look up
  real-time arrivals and offer an alternative that arrives earlier. Nothing switches by itself,
  and an alternative that is only a few minutes faster without the user being late stays a map
  line. The server still has this check, but since `3ad4929` (11-28) the app sends no
  `routes/live` request, so it doesn't run for the current app
- **Recompute after training** (`planning/refresh.py`). Right after `train_models`, the next
  7 days of alarms are recomputed from each plan's stored raw route minutes, without calling
  Kakao (`PlanRevision.trigger = learning`); edits that only change the time or τ reuse the
  same path
- **Default route** (`events/route_preference.py`). The most recent choice to the same
  destination (within 100 m, the arrival radius), or else the fastest route of the mode chosen
  most often in the last 10 choices, ties going to the more recent; a weekly series counts once.
  When that mode has no candidate, there is no default and the app falls back to `fastest_key`.
  On `back-iter4` (0.22.0, not deployed; BE-PREF) the first rule becomes the route actually taken (the
  last switch while moving, if any) on the latest trip of the last 90 days from the request's origin
  (home when none is sent) to the same destination, both within 100 m by distance rather than the
  `routes/history` grid, which splits points 10 m apart across a cell edge. A trip is an event whose
  start has passed and that isn't marked not attended, as in `routes/history`. `preferred_match`
  tells `same_route` from `same_mode_fallback` (`route_preference.py:126–175`)
- **Manual arrival** (`observations/selection.py`). A tap is a fallback for a missed GPS
  arrival: the report scores the morning with it, travel learning reads GPS only (a tap usually
  comes after the real arrival), and a tap more than 1 hour after the event start or more than
  5 minutes ahead of the server's clock is ignored
- Not built yet: a server job that closes trips left open (N51; the app drops stale trip state
  instead; built in Iteration 5 as `close_open_trips`, 2.2.9), and syncing the app's other homes with `saved-places` (US-35; done in `e024b4d` on
  11-06, after the 3.0 snapshot)

Added in 4.0 (server 0.21.0):

- **Learning reset** (`planning/learning_reset.py`). One transaction stamps
  `Profile.learning_reset_at`, deletes the user's trip observations, alarm logs, reroutes (except
  for events that may be under way, 6 hours either side of the start), block observations, buffer
  changes, weekly summaries, personal model artifacts and walking speed, then remixes up to 200
  upcoming events from the stored raw route minutes, without Kakao. Mornings already started and
  alarms within 10 minutes (`RESET_MARGIN`) are left as they are and counted in `skipped_plans`.
  The shared `RouteCorrection` rows can't be split per user; the next nightly training rebuilds
  them without the deleted trips. If a reset falls inside a training run, `train_models` deletes
  the personal values it just wrote for that user and remixes again (`redo_after_nightly`), and the
  first night's "change?" proposals for that user are withdrawn and applied
  (`drop_nightly_proposals`). Own alarm times stay
- **Haeyo wording.** Buffer reasons now read like "최근 6번 중 3번 늦었어요 … 여유 시간을 10분에서
  14분으로 늘렸어요" instead of the clipped "~함" style; the decision rules didn't change

#### 2.2.7 Implementation decisions

**Caching**

| Where | What | Rule |
| --- | --- | --- |
| App, Room | Events, profile, routine blocks | Only successful responses are cached, per account (email trimmed and lowercased); failures never are. The cache is never the source of truth: a deleted event leaves it, logout wipes it. Home and ④ fall back to it with its age ("12분 전 정보", saved 12 min ago) |
| App, disk | Latest live route | Lets ④ show the route at once when it comes back while the service keeps tracking; ignored after 5 min. Empty since `3ad4929`: no live route is fetched (`LiveRouteStore`, 2.2.4) |
| Server, cache | Static map images | 1 h |
| Server, cache | Seoul real-time arrivals | Subway 20 s, bus 15 s, station lookups 24 h, failed lookups 60 s |
| Server, cache | Static-map daily budget | Counts upstream calls, at most 900 a day (N12) |
| Server, database | Weekly summary sentence | One per user and week, reused while the facts hash (prompt version, model, figures) is the same; the figures themselves are never cached |
| Server, cache | LLM back-off | After a failure the LLM isn't called for 10 or 60 min; a sentence that failed the check isn't requested again for 12 weeks unless the figures change |
| Server, cache | Throttle records (4.0, back-iter4) | A file cache of their own (`CACHES["throttle"]`, `/tmp/jit-throttle`, 5,000 entries). They used to share the static-map cache (300 entries), whose evictions could wipe a "5/hour" record and reset the limit |

In production the server cache is Django's file-based cache in `/tmp`, shared by the two
gunicorn workers of one instance and reset on redeploy (N42). There is no route cache yet
(N8, N9).

**Offline, sync and uploads**

- **Alarm registration replaces the whole set.** `AlarmScheduler.sync` cancels what is
  registered and registers the given alarms (future, within 7 days, at most 20). It runs
  only after a successful network load, never from cached data
  (`networkSucceeded && !fromCache`), because an empty or stale list would cancel alarms.
  Only events with `alarm_on` are registered.
- **Alarm switch**: `PATCH events/{id}` with `alarm_enabled` → reload the list →
  re-register. Switches can't be changed while offline.
- **Background**: `PlanSyncWorker` (6 h) reloads plans and re-registers, so the 7-day
  window keeps moving even if the app isn't opened. `RouteRefreshWorker` (15 min) checks
  the registered alarms on the device first and recomputes only events whose alarm is
  within 3 h, at most 2 per run, skipping the event being tracked. Both need a network
  connection and back off exponentially from 30 s; periodic work is enqueued with `KEEP`,
  so opening the app doesn't reset the schedule.
- **Uploads**: each record gets its `client_uuid` when it is created (block records:
  `blk-<eventId>-<blockId>-<startedAtMillis>`), so a resend is recognized. The two queues
  are sent separately. Permanent failures (bad format, deleted event) are dropped;
  temporary ones are retried up to 5 times, then on the next run or app launch. One
  unique upload job drains both queues.
- **Account isolation**: local stores are stamped with the owner and discard another
  owner's data on read. Logout wipes in order: stop tracking → cancel alarms → trip queue
  → block queue → morning session → live route → in-memory trip state, then tokens and
  the Room cache, then cancels the workers.
- **Weekly report reminder (4.0).** `WeeklyReportReminder.scheduleNext` sets the next Sunday
  12:00 (phone time) with `AlarmManager.setWindow(RTC_WAKEUP, t, 15 min)`: no exact-alarm
  permission and little battery. It is set again at app start, after boot, time or time-zone
  changes (`BootReceiver`), after each notification and when the switch is turned on. The receiver
  hands over to `WeeklyReportReminderWorker`, which loads this week's report and words the
  notification ("이번 주 리포트가 나왔어요" · "5번 중 4번 제시간에 도착했어요"). It has no network
  constraint, because waiting for a network could miss the day; if the report can't be loaded it
  still notifies, without numbers. Nothing is sent after Sunday 18:00, for a week with no past
  event, or while signed out; a sent week is remembered so the same Sunday isn't notified twice.
  The channel `jit.weekly_report` is high importance, so it shows as a banner; tapping it opens the
  Report tab on that week (`MainActivity.reportIntent`)
- **First-run guide state (4.0).** The intro and coachmark count as seen when either the phone
  (`FirstRunGuideStore`) or the account (`intro_seen_at`, `coachmark_seen_at`) says so
  (`GuideSeenRules`). The app writes both when the user finishes; something seen only on the phone
  is uploaded once when Home loads. The phone copy lets an older server or no network work
- **Server-version gate (4.0).** `ServerVersion.isAtLeast(health.version, "0.21.0")` decides
  whether the recurring scope sheet appears. An unreadable version counts as too old, the
  opposite of the "server is behind" warning, which stays silent when unsure

**Logging and retention (2.0)**

- What is stored to study later: every plan change (`PlanRevision`), every alarm event
  (`AlarmLog`), every API request (`ApiRequestLog`) and every LLM call (`LlmCall`). In
  Django admin, an event's page shows its plan history, alarm log and trip observations
  read-only.
- The request log strips passwords, tokens, secrets and every coordinate field, keeps
  only the count of point lists (`[coords:12]`), and keeps no `routes/live` response, so
  it can't rebuild a movement trace (N19).
- A failure to write any of these logs never changes the response or stops the alarm.
- `duration_ms` is the total time of the request, including the wait on Kakao and the Seoul
  APIs. The Beta Testing Plan (1.3, 12-01) asked for an `upstream_ms` field to split external
  API time from the server's own time; it was planned but not implemented, so request times can't
  be split.
- Retention: request logs 30 days, LLM calls 90 days. With no cron, each server process
  purges once a day on its first request; `manage.py purge_logs` does the same by hand.

**Concurrency**

| Side | Situation | Handling |
| --- | --- | --- |
| App | Service and screens both need the trip | The foreground service owns location fixes (and, until `3ad4929`, the once-a-minute live-route call); screens only observe `TripLiveState` (in memory) and read `LiveRouteStore` |
| App | Several requests get 401 at once | `TokenRefreshAuthenticator` is synchronized, so one refresh serves them all. 400/401/403 on refresh signs out; 5xx, 404, 429 or a network error keeps the tokens. Since 4.2 (`0a15bc5`) the refresh call runs on a client with its own `Dispatcher` and no authenticator (`forTokenRefresh`): on the shared dispatcher, five 401s at once took every per-host slot while waiting for the lock, the refresh never started, and all later requests hung (`TokenRefreshDeadlockTest`) |
| App | The server is waking up | `ServerWarmup` holds a mutex so concurrent callers share one wake-up (waits up to 70 s; skipped if a request succeeded in the last 60 s). `ColdStartRetryInterceptor` retries GET only, on 502/503/504 or a network error, up to 3 tries 1 s then 2 s apart; writes are never retried |
| Server | Two computations for one event | `compute_and_store` runs in a transaction and writes the single `AlarmPlan` with `update_or_create` |
| Server | Duplicate or concurrent uploads | Batches run in a transaction with `get_or_create` on (user, client_uuid); the first record wins and the reply is `{accepted, duplicated}`. Calendar import and the block-selection PUT are transactions too |
| Server | Bursts and quota | Per-user throttles: routes 120/h (also on creating events), static maps 120/h, live route 80/h, observation uploads 600/h; per IP: password check 600/min, sign-up 10/h |
| Server | A new event and the same day's switches | `reset_alarm_overrides` runs inside the creation transaction and locks that day's rows (`select_for_update`); if the plan computation fails, the event and the reset are both rolled back |
| Server | LLM limits across workers and restarts | Each call first inserts an `LlmCall` row (`pending`), and the limits count today's rows, so they hold across both workers and survive a sleeping or redeployed server, which a `/tmp` counter wouldn't |
| Server | Two workers share the static-map budget | The file cache is shared but its increments aren't atomic, so the count is approximate (N42) |
| Server | Wrong passwords sent at once (4.0, back-iter4) | `login_lock.begin` counts the try as a failure first, under a row lock (`select_for_update`, `get_or_create` for a new email), and checks the password after; a success deletes the row. Twelve parallel wrong tries on a local Postgres gave failures 1–5 once each and seven 423s. `ATOMIC_REQUESTS` would roll the count back with the error response, so a system check (`accounts.E001`) refuses to start with it |
| Server | Two "following" edits of one series (4.0, back-iter4) | Every rule of the series is locked in id order (`lock_series`), then the occurrence; if the series changed meanwhile it is read and locked again, up to five times, then 400 `scope`. A "this" edit saves only the fields it changed, so it can't move an occurrence back to the old rule |
| Server | A recompute and a user's alarm answer at the same time (4.0, back-iter4) | `after_compute` locks the plan row and re-reads the user's state before changing it, because recomputes read plans early (the nightly one reads 50 at once) |
| Server | Profile and saved-home writes at the same time (4.0, back-iter4) | `PATCH profile` and every saved-place write lock the user's profile row first and save only the fields sent; before, a guide-seen `PATCH` could put back an old home, and two saved-home `POST`s could both pass the name or limit check |
| Server | Learning reset (4.0, back-iter4) | Deletion and remix in one transaction (a failure rolls back the deletion too); two resets of one user queue on the profile row lock |
| Server | Inquiry mail (4.0, back-iter4) | Sent from a daemon thread after the commit (`transaction.on_commit`), so a slow SMTP server never delays the 201; a mail lost in a redeploy isn't retried, since the inquiry is already stored |

**In-house versus third-party**

| Need | Chosen | Instead of | Why |
| --- | --- | --- | --- |
| Maps | Server-rendered Kakao static map images with our own pan and zoom | Kakao Map SDK | No app key or signing-key hash in the APK; the server caches images and budgets calls |
| Distributions | `planning/distributions.py` (Normal, Empirical, Mixture) | numpy | A small amount of code; no extra dependency or image size |
| Learned parameters | JSON artifact | A TensorFlow Lite model | Only a few parameters per route and block; the same formulas can run anywhere and stay unit-testable |
| Navigation | Own stack (`AppRoute`); since 4.0 one stack per tab (`NavState.tabStacks`) | Navigation Compose | Few screens with a near-linear stack; no routes, argument serialization or deep links needed yet. When the tabs arrived in 4.0 the own stack was kept and extended to a map of four stacks in `NavState` (three since `26efed3`), tested in `NavStateTest`; screens and their routes didn't have to change |
| Weekly reminder | Local `AlarmManager` alarm and a worker (4.0) | FCM push from the server | The server has neither a scheduler nor FCM token registration; the app only declares the dependency. A local alarm needs no server change, and the phone's own time zone decides "Sunday noon" |
| Rules shown before saving (4.0) | The app repeats a few simple server rules to explain a disabled button at the field (nickname 1–20 code points in `NicknameRule`, inquiry 10–1000 in `Inquiry`) | Only the server's check | The heuristic evaluation found that a failed nickname change didn't say why. The server stays the judge: its 400 reason is shown under the same field |
| Dependency injection | Manual (`ApiClient` object, constructor defaults) | Hilt | Kept small for Iteration 1; Hilt or an app container is to be decided with the design-pattern refactoring. Decided in Iteration 5: a hand-written `AppContainer`, no Hilt (2.3.4) |
| Password rules | Server validators, checked while typing | Rules in the app | One set of rules; the app's copy had drifted |

#### 2.2.8 What we tried

| Tried | Result | Now |
| --- | --- | --- |
| `setExact`, `setExactAndAllowWhileIdle` | Delayed under Doze; the latter has a 9-min floor | `setAlarmClock` — fires through Doze and shows the system alarm icon |
| `startActivity` alone for the ringing screen | Blocked by background-launch limits | Full-screen-intent notification plus `startActivity` |
| Kakao routes as a source of variance | Measured: one point estimate, no delay, headway or interval | The spread must come from our own observations |
| Kakao bicycle routes for slope and bike-lane share | Not in the response (distance, time, guidance, 2-D points). Only a `route_mode` option: bike roads first / shortest / comfortable | Slope dropped from the design; the bike-lane cell stays empty until the server can estimate it |
| Render Postgres | Free DB expires in 30 days; declared in `render.yaml` it attached itself and broke sign-in while health stayed 200 | Neon Postgres, direct URL (the pooler breaks migrations) |
| Local SQLite for development | Two databases drifted apart | One Neon DB; tests use in-memory SQLite |
| Storing the chosen route's minutes | Forgeable, stale when timetables change | Store the route key, re-resolve on every computation |
| Computing block toggles on the phone | Two formulas, unclear which is right | Server round trip — costs N10 |
| Departure = leaving a 150 m radius | Missed on campuses and large apartment complexes | Also "kept moving": 80 m of movement spread over at least 60 s |
| Departure only from fixes accurate to 50 m | Reported 10-19: after leaving home, only coarse fixes came and the screen stayed on "준비 중" (preparing) | Two coarse fixes in a row more than 1 km from home even after subtracting their error count as moving, without a departure time; after 2 minutes without a usable fix the service asks for high accuracy; the screen says "알람 꺼짐" or "출발 확인 안 됨" instead of guessing "preparing" (2.1) |
| Arrival = entering 50 m | Passing by counted as arriving; a 10 m radius never opened with urban GPS error | 50 m for 2 minutes in Iteration 1, replaced in 2.0 (next rows) |
| Server cron for retraining and route refresh | None on Render's free plan | Route refresh runs as an on-device worker; `train_models` runs daily on GitHub Actions (2.1) |
| Gson with Kotlin default values | Missing JSON keys became null and crashed alarm dismissal after an upgrade | Disk JSON is normalized; CI checks app field names against real server responses |
| numpy for distributions | Extra dependency and image size | Own `distributions.py` (Normal, Empirical, Mixture) |
| Password rules checked in the app | The app's rules drifted from the server's validators | The server checks while typing, with the same validators as sign-up |
| Deciding the day's first alarm on the phone | Lost on reinstall or a new phone; Home and the background workers could disagree | The server stores the switch and returns `alarm_on` / `is_first_alarm` |
| Sending home's coordinates as the origin | The server read it as "not leaving from home" and dropped the prep routine | Send no origin when it is home |
| Place-name search for a home address | Road-name and lot-number addresses weren't found | Complete addresses first, place names as the fallback |
| Arrival state tied to the tracking service | The arrival vanished from the screen when the service stopped | Arrival kept apart from the live position; cleared on new tracking and logout |
| Arrival = 50 m for 2 minutes (Iteration 1) | Indoors, fixes worse than 50 m were dropped and the stay never completed; users stayed on "confirming arrival" | First valid fix within 100 m, with `entered_at` stored (2.0) |
| Prep time with ±5 buttons, a number field and preset chips | Too much on one screen for one number | A time dial read as hours:minutes, shared with the event start time (2.0) |
| "Learning" in place of an unknown probability | Promised a number that waiting alone wouldn't produce; travel spread needs trip records | Say why it is unknown and what would change it (2.0) |
| One list of route candidates capped at 6 in total | The modes shared one cap, and the screen had no per-mode limits to work with | Per-mode lists with their own limits and `fastest_key`; `results` kept for older apps (2.0) |
| Counting LLM calls in the `/tmp` file cache | Found in review: the count resets whenever the free server sleeps or redeploys, so the daily limit wouldn't hold | Count `LlmCall` rows in the database (2.0) |
| Overwriting the plan with `route_failed` when a recompute's route lookup failed | Found on 10-21 while looking into an alarm that didn't ring (its cause is not confirmed): the 15-minute route refresh recomputes before the alarm, and one failed lookup emptied `alarm_at`, so the app would cancel the registered alarm | A recompute keeps the last good plan; only input changes clear it (2.1, PR #4) |
| Learning travel from the current plan's `travel_minutes` | Those minutes already include the correction, so it would be applied twice | Learn from the raw Kakao minutes of the plan in force at the first ring (2.1) |
| Rejecting a whole alarm-log batch when one of its events no longer exists | Found in review: the app would drop the other events' ring, snooze and dismiss records in that batch; the same rule is a suspected cause of lost trip records | Records of a missing event are stored with a null event; another user's event still makes the batch 404 (2.0) |
| "Seen" for the first-run guide kept only on the phone (4.0, first version on 11-11) | It would show the intro again on another phone or after a reinstall | Kept on the account too (decided the same day), with the phone copy as the fallback |
| An unanswered proposal decided 10 minutes before the current alarm (4.0, back-iter4) | Found in review (H3-1): holding 7:40 while proposing 7:15 put the deadline at 7:30, after 7:15 had passed, so the switch went to a past time | Deadline = the earlier of the two times − 10 minutes (`answer_by`), and never a switch to a time less than 1 minute ahead |
| Choosing one of the three options counted as confirming the alarm (4.0, back-iter4) | Found in review (H3-4): the app on `main` picks options but never confirms, so later refreshes would raise "change?" questions nobody sees and a kept time could drift from the alarm on the phone | Choosing an option clears the own time and proposal without confirming |
| `PATCH profile` saving every field (4.0, back-iter4) | Found in review (H4-1, H4-2): a guide-seen `PATCH` could put back an old home sent at the same moment, and two quick guide `PATCH`es could null each other | Save only the fields sent, under a row lock |
| Throttle records in the static-map cache (4.0, back-iter4) | Found in review (X-1): map images evicted throttle records at random, so "5 per hour" limits restarted from zero | A separate file cache for throttles |

#### 2.2.9 Changed in Iteration 5

Sections 2.1–2.2.8 describe the system through the Iteration 4.3 baseline. Where the Iteration 5
code makes them wrong, 6.0 corrects them in place (the live position, the data model, the Trip tab)
and points here. Iteration 5 changes are listed here; the design-pattern details are in 2.3. The
Iteration 5 changes were first merged on `main` `38b3a69` (11-30), with the later app and server work
on `main` `8744879` (checked 12-04), four app commits after it (`839b2ac`, checked 12-11) and
`09d2f47` (12-12, app and server, checked 12-13; below) and `d32ea2e` (12-13, app only, the evaluated build).
Server-first deployment was required because the app no longer sends coordinates.

| Build | Version | Status |
| --- | --- | --- |
| Server, `main` `839b2ac` | 0.23.0 (`APP_VERSION`) | Runs on the shared server, deployed 12-02; `/api/health` reported 0.23.0 on 12-04. No server code changed after `8744879` (`d143bd1` changes one test file only). ⏳ TBD: whether the shared server runs `fc9021e` (`PROMPT_VERSION` 6, 12-03) or only `c96f481`; both report 0.23.0 (Render deploy log, Park Junha) |
| Server, `main` `09d2f47` | 0.23.0 (not bumped) | Adds `POST auth/me/delete` (`accounts/views_delete.py`), no migration. Earlier on 12-13 the shared server answered 404 to `POST auth/me/delete` while an existing endpoint answered 401; later on 12-13 it answered 401 while an unknown path answered 404, so it was redeployed with it. `/api/health` still reports 0.23.0, so it can't tell the two server builds apart |
| App, beta APK | 0.19.0, versionCode 20 | The version was set in `19bd1ba` (12-02); the beta from 12-07 uses an APK with this version |
| App, `main` `839b2ac` | 0.19.0, versionCode 20 (not bumped) | Four app commits after `8744879` change screens without a version bump, so the beta APK and `main` share a version but not their code. Final evaluated build: `d32ea2e` (team decision, 12-13) |
| App, `main` `09d2f47` | 0.19.0, versionCode 20 (not bumped) | A fifth commit, again without a version bump (below). Until the shared server had the endpoint (later on 12-13), a build from `09d2f47` couldn't delete accounts: the 404 shows "아직 지원하지 않는 기능이에요…" and nothing is deleted. Its other changes need nothing new from the server |
| App, `main` `d32ea2e` | **0.19.2, versionCode 22** | The evaluated build and the submitted APK (12-13): the place picker change (below) and the first version bump since `19bd1ba`. Its build comment lists 0.19.1 (versionCode 21) for builds of `09d2f47`, which no commit sets |

| Area | Change | Commits |
| --- | --- | --- |
| Location privacy (on-device location) | The app decides departure and arrival on the phone and uploads observations without coordinates. The server accepts coordinate-free observations, and a migration deletes the stored observation coordinates while keeping home, chosen destinations, origins and alarm records. The app also stopped calling `routes/live`, so no position is sent while moving (`EventRepository.liveRoute` returns no route) | `3ad4929`, `0f8f2ef` |
| Event completion | An event counts as completed after a GPS arrival or a confirmed manual arrival, even one before the start, and never just because the start passed. A manual arrival more than 100 m from the destination is stored as `arrival_position=far`: it appears in the report but is left out of buffer learning | `96285ae`, `43369bf`, `cf66d96`, `0f8f2ef` |
| Open trips | `close_open_trips` closes trips with no arrival by start + 1 h as "arrival not confirmed" (`Event.trip_closed_at`), just before the nightly training | `6b0ea77`, `b2908cb` |
| Quick picks | The three risk options are spread at least 5 minutes apart, and the app keeps their names | `b71ee84`, `cb33731` |
| Restore the recommendation | Also clears the stored risk level, so the profile's default comes back | `4840430` |
| Fare-aware route | A transit route up to 5 min slower and at least ₩500 cheaper is recommended (`recommended_key`, `fare_saving`) | `ad1328b`, `ba66da3` |
| Car routes | Two car routes: `car` (recommended) and `car:distance` (shortest) | `b37ff4e` |
| Late causes | `wake_late` ("늦게 일어남") added | `c86077a` |
| Morning late warning (AT-20, US-17) | When the morning prep runs late, the phone recomputes the on-time probability and notifies if it drops by 10 points or more | `7df5fd7` |
| App structure | `AppContainer`, repository interfaces, feature ViewModels (2.3.4); `HomeNavigation` owns the screen stack and back paths; confirm, save and edit actions pinned outside the scroll area; trip progress moved into the alarm screen; morning-routine entry on Home (Home's pinned buttons became one + button in `26efed3`, below) | `3ad4929`, `0f8f2ef` |
| Onboarding back navigation | ✅ Fixed: Back in setup and the first-run guide now returns to the previous step instead of marking a step as skipped or closing the guide; not yet checked on a physical phone | Source change recorded; device check pending |
| Server structure | Strategy, Chain of Responsibility, Factory (2.3.1–2.3.3) | `43bb75d`, `061d6c3`, `70ee14d`, `8e424be` |
| Errors and tokens | Django REST framework default messages in 해요체; refresh-token rotation recorded; 0.21/0.22 API contract checks | `f81ed81`, `4925cfa`, `284a209`, `27e7b13`, `35eb67c` |
| Telemetry and evaluation | `telemetry_daily` (QA accounts excluded from learning and counts), `beta_summary`, `eval_learning_baseline`, `eval_weekly_summary` (Testing, Iteration 5, sections 5 and 9); the app version on users, events, trip observations and alarm logs (`registration_app_version`, `creation_app_version`, `app_version`). Request time stays total time: the external-API time (`upstream_ms`) asked for in the Beta Testing Plan 1.3 was planned but not implemented (2.2.7) | `bda0e72`, `6a559dc`, `b658276`, `815f340`, `c3ea88f` |
| Groups (rooms) | Dropped from the schedule; the entry in Me is removed. The earlier code and contract are kept as a record and not shipped as a feature | `0f8f2ef` |
| Text size | The remaining 51 places under 12 sp raised to 12 sp (N31) | `894785f` |

**After the alpha test (11-30).** Server 0.23.0 (`c96f481`, 12-01) and app 0.19.0, versionCode 20
(`19bd1ba`, 12-02), merged on `main` `58cd5f8` (12-03). Every server change only adds fields and
optional values: an 0.18.0 app works unchanged against 0.23.0, and 0.19.0 uses the new `scope` and
`weekdays` only when `/api/health` reports 0.23.0 or later (`ServerVersion.isAtLeast`), because an
0.22.0 server would silently ignore `scope` and still answer 200. Server first, then the app.
Notes: `docs/iter5/alpha-feedback-server.md`, `alpha-feedback-app.md`, `late-alarm.md`.
As of 2026-12-04, `main` `8744879` and `/api/health` on the shared server report 0.23.0.

| Area | Change | Commits |
| --- | --- | --- |
| Ringing | The alarm sound and vibration come from a foreground service started by the `AlarmManager` receiver, not from the alarm screen. The alarm therefore rings even when the full-screen (lock-screen) permission is off, and its notification carries "끄기" and "5분 뒤 다시". The screen, when it can open, shows the time this alarm actually rang. Opening the app while an alarm sounds shows the ringing screen | `03e9423`, `7411b6a`, `70b2dbf`, `a32e1c6` |
| Lock-screen permission | Asked in the first-run permission step; a Home banner when it is off; explained in Me › 알림·권한. Android lets the app only open the setting | `4e36c22` |
| Late alarm | `AlarmPlan.last_depart_at` = start − expected travel (mean of the travel distribution, rounded up; no buffer, no τ quantile), null when the plan can't be computed. The phone sets one more device alarm there, only when it is at least 1 minute after the wake-up alarm; if no departure, arrival or "안 가요" is seen by then it rings "지금 나가도 늦어요" (no snooze). Logged as `AlarmLog.kind = late_fired`, never `fired`/`dismissed`, so prep learning and the wake statistics don't count it | `4266eb4`, `f74c9d8`, `2491d60` |
| Transit candidates | No cap (`CANDIDATE_LIMITS["transit"] = None`): every merged route of the one Kakao response. A new field `extra` is true beyond the 7 main ones (`TRANSIT_MAIN_COUNT`) and for routes much slower than the fastest; the `extra: false` list equals the former 7-cap list. `extra` routes never become `recommended_key` or `fastest_key`, take a comparison badge only on a tie, and get no live arrivals. The app shows them under "더 보기 (N개)" | `d154711`, `a23eeed`, `06c24ef`, `0afdea0` |
| Alarm time of a repeating event | `PUT …/alarm/time` and `DELETE …/alarm/time?scope=following` apply to this and later occurrences, keeping the same lead before the start; the lead is stored on the rule (`EventRecurrence.alarm_lead_minutes`, `alarm_lead_from`) and applied to occurrences created later. No `scope` or `this` = this occurrence only | `e343f67`, `7404f53` |
| Routine weekdays | `RoutineBlock.weekdays` (Mon = 0 … Sun = 6, default every day). A block is in an event by its explicit per-event choice, otherwise if it is included by default and the event's weekday is listed (`RoutineBlock.included_on`, used by the alarm computation and `GET events/{id}/blocks`) | `e4aab61`, `3c0aced` |
| Alarm detail and controls | Four tiles (일정 수정 · 준비 항목 · 안 가요 · 일정 삭제) instead of pinned bottom buttons; fixed-size evidence boxes (their source line was dropped in `acc2714`, below), content no wider than 600 dp; the hour wheel flips AM/PM across 11↔12; check marks drawn, not the "✓" glyph | `b1a4641`, `3c25f6a`, `b9f3a2f` |
| Weekly summary | `PROMPT_VERSION` 6 after the human rating of 12-02 (section 2.2.6) | `fc9021e` |

| Migration | Content |
| --- | --- |
| `planning.0016` | `AlarmPlan.last_depart_at`, null |
| `observations.0009` | `late_fired` added to the alarm-log kinds (no database change) |
| `events.0019` | `EventRecurrence.alarm_lead_minutes`, `alarm_lead_from`, null |
| `routines.0002` | `RoutineBlock.weekdays`, database default `[0..6]` |

Iteration 5 migrations from before the alpha test, missing from this table until 6.0:

| Migration | Content | Commit |
| --- | --- | --- |
| `accounts.0010` | `User.registration_app_version`, database default `''` | `bda0e72` |
| `events.0017` | `Event.creation_app_version`, database default `''` | `bda0e72` |
| `events.0018` | `Event.trip_closed_at`, null (set by `close_open_trips`) | `6b0ea77` |
| `observations.0007` | `AlarmLog.app_version`, `TripObservation.app_version`, database default `''` | `bda0e72` |
| `observations.0008` | Erases every stored `TripObservation` coordinate (no reverse operation) and replaces the check "GPS has a location" with "GPS has accuracy and distance" | `0f8f2ef` |

The latest migration per app on `main` `839b2ac`, unchanged on `09d2f47` (no migration): `accounts.0010`, `common.0001`, `events.0019`,
`observations.0009`, `planning.0016`, `prediction.0001`, `reports.0002`, `routines.0002`,
`routing.0002`, `support.0001`.

**After `8744879` (12-06 – 12-12).** Four app commits by Kim Sooyeon, on `main` `839b2ac`. There is
no server change (one server test file) and no version bump. The code comments trace them to user
requests of 12-05 and 12-09 and to beta feedback of 12-10. A fifth commit by Kim Sooyeon followed,
`09d2f47` (12-12, "beta testing feedback on setup, settings and headers").
It changes the app and adds one server endpoint, again without a version bump or migration; its
comments cite user feedback of 12-12, the alpha test and Google Play's account-deletion requirement.
Its server part was missing on the shared server earlier on 12-13 (404 to `POST auth/me/delete`) and is there
later that day (version table above). A sixth commit by Kim Sooyeon, `d32ea2e` (12-13, "home setting ui fixed"),
now the head of `main` and the evaluated build, changes only the place picker and raises the app to 0.19.2
(versionCode 22); CI run 49084030516 passed all four jobs on it.

| Area | Change | Components | Commits |
| --- | --- | --- | --- |
| Tabs | The Trip tab (이동) is removed: three tabs, 홈 · 리포트 · 내 정보, each with its own stack as before. `AppRoute.Trip`, `AppTab.TRIP` and the `TripTabScreen` composable are deleted, and the trip is followed on ④. The file `ui/trip/TripTabScreen.kt` stays for the "가는 길" card (`TripItineraryCard`), which ④ shows before leaving. `TripViewModel` still loads that card's stops; `HomeViewModel.loadTripPlan` has no caller left | `AppRoute`, `AppTabBar`, `MainActivity`, `TripTabScreen.kt` | `26efed3` |
| Home actions | The buttons pinned under the list ([이 알람 확인] while the next alarm was unconfirmed, [아침 루틴] and [+ 일정 추가]) become one round + button at the bottom right (56 dp). Tapping it opens 아침 루틴 and 일정 추가 above it over a dark scrim; a choice, the scrim or back closes it. The list gets extra bottom padding so the button doesn't cover the last row | `HomeScreen` (`HomeSpeedDial`, `SpeedDialItem`) | `26efed3` |
| Coachmark | Lights the next-alarm card (or its empty state) and the + button. The Trip-tab ring and bubble are removed, and the + bubble now names both events and the morning routine | `CoachmarkLogic`, `HomeCoachmark`, `AppTabBar` | `26efed3` |
| Alarm confirmation | [이 알람 확인] is gone from Home (`26efed3`) and from ④'s alarm card (`acc2714`; the 12-09 note says its purpose was hard to understand). An alarm is now confirmed only through the alarm confirmation sheet after creating, by setting an own time, or by answering a proposal. Per the code comment, an unconfirmed alarm still rings and quietly follows a changed recommendation. `POST events/{id}/alarm/confirm` is still called from the confirmation sheet | `HomeScreen`, `AlarmDecisionScreen` (`AlarmCard`), `MainActivity` | `26efed3`, `acc2714` |
| ④ evidence and map | The prep · travel · buffer boxes hold only the name and the minutes, with 8 dp padding and 2 dp between lines. The source line under the minutes (for example "고정 예상 · 기록 20회로 보정") is dropped because it folded to three lines in a narrow box; the card's i explains the method. The purple line's caption under the map is dropped, because the faster-route card above says the same | `AlarmDecisionScreen` (`EvidenceMetric`), `RouteMapCard` | `26efed3`, `d143bd1`, `acc2714` |
| Event form | Form fields are shorter: line heights fitted to the text (label 16 sp, value 20 sp) and 10 dp vertical padding. The repeat weekdays always fit one row: the label moves above, and seven equal cells (48 dp high, a 36 dp chip) replace the 48 dp-wide wrapping row of 11-28, which had folded to two lines | `JitForm` (`JitFieldCard`), `AddEventScreen` (`RepeatDaysRow`) | `acc2714` |
| Route choice (⑬) | Each card says where to board and where to transfer (beta feedback, 12-10). The selected card draws a vertical stop timeline: origin → boarding stop with the line chip and stop count and minutes → alighting stop → "환승 · " transfer stop … → destination. Rides are solid lines in the line's color, walks are gray dotted lines with their minutes. Other cards show one line, "X에서 승차 · Y 환승". Stop names come from the `stops` the server already sends on each ride segment (first = boarding, last = alighting); subway names get "역". A bus stop count is shown only when an intermediate stop is listed. If any ride has no stop names, the older step list is drawn. No real-time arrivals on this screen (decided 12-10). No server change | `RouteChoiceLogic` (`stopTimeline`, `boardingSummary`, `stopName`, `stopCount`), `RouteChoiceScreen` (`StopTimeline`, `BoardingSummary`); JVM `RouteStopTimelineTest` | `839b2ac` |
| Tests | The wheel sheets expose their test tags as resource ids for UI Automator, and the device and JVM tests follow the new Home, tabs and ④. A server report test now counts days in UTC like its fixture; it failed in CI on 12-06 when run between 0 and 9 KST | `TimeWheel` (`WheelSheetFrame`), `backend/apps/reports/tests/test_reports.py` | `26efed3`, `d143bd1` |
| Account deletion | Me › 설정 ends with a small grey "회원 탈퇴" (at least 48 dp tall). Its screen lists what is erased (events and alarms, saved homes and places, routine, prep and trip records, sign-in and the Kakao and Google links), asks the password again for an account with one (not for a social-only account), needs the check "위 내용을 확인했고, 탈퇴할게요", and posts `POST auth/me/delete` (2.2.5). Only after the server's 204 does the app run `HomeViewModel.logout()` (cancel the phone's alarms, stop tracking, erase local data and tokens, sign out of the social SDKs, cancel background work) and return to sign-in. A wrong password, no network or a server error deletes nothing and stays on the screen; 404 or 405 says "아직 지원하지 않는 기능이에요. 도움말 > 문의하기로 요청해 주세요". The in-app terms (제7조) and privacy notice (3) now point to this screen instead of an inquiry. Server: `AccountDeleteView` (2.2.2), throttle scope `account_delete` (10 per hour) | `DeleteAccountScreen`, `DeleteAccountViewModel`, `AppRoute.DeleteAccount`, `HomeViewModel.openDeleteAccount`, `SettingsScreen` (`onDeleteAccount`), `MainActivity`, `AuthApi.deleteAccount` (`AccountDeleteRequest`), `TermsDocuments`; `accounts/views_delete.py`, `urls.py`, `config/settings/base.py`; `docs/iter5/account-delete-api.md` | `09d2f47` |
| Home address (⑭) | "현재 위치 사용" above the address search (user feedback 12-12: people set the home at home). The screen asks for location permission first if needed and calls the ViewModel whatever the answer. The ViewModel takes a fresh fix (`CurrentLocation.getFresh`, not the 2-minute cache), turns it into an address with `GET places/reverse` (`EventRepository.reversePlace`, which nothing in the app called at `839b2ac`; the request log masks `lat` and `lng`) and selects that address; it never selects bare coordinates. Otherwise the selection is untouched and one line under the button says why, each ending "주소를 검색해 주세요": no permission, approximate location only, no fix, no address for the spot, or a failed lookup. A place the user picks meanwhile wins, and saving waits while locating | `HomeSetupScreen` (`AddEventScreen.kt`), `HomeViewModel.useCurrentLocationForHome` (`HomeSetupState.locating`, `locationError`), `HomeLocationFill` (`HomeLocateFailure`, `HomeLocationMessages`) | `09d2f47` |
| Calendar import | When at least one calendar is linked, "캘린더 변경 · 추가" under the title opens the same calendar switches that were shown only with none linked, so calendars can be added or turned off after the first import ("캘린더 목록 접기" closes them; off while importing). Alpha-test feedback | `CalendarImportScreen` (`pickerOpen`, `LinkPicker`) | `09d2f47` |
| Sign-up and terms | On sign-up and social sign-up, the links under the consent row read "이용약관 · 개인정보 처리" (`TermsDocument.linkLabel`) instead of "… 보기". The social sign-up screen reads "닉네임을 확인하고 약관에 동의해 주세요", its field label is just "닉네임", and the note about returning and same-email accounts is removed | `TermsAgreementRow` (`SignupScreen.kt`), `TermsDocument`, `SocialTermsScreen` | `09d2f47` |
| Headers and Settings text | The shared `ScreenHeader` grows its ‹ from 22 to 30 sp and its title from 14 to 18 sp on every screen that uses it (Settings and its sub-screens, ④, ⑭, calendar, routine, help and others). The sign-up, social sign-up and password-reset headers go from 18 to 26 sp (‹) and 14 to 18 sp (title); the map pick's ‹ from 22 to 30 sp. Settings shortens the unverified-email value to "아직 인증하지 않았어요" and a linked provider to "연결했어요", and drops the notes under the login connections and under "모든 기기에서 로그아웃" | `ScreenHeader` (`AddEventScreen.kt`), `SignupScreen`, `SocialTermsScreen`, `ResetHeader` (`PasswordResetScreens.kt`), `MapTopBar` (`MapPickScreen.kt`), `SettingsScreen` | `09d2f47` |
| Tests | Server: a wrong or empty password keeps the account; deletion leaves no row with a `CASCADE` key to the user; every device's refresh is refused and a held access token gets 401; login failures are cleared and the email can register again; other users are untouched; a social-only account needs no password; 401 without sign-in. JVM: the deletion screen's states and outcomes, including 404 as "not supported", and the current-location results. CI run 48983821869 on `09d2f47` passed all four jobs (backend 3,095 passed, coverage 96.1%; 134 device tests, 1 skipped, 0 failed) | `backend/apps/accounts/tests/test_account_delete.py`, `DeleteAccountViewModelTest`, `HomeLocationFillTest`, `FakeAuthApi.deleteAccount` | `09d2f47` |
| Place picker | A place chosen outside the search list (current location or the map) was shown with a green dot and a "변경" link that cleared the choice; per the code comment it was read as "use this" and tapped instead of save (feedback 12-13). It now looks like a selected search row: the name bold in the accent color with a ✓ on the right; to pick another place, search and tap a result. The 집 button, hidden before while any place was chosen, now stays unless the chosen place is the home (`isSameSpot`). Used by the event form's place fields and the origin sheet. No test added (two test tags, `place_selected_row` and `place_selected`) | `PlacePicker` (`SelectedPlaceRow`), used by `AddEventScreen` and `OriginSheet` | `d32ea2e` |

`09d2f47` also adds the endpoint to the README's Auth row and a stray `cleanup-helper-copy.patch` at
the repository root, a patch of `SettingsScreen.kt` with the same Settings text changes; nothing uses it.

---

### 2.3 Design Patterns

Iteration 5 applied the patterns planned in the full specification to the server's alarm
computation (P40, Jinho Kim, `43bb75d`, `061d6c3`, `70ee14d`, `8e424be`; notes in
`docs/iter5/server-refactoring.md`) and carried out the app refactoring planned in 4.0.2 (0.17.0,
`3ad4929`; notes in `docs/iter5/frontend-architecture.md`). The refactorings change no behavior:

- The whole server suite passed with the same count before and after (2,756 / 2,756), and no
  expected value in a test was edited.
- The alarm baseline evaluation printed byte-identical output before and after, and so did the
  learning baseline evaluation (AT-21, Testing, Iteration 5, 5.1) after the merge.
- `makemigrations --check` reports no change.

On the app side, the ViewModel line coverage rose from 7.3% to 32.6% (target 30%; Testing,
Iteration 5, 4.3).

| Pattern | Where | Problem it solves |
| --- | --- | --- |
| Strategy | `backend/apps/planning/estimators.py`: `PrepSource` and its five subclasses, `PREP_SOURCES` | Five ways to estimate prep time, tried in a fixed order of trust |
| Chain of Responsibility | `backend/apps/planning/alarm_chain.py`: `PlanStep`, nine steps, `COMPUTE_CHAIN`, `PlanContext` | Event → alarm plan in nine steps, any of which may stop with a status |
| Factory | `backend/apps/routing/alternatives.py` | One "faster route now" alternative, built in four shapes for four callers |
| Repository + dependency injection (with Observer) | App: `AppContainer.kt`, `data/repository/*Repository.kt`, the feature ViewModels | Feature ViewModels testable with fake repositories; one screen's change seen by another without shared state |

#### 2.3.1 Strategy — prep-time sources

**Where.** `apps/planning/estimators.py`: the abstract `PrepSource`, the concrete strategies
`GpsPrepSource`, `BlockRecordSource`, `DeclaredRangeSource`, `OnboardingSource` and
`FixedDefaultSource`, their order `PREP_SOURCES`, and the context `PrepInputs`. The entry point
`estimate_prep(...)` keeps its signature and return value.

**Why.** Before P40, `estimate_prep` called a prior function twice (with and without block
records), and that function branched with `if` on "are there blocks?" and "is there an onboarding
answer?". Which source the alarm trusts, and in what order, was spread over three functions. That
order is exactly what a user asks about ("why is my prep 32 minutes?"), and the AT-21 evaluation
has to call the same estimator without a database.

**Alternatives considered.** (1) Keep the `if` chain and add comments: cheapest, but every new
source (for example the snooze-aware prep the beta may need) would touch the shared function.
(2) A lookup table of functions: shorter, but the per-source "can I answer?" rule and the
answer would live apart. (3) One class per source with one method, ordered in a tuple: chosen.

**Roles.**

| Role | Class |
| --- | --- |
| Strategy (interface) | `PrepSource.estimate(inputs) -> PrepEstimate \| None` |
| Concrete strategies | The five sources; each returns `None` when it has no material, which passes the question on |
| Context | `PrepInputs`, built once per estimate. It holds the event, the profile, the chosen blocks, the block records, the GPS samples, and the cached `prior` and `declared` estimates |
| Client | `estimate_prep`, through `_first_estimate(PREP_SOURCES, inputs)` |

```python
class PrepSource:
    """One prep-time source (Strategy). Returns None to pass to the next source."""
    def estimate(self, inputs: PrepInputs) -> PrepEstimate | None:
        raise NotImplementedError

class OnboardingSource(PrepSource):
    def estimate(self, inputs):
        minutes = inputs.profile.onboarding_prep_min
        if not minutes:
            return None
        return PrepEstimate(distribution=dist.Normal(float(minutes), 0.0),
                            block_count=0, source="onboarding", breakdown=[])

PRIOR_SOURCES = (BlockRecordSource(), DeclaredRangeSource(), OnboardingSource(), FixedDefaultSource())
PREP_SOURCES = (GpsPrepSource(), *PRIOR_SOURCES)      # order of trust
DECLARED_SOURCES = PRIOR_SOURCES[1:]                   # what the user declared: filters GPS mornings

def _first_estimate(sources, inputs):
    for source in sources:
        estimate = source.estimate(inputs)
        if estimate is not None:
            return estimate
```

(Comments translated and shortened.)

**Benefits.**

- The order of trust is one line (`PREP_SOURCES`), and the same strategies are reused for two
  other questions:
  - the prior without GPS (`PRIOR_SOURCES`);
  - the user's declared value, which filters out GPS mornings far from it (`DECLARED_SOURCES`).
- `FixedDefaultSource` always answers, so an estimate always exists.
- `PrepInputs` builds the block list once; an event with block records used to read it twice.
- A new source is one class plus a place in the tuple.

#### 2.3.2 Chain of Responsibility — computing an alarm plan

**Where.** `apps/planning/alarm_chain.py`. The handler interface is `PlanStep.handle(ctx)`. The
nine concrete handlers, in `COMPUTE_CHAIN` order, are:

1. `ResolveDestination`
2. `ResolveOrigin`
3. `CheckDistance`
4. `LookupRoute`
5. `ChooseBuffer`
6. `EstimateComponents`
7. `AlarmTime`
8. `RouteFields`
9. `StorePlan`

`PlanContext` holds the shared request, and `run(chain, ctx)` drives the chain.
`services.compute_and_store(event, trigger)`, called by every create, edit, recompute and nightly
refresh, now only calls `alarm_chain.run(COMPUTE_CHAIN, PlanContext(event, trigger=trigger))`.

**Why.** `compute_and_store` was one 110-line function. It resolved the destination, then the
origin, checked the distance, looked up the route, built the distributions, computed the time,
filled the route fields and stored the plan. Along the way it returned early in four places with a
status (`no_home`, `no_place`, `route_failed`, or the previous plan kept). To add a step, or to
check that the route lookup comes after the distance check (so no external call is made for a
too-short trip), one had to read the whole function.

**Alternatives considered.**

- A Template Method on a base class: the steps are fixed, but the early stops would become flags
  between steps.
- A pipeline of plain functions: close, but each function would need its own convention for
  "stop here with this status".
- Chain of Responsibility, where each step either fills the context and returns `None`, or returns
  a plan and stops the chain: chosen, because "stop with a status" is the main thing the steps
  differ in.
- The proposal and own-time state machine (`alarm_control.Control.after_compute`) was deliberately
  **not** moved into a chain. Its steps skip each other with `if/elif`, so a chain would need skip
  markers between handlers and would read worse.

**Roles.**

| Role | Class |
| --- | --- |
| Handler | `PlanStep.handle(ctx) -> AlarmPlan \| None` |
| Concrete handlers | The nine steps. A stopping step calls `ctx.stop(status)`, which still stores the plan (so its history and the proposal rules run as before) |
| Request | `PlanContext`: event, trigger, profile, the plan fields being filled (`defaults`), destination, origin, route, buffer, prep and travel |
| Client | `services.compute_and_store` |

```python
class PlanStep:
    """None → next step; a returned plan stops the chain."""
    def handle(self, ctx: PlanContext) -> AlarmPlan | None:
        raise NotImplementedError

class ResolveOrigin(PlanStep):
    def handle(self, ctx):
        ctx.origin = ctx.event.resolve_origin(ctx.profile)
        if ctx.origin is None:
            return ctx.stop(AlarmPlan.Status.NO_HOME)
        return None

COMPUTE_CHAIN = (ResolveDestination(), ResolveOrigin(), CheckDistance(), LookupRoute(),
                 ChooseBuffer(), EstimateComponents(), AlarmTime(), RouteFields(), StorePlan())

def run(chain, ctx):
    for step in chain:
        plan = step.handle(ctx)
        if plan is not None:
            return plan
    raise AssertionError("the alarm plan chain returned no plan")
```

**Benefits.** The order is visible in one tuple, and the module's docstring documents it as a
table. Each step can be tested alone with a hand-made `PlanContext`. The refresh paths that
recompute without a new route lookup (`refresh._refresh`, `_remix`) have five skip reasons of the
same shape, so they can become a second chain later.

#### 2.3.3 Factory — the "faster route now" alternative

**Where.** `apps/routing/alternatives.py`, in the routing app, which does not import `planning`.
It builds one alternative in four shapes:

| Function | Product | Client |
| --- | --- | --- |
| `faster_transit`, `attach_faster` | The route response's `alternative` | `clients.resolve_route` |
| `plan_fields`, `blank_plan_fields` | `AlarmPlan.alt_route_*` | `alarm_chain.RouteFields`, `services._blank_fields` |
| `live_candidate` | A candidate for switching routes on the way | `planning.live_switch.assess` |
| `live_route` | `POST /api/routes/live` `route` | `events.views.RouteLiveView` |

The last two products serve `routes/live`, which the server still answers but the app hasn't called
since `3ad4929` (11-28).

**Why.** The alternative is produced in one place (the fastest transit candidate in the same Kakao
response), but four callers each built their own dict. The field names, and the rule for "there
is an alternative", drifted between files. One subtle rule matters a great deal: the difference in
minutes must compare two raw Kakao values. If a caller subtracts the alternative's raw minutes
from the plan's learned `travel_minutes`, it gets a wrong "faster by".

**Alternatives considered.** A single `Alternative` class with four `to_*()` methods. Rejected
because the "is there one?" rule differs per caller on purpose: the plan fields need
`faster_minutes > 0`, while the live candidate needs raw minutes. Merging the rules could change
results for hand-made routes. Separate creation functions keep each caller's rule as it was.

```python
def faster_transit(chosen: dict, fastest: dict) -> dict | None:
    """The faster candidate, or None. Both minutes are raw Kakao values."""
    if fastest["key"] == chosen["key"]:
        return None
    faster_by = chosen["minutes"] - fastest["minutes"]
    if faster_by <= 0:
        return None
    return {"key": fastest["key"], "label": transit_label(fastest["key"]),
            "faster_minutes": faster_by, "path": fastest.get("path") or [],
            "minutes": fastest["minutes"], "mode": fastest.get("mode") or "",
            "segments": fastest.get("segments") or []}

def plan_fields(route: dict) -> dict:
    alt = route.get("alternative") or {}
    faster = alt.get("faster_minutes")
    if not alt.get("key") or not faster or faster <= 0:
        return blank_plan_fields()      # overwrite: no stale alternative survives a recompute
    return {"alt_route_key": alt["key"][:120], "alt_route_label": (alt.get("label") or "")[:120],
            "alt_faster_minutes": faster, "alt_route_path": alt.get("path") or []}
```

**Benefits.** Every shape of the alternative is created in one module, next to the rule for
computing "faster by". The old private names (`services._alternative_fields`,
`clients._with_alternative`, `clients._transit_label`) remain as aliases, so no caller broke. No
extra Kakao call is made: `attach_faster` only reads the candidate list the lookup already
returned.

#### 2.3.4 Repository and dependency injection, with Observer — the app's feature ViewModels

**Where.**

- `APP/.../AppContainer.kt` is a hand-written DI container.
- Repository interfaces sit in `data/repository`: `AlarmDecisionRepository`,
  `TripPlanRepository`, `EventEditorRepository`, `MeRepository`, `AccountActions`. Each has a
  production implementation (`EventAlarmDecisionRepository`, `EventTripPlanRepository`, …).
- The feature ViewModels are `AlarmDecisionViewModel`, `TripViewModel`, `EventEditorViewModel`
  and `MeViewModel`, each with a JVM test of the same name. _`DeleteAccountViewModel` (`09d2f47`)
  is outside this pattern: `MainActivity` makes it with `viewModel()`, and its one call is a
  constructor function whose default is `ApiClient.auth.deleteAccount`, not a repository from
  `AppContainer` (its JVM test passes a fake function)_

**Why.** This is the refactoring planned in 4.0.2. `HomeViewModel` held about 30 `StateFlow`s for
nearly every screen, and it called `ApiClient` directly for sign-out, learning reset, inquiries
and route history. It could not be tested by state transition, and ViewModel coverage was 7.3%
against 30%.

**Alternatives considered.**

- Hilt was not used. The app already used constructor injection and had test interfaces for its
  APIs, so a plugin and generated code would add build complexity without adding capability.
- A manual `AppContainer` gathers creation and lifetimes in one place.
  `homeRepositories()` builds a fresh set of repositories per sign-in, with the offline cache
  owned by that account. Nothing from the previous account is reused.

**Roles.**

| Role | Class |
| --- | --- |
| Repository (interface) | e.g. `AlarmDecisionRepository`: `plan`, `options`, `choose(tau)`, `custom(alarmAt)`, `revert` |
| Concrete repository | `EventAlarmDecisionRepository(events)`; tests pass a fake |
| Injector | `AppContainer.homeRepositories()` |
| Subject / observer | `TripPlanRepository.changes` (a `SharedFlow`) is the subject. `HomeViewModel.onRouteChanged` publishes a route change, and `TripViewModel` collects it and drops its stale stop cache |

```kotlin
interface AlarmDecisionRepository {
    suspend fun plan(eventId: Long): EventRepository.Result<AlarmPlanView>
    suspend fun options(eventId: Long): EventRepository.Result<RiskOptionsView>
    suspend fun choose(eventId: Long, tau: Double): EventRepository.Result<AlarmPlanView>
    suspend fun custom(eventId: Long, alarmAt: String): EventRepository.Result<AlarmPlanView>
    suspend fun revert(eventId: Long): EventRepository.Result<AlarmPlanView>
}

class AppContainer(context: Context) {
    val tokenStore = TokenStore(context.applicationContext)
    fun homeRepositories(): HomeRepositories {
        val cache = OfflineCache(appContext, tokenStore.email)   // owner fixed at sign-in
        val events = EventRepository(cache = cache)
        ...
        return HomeRepositories(..., trips = EventTripPlanRepository(events),
            alarmDecisions = EventAlarmDecisionRepository(events), ...)
    }
}

interface TripPlanRepository {
    data class Change(val eventId: Long, val plan: AlarmPlanView?)
    val changes: Flow<Change>          // observed by TripViewModel
}
```

**Benefits.**

- Each feature ViewModel is tested with fakes. The tests cover duplicate requests, late
  responses after a newer request, offline copies, retry, cancellation and blocking after logout
  (`TripViewModelTest`, `AlarmDecisionViewModelTest`, `EventEditorViewModelTest`,
  `MeViewModelTest`). ViewModel coverage is 32.6%.
- Screens no longer copy each other's state: a route change reaches the trip screen through the
  repository's flow. Since `26efed3` (12-06) that is ④'s "가는 길" card, as the Trip tab was removed.

**Still open.** The split is partial. The alarm detail and proposals, the event form with route
choice, and parts of Me and settings are still in `HomeViewModel` (5,768 lines on `main`
`38b3a69`; 5,806 on `8744879` and unchanged on `839b2ac`; 5,853 on `09d2f47`, which adds the
current-location home and the account-deletion entry). Its public methods are kept, so the screens did not change.

#### 2.3.5 Other patterns in the code

| Pattern | Where |
| --- | --- |
| Observer | `StateFlow` from every ViewModel to its Compose screen; `TripLiveState` |
| Polymorphism over distributions | `Distribution` → `Normal`, `Empirical`, `Mixture` (`planning/distributions.py`) |
| Strategy with a guaranteed fallback | The weekly summary: the LLM answer if `check_text` accepts it, otherwise the template sentence (`reports/summary.py`) |
| Adapter | DTO → screen-state mappings (`ReportMapping`, `RiskOptionsMapping`) |

#### 2.3.6 The plan of 4.0.2 and what was done

| Planned (4.0.2) | Done in Iteration 5 |
| --- | --- |
| Split `HomeViewModel` by feature | Partly: Trip, AlarmDecision, EventEditor and Me have their own ViewModels; the rest is still in `HomeViewModel` (2.3.4) |
| Move the direct `ApiClient` calls behind repositories | ✅ `AccountActionsRepository` (sign out everywhere, learning reset, inquiry, route history) |
| An Observer "changed" flow instead of one ViewModel calling into another | ✅ for route changes (`TripPlanRepository.changes`); a saved event still reloads Home inside `HomeViewModel` |
| Rerun the tests and measure ViewModel coverage | ✅ JVM 1,783 and device 107 tests passed; ViewModel 32.6% (target 30%) |
