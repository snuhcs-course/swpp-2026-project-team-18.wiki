# JustInTime — Design Documentation

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-09-30 | Iteration 1. The system as of 0.9.0 |
| 1.1 | 2026-10-07 | Updated to 0.10.0 (`main` `0682182`): sign-up checks, per-event alarm switch, address search, UI-driven QA run |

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
| QA | `qa/demo/run.py` drives the real UI on an emulator with UI Automator, using a separate `e2e` build (JustInTime QA) |

**Principles**

- **The server computes every alarm and decides which ones ring.** The app caches and
  displays. One formula in one place, so there is never a question of which side is right.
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
| `accounts` | User (email login, terms consent), Profile (home, prep time, default τ), sign-up, live password check, JWT |
| `events` | Event, Place, EventTag, calendar import, alarm switch and the first-alarm-of-the-day rule; place search (addresses first, then place names), static maps, route candidates, live route |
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
2. The app caches the response in Room and registers with `setAlarmClock` only the alarms
   the server marks on (`alarm_on`) for the next 7 days, up to 20.
3. Flipping an alarm switch on Home sends `alarm_enabled`. The server re-decides which
   alarm comes first that day; the app reloads the list and re-registers.
4. Dismissing the alarm starts the morning session (one tap per block) and trip tracking:
   30 s low-power fixes while at home, 10 s high-accuracy fixes in transit.
5. While moving, the app posts its position every minute and draws the fastest route from
   there. The server answers without storing either. The arrival stays on screen after
   tracking ends.
6. Departure, arrival and block durations are queued on disk and uploaded in batches.
7. Block observations feed the next computation directly. Route corrections update when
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
| User | email, nickname, terms consent time | Sign-up needs consent and a password of 8+ characters with letters and digits that isn't a common one |
| Profile | home lat/lng, prep minutes from onboarding, default τ 0.90 | Home coordinates both or neither; outside Korea rejected. A new home or prep time recomputes up to 50 future events |
| Event | title, start, place, tag, τ override, route key, origin (optional), alarm switch | τ = override → tag → profile. Only the chosen **route key** is stored, never its minutes. The switch is null (follow the first-alarm rule), on or off; `alarm_on` and `is_first_alarm` are computed per response, not stored |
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
password check, sign-up and token endpoints.

| Area | Endpoints |
| --- | --- |
| Auth | `POST auth/password/check` · `POST auth/register` · `POST auth/token` · `POST auth/token/refresh` · `GET auth/me` |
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

- `auth/password/check` runs the sign-up validators and returns `min_length`,
  `letters_and_digits` and `messages`. The app calls it on every keystroke, so its
  throttle is generous: 600 per minute per IP
- Event responses carry `alarm_on` and `is_first_alarm`; `PATCH events/{id}` accepts
  `alarm_enabled`
- `places/search` returns complete road-name or lot-number address matches first (with a
  null `kakao_place_id`), then falls back to place names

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
- Which alarms ring is decided on the server too. For each day (start date in the user's
  time zone), the earliest alarm is on unless switched off; later ones ring only when
  switched on. Switching the first one off hands the role to the next.

---

## 6. What We Tried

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
| Departure = leaving a 150 m radius | Missed on campuses and large apartment complexes | Also "kept moving" — 80 m within 60 s |
| Arrival = entering 50 m | Passing by counted as arriving; a 10 m radius never opened with urban GPS error | 50 m for 2 minutes |
| Server cron for retraining and route refresh | None on Render's free plan | Route refresh runs as an on-device worker; `train_models` still runs by hand |
| Gson with Kotlin default values | Missing JSON keys became null and crashed alarm dismissal after an upgrade | Disk JSON is normalized; CI checks app field names against real server responses |
| numpy for distributions | Extra dependency and image size | Own `distributions.py` (Normal, Empirical, Mixture) |
| Password rules checked in the app | The app's rules drifted from the server's validators | The server checks while typing, with the same validators as sign-up |
| Deciding the day's first alarm on the phone | Lost on reinstall or a new phone; Home and the background workers could disagree | The server stores the switch and returns `alarm_on` / `is_first_alarm` |
| Sending home's coordinates as the origin | The server read it as "not leaving from home" and dropped the prep routine | Send no origin when it is home |
| Place-name search for a home address | Road-name and lot-number addresses weren't found | Complete addresses first, place names as the fallback |
| Arrival state tied to the tracking service | The arrival vanished from the screen when the service stopped | Arrival kept apart from the live position; cleared on new tracking and logout |

---

## 7. Verification

- Backend: 795 pytest tests (in-memory SQLite, no external calls) and 8 HTTP suites
  against a live local server
- App: 528 JVM unit tests in 57 files, lint, build
- CI runs all three on every push and pull request, with no secrets
- End to end: `qa/demo/run.py` signs up, sets home and routines, adds an event, flips the
  alarm switch, waits for the real alarm, taps the prep blocks, simulates the GPS trip
  and checks the weekly report — against a throwaway local server or the shared one
- Alarm, reboot and trip tracking checked on the emulator only. Physical-device checks
  have not started (AT-24)