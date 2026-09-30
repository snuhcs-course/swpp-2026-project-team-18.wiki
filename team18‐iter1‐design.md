# JustInTime — Design Documentation

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-09-30 | Iteration 1. The system as of 0.9.0 |

---

## 1. System Architecture

```mermaid
flowchart LR
  subgraph phone [Android app]
    ui["Compose screens"] --> vm["ViewModel"] --> repo["Repository"]
    repo --> local["Room cache · SharedPreferences"]
    platform["Alarm · trip tracking · workers"] --> repo
  end
  repo -->|"HTTPS + JWT"| api["Django + DRF<br/>Render (Docker)"]
  api --> db[("Neon Postgres")]
  api --> kakao["Kakao<br/>routes · places · reverse geocoding · static maps"]
  api --> seoul["Seoul subway · bus<br/>real-time arrivals"]
```

| Part | Stack |
| --- | --- |
| App | Kotlin, Jetpack Compose, minSdk 34 / targetSdk 37, Retrofit + Gson, Room, WorkManager |
| Server | Python, Django 5.2, Django REST Framework, SimpleJWT, gunicorn |
| Database | Neon Postgres — one database for development and deployment; tests use in-memory SQLite |
| Hosting | Render free plan, Docker, Singapore. Sleeps after 15 min idle |
| CI | GitHub Actions: backend tests · app–server contract check · app tests + lint + build |

**Principles**

- **The server computes every alarm.** The app caches and displays. One formula in one
  place, so there is never a question of which side is right.
- **The app never calls external APIs.** A key shipped in an APK can be extracted, so the
  server proxies, throttles and budgets calls (Kakao's free quota is 1,000 per day).
- **No movement traces.** Only the fix that decided a departure or arrival is stored.
  The server does not keep the live route or the positions sent while moving.
- **No invented numbers.** Without evidence a value stays blank and the screen says why.

---

## 2. Components

### 2.1 App

```
ui/              Compose screens
  ↑ StateFlow  ↓ actions
HomeViewModel · AuthViewModel
  ↓
data/repository  → data/remote (Retrofit) · data/local (Room cache, SharedPreferences)
domain/model     pure calculations — progress, ETA, lateness outlook, map camera — JVM-tested
alarm/           setAlarmClock, full-screen alarm, re-registration after boot, update, clock change
sensing/         TripTrackingService (foreground, location) and TripGeofence (departure/arrival)
background/      workers — observation upload, plan sync (6 h), route refresh (15 min, events within 3 h)
```

- Dependencies point one way: ui → ViewModel → repository → remote/local. The platform
  packages use repositories directly because they must run without a screen.
- Navigation is a small stack held by the ViewModel, not Navigation Compose. There is no
  DI framework yet.

### 2.2 Server

| Django app | Responsibility |
| --- | --- |
| `accounts` | User (email login), Profile (home, prep time, default τ), sign-up, JWT |
| `events` | Event, Place, EventTag, calendar import; place search, static maps, route candidates, live route |
| `planning` | AlarmPlan and the alarm computation (`compute_and_store`), distributions, estimators |
| `routing` | Kakao client, Seoul real-time arrivals, RouteCorrection |
| `routines` | Routine blocks, per-event selection, block observations |
| `observations` | Departure and arrival observations |
| `prediction` | Learning from observations (`manage.py train_models`) |
| `reports` | Weekly report and calibration, derived from observations |

Calls go `events` → `planning` → `routing`. Every view is scoped to the requesting user.

### 2.3 Data flow

1. The app creates or edits an event. The server stores it and runs `compute_and_store`:
   route from Kakao → prep and travel distributions → τ-quantile → `AlarmPlan`, returned
   with the event. Listing events never triggers a computation (Kakao quota).
2. The app caches the response in Room and registers the next 7 days of alarms (up to 20)
   with `setAlarmClock`.
3. Dismissing the alarm starts the morning session (one tap per block) and trip tracking:
   30 s low-power fixes while at home, 10 s high-accuracy fixes in transit.
4. While moving, the app posts its position every minute and draws the fastest route from
   there. The server answers without storing either.
5. Departure, arrival and block durations are queued on disk and uploaded in batches.
6. Block observations feed the next computation directly. Route corrections update when
   `train_models` runs.

---

## 3. Data Model

```mermaid
erDiagram
  User ||--|| Profile : has
  User ||--o{ Event : owns
  Place |o--o{ Event : "destination of"
  EventTag |o--o{ Event : "sets tau of"
  Event ||--o| AlarmPlan : "computed into"
  User ||--o{ RoutineBlock : defines
  Event ||--o{ EventBlockSelection : uses
  RoutineBlock ||--o{ EventBlockSelection : "chosen in"
  RoutineBlock ||--o{ BlockObservation : "timed by"
  Event ||--o{ TripObservation : "depart or arrive"
```

| Entity | Key fields | Rules |
| --- | --- | --- |
| Profile | home lat/lng, prep minutes from onboarding, default τ 0.90 | Home coordinates both or neither; outside Korea rejected. A new home or prep time recomputes up to 50 future events |
| Event | title, start, place, tag, τ override, route key, origin (optional) | τ = override → tag → profile. Only the chosen **route key** is stored, never its minutes |
| EventTag | key, default τ | class 0.90 · exam 0.99 · presentation 0.98 · train/flight 0.99 · part-time 0.95 · meetup 0.85 |
| Place | name, lat/lng, Kakao place id | Shared across users |
| AlarmPlan | status, alarm/depart/arrive times, prep/travel/buffer minutes, τ used, on-time probability + basis, route path, faster alternative | One per event. Status `ok` · `no_home` · `no_place` · `route_failed`; times required when `ok` |
| RoutineBlock | name, min/max minutes, precondition, drop cost, parallelizable, included by default | Name unique per user; precondition cycles rejected |
| EventBlockSelection | event, block, checked | Which blocks this event needs |
| BlockObservation | block, event, duration, slack at block start, `client_uuid` | Unique on (user, `client_uuid`), so resends add no rows |
| TripObservation | kind (depart/arrive), time, lat/lng, accuracy, distance, dwell, `client_uuid` | Same uniqueness. One fix per decision, no trace |
| RouteCorrection | route signature, mode, hour, weekday type, factor, sd, sample count | Shared across users; an empty signature is the global correction. Written by `train_models` |

---

## 4. API

Everything is under `/api/`, with `Authorization: Bearer <access>` except health,
sign-up and token endpoints.

| Area | Endpoints |
| --- | --- |
| Auth | `POST auth/register` · `POST auth/token` · `POST auth/token/refresh` · `GET auth/me` |
| Profile | `GET` `PATCH` `PUT profile` |
| Events | `GET` `POST events` · `GET` `PATCH` `DELETE events/{id}` · `POST events/{id}/recompute` · `POST events/import` · `GET events/tags` · `GET` `PUT events/{id}/blocks` |
| Places | `GET places/search` · `GET places/staticmap` · `GET places/reverse` |
| Routes | `GET routes/candidates` · `POST routes/live` (current position, while moving) |
| Observations | `POST observations/batch` · `GET observations` |
| Routines | `GET` `POST routines/blocks` · `GET` `PATCH` `DELETE routines/blocks/{id}` · `POST routines/observations/batch` |
| Reports | `GET reports/weekly` · `GET reports/calibration` |
| Health | `GET health` — version and real-time availability |

Errors are `{"error": {"code", "message", "details"}}`. Another user's id returns 404,
not 403. Batch uploads are idempotent on `(user, client_uuid)` because the app resends
records queued while offline.

---

## 5. Alarm Computation

```
τ         = event override → event type → profile (0.90)
prep      = checked blocks: declared range → sd = (max − min) / 4, blended with observations by n / (n + 5)
            else the onboarding answer, else 30 min. None if the event has its own origin
travel    = Kakao minutes × RouteCorrection factor, sd from the correction (0 if none)
q         = τ-quantile of (prep ⊕ travel)
alarm     = start − 10 min buffer − q
P(on time) = cdf(q + 10) only when prep and travel both have variance, else null + reason
```

- τ is applied **once, after** combining the distributions. Adding two 0.9 quantiles
  would mean about 0.99 joint confidence and wake the user far too early.
- Normal + Normal is combined analytically; anything else uses Monte Carlo with 2,000
  samples and a fixed seed, so the same input always gives the same alarm.
- Kakao returns one `totalTime` with no variance. Until route corrections carry a spread,
  most plans show the probability as "learning".

---

## 6. What We Tried

| Tried | Result | Now |
| --- | --- | --- |
| `setExact`, `setExactAndAllowWhileIdle` | Delayed under Doze; the latter has a 9-min floor | `setAlarmClock` — fires through Doze and shows the system alarm icon |
| `startActivity` alone for the ringing screen | Blocked by background-launch limits | Full-screen-intent notification plus `startActivity` |
| Kakao routes as a source of variance | Measured: one point estimate, no delay, headway or interval | The spread must come from our own observations |
| Kakao bicycle routes for slope and bike-lane share | Not in the response (distance, time, guidance, 2-D points). Only a `route_mode` option: bike roads first / shortest / comfortable | ⑬-d's slope and bike-lane figures need another source or must go |
| Render Postgres | Free DB expires in 30 days; declared in `render.yaml` it attached itself and broke sign-in while health stayed 200 | Neon Postgres, direct URL (the pooler breaks migrations) |
| Local SQLite for development | Two databases drifted apart | One Neon DB; tests use in-memory SQLite |
| Storing the chosen route's minutes | Forgeable, stale when timetables change | Store the route key, re-resolve on every computation |
| Computing block toggles on the phone | Two formulas, unclear which is right | Server round trip — costs N10 |
| Departure = leaving a 150 m radius | Missed on campuses and large apartment complexes | Also "kept moving" — 80 m within 60 s |
| Arrival = entering 50 m | Passing by counted as arriving; a 10 m radius never opened with urban GPS error | 50 m for 2 minutes |
| Server cron for retraining and route refresh | None on Render's free plan | Route refresh runs as an on-device worker; `train_models` still runs by hand |
| Gson with Kotlin default values | Missing JSON keys became null and crashed alarm dismissal after an upgrade | Disk JSON is normalized; CI checks app field names against real server responses |
| numpy for distributions | Extra dependency and image size | Own `distributions.py` (Normal, Empirical, Mixture) |

---

## 7. Verification

- Backend: 717 pytest tests (in-memory SQLite, no external calls) and 8 HTTP suites
  against a live local server
- App: 487 JVM unit tests in 46 files, lint, build
- CI runs all three on every push and pull request, with no secrets
- Alarm, reboot and trip tracking checked end to end on the emulator. Physical-device
  checks have not started (AT-24)

---

## 8. Next Iteration (Iteration 2, due 10/23)

| # | Work | Why |
| --- | --- | --- |
| 1 | Record the wake time at dismissal (AT-25) and add event editing (AT-26) | Iteration 1 tasks still open. Today a wrong event has to be deleted and re-created |
| 2 | Physical-device run: locked screen, power saving, reboot, network loss | The emulator can't answer One UI power saving (AT-24, N1, N2) |
| 3 | Fix the five review bugs, after deciding whether "fastest route" means across all modes | Arrival state lost, live route lost on tracking restart, two map-gesture bugs |
| 4 | Per-mode route tabs (⑬) and a decision on ⑬-d's slope and bike-lane figures | The board is ahead of the app; Kakao has no slope data |
| 5 | Get the on-time probability to appear: schedule `train_models`, store a fixed-buffer baseline with each plan | The value needs travel variance; AT-21 needs a control arm |
| 6 | Testing documentation (user stories ↔ tests) and updates to this document | Iteration 2 deliverables |
