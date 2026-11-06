# JustInTime — Testing Documentation (Iteration 3)

## 1. Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 3.0 (draft) | 2026-10-30 | Structure for Iteration 3: the plan carried over from Iteration 2, the tests added so far, test counts on `main` `af9f8c7`, and the AI module and acceptance test sections to be filled in |
| 3.1 | 2026-11-06 | Iteration 3 results on `main` `5dc51ef` (server 0.20.0): roles, schedule and merges, tests added in Iteration 3, test counts and coverage by layer from CI run 92, AI module testing with the state of the real training data, and the acceptance test plan |
| 3.2 | 2026-11-06 | Section 7: key findings of the heuristic evaluation of 11-04, the major issues and the areas for improvement; Alpha & Beta Testing moved to section 8 |

Status: ✅ met · ⚠️ below target

---

## 2. Test Responsibility & Schedule

### 2.1 Who

Roles rotate each iteration. In Iteration 3 Junha Park is the PM, Jinho Kim does the UI and
frontend, and Sooyeon Kim the backend.

| Component (layer) | Responsible | Tests they write and maintain |
| --- | --- | --- |
| Android app: View, ViewModel, Model (domain, data), Platform | Jinho Kim (frontend, `front-iter3`) | JVM unit tests in `APP/app/src/test`; device integration tests in `APP/app/src/androidTest/.../integration`; an emulator check of each new screen, recorded in [`docs/iter3/front-iter3.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/front-iter3.md) |
| Backend: Computation (`planning`, `prediction`, `routing`) and API apps | Sooyeon Kim (backend, committed to `main`) | pytest unit and API integration tests in `backend/apps/*/tests`; the HTTP contract suites in `backend/scripts/check_*.py`; the nightly training run |
| End-to-end flows | Jinho Kim (per screen, on the emulator) | `qa/demo/run.py` and its UI tests were not rerun in Iteration 3 (section 4) |
| CI, coverage measurement, test documentation | Junha Park (PM) | `.github/workflows/ci.yml`; the coverage summaries on this page; the heuristic evaluation (`team18-iter3-he.xlsx`) |

**Policy for new code**: the same as in Iteration 2
([Testing, Iteration 2, section 2.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter2%E2%80%90testing)).
Every feature in section 3 came with its tests in the same commit.

### 2.2 When

| When | What runs | Must pass |
| --- | --- | --- |
| Every push to `main` and every pull request (GitHub Actions, [`ci.yml`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/.github/workflows/ci.yml)) | Four jobs in parallel: backend pytest with coverage; app–server contract (8 HTTP suites against a live local server); app unit tests with coverage, lint and debug build; app integration tests with coverage on an API 34 emulator | All four jobs. Lint blocks errors only |
| Before a feature branch is merged into `main` | The same four suites on the developer's machine | All four |
| Before every daily training run at 23:17 KST ([`train-models.yml`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/.github/workflows/train-models.yml)) | The `verify` job on a fresh test database, then `migrate --check` against production | Both; the training doesn't start otherwise |
| After each frontend change | An emulator check of the changed screen against a local server | Recorded per item in `front-iter3.md` |
| 2026-11-04 (in class) | Heuristic evaluation of the testable APK | Section 7; the sheets in `team18-iter3-he.xlsx` |
| End of each iteration | Coverage re-measured from the CI reports; this page updated | — |

In Iteration 3 the backend commits went straight to `main`, and `front-iter3` was merged into
`main` twice on 11-03 (`dbe38da`, `4cf02dd`), all without pull requests. CI ran on every push:
runs 86 to 92 (10-29 to 11-05) all passed.

The daily training stopped twice at `migrate --check`, on 10-29 and 11-03: `main` had new
migrations that the deployed server had not applied yet (on 10-30 the server still reported
0.12.0 while `main` was 0.14.0). The check exists for this, so the job stopped instead of
training against an old schema. Both cleared once `main` was deployed to Render; the runs of
10-30 to 11-02, 11-04 and 11-05 passed.

---

## 3. Unit & Integration Testing — Plan

Unchanged from Iteration 2: test levels, frameworks, coverage targets by layer, exclusions and
commands are in
[Testing, Iteration 2, section 3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter2%E2%80%90testing).

Backend test files added in Iteration 3 (counts at `5dc51ef`, split by the `integration` marker):

| Feature | Tests | Unit · integration |
| --- | --- | --- |
| Safety buffer from lateness (US-30) | `planning/tests/test_buffers.py` | 29 · 2 |
| Prep from GPS departures, block range, excluded mornings (US-31) | `planning/tests/test_gps_prep.py`, `test_block_range.py`, `test_prep_exclusion.py` | 47 · 1 |
| Walking speed and time-of-day factors | `planning/tests/test_travel_factors.py` | 38 · 0 |
| Recompute without a route lookup | `planning/tests/test_refresh.py` | 20 · 3 |
| Event edit (AT-26) | `events/tests/test_event_edit.py` | 5 · 30 |
| Prep from another origin (US-34) | `events/tests/test_include_prep.py` | 1 · 16 |
| Not attended (US-33) | `events/tests/test_skip.py`; contract `check_events_api.py` case 19 | 13 · 12 |
| Default route (AT-43) | `events/tests/test_route_preference.py` | 14 · 1 |
| Reroute when late (AT-54) | `events/tests/test_live_switch.py` | 8 · 27 |
| User event types (AT-56) | `events/tests/test_event_tags.py` | 4 · 22 |
| Retry-safe event creation (AT-53) | `events/tests/test_create_errors.py` | 0 · 14 |
| Seven transit routes, merged bus variants (AT-42) | `routing/tests/test_transit_variety.py`, `test_transit_merge.py` | 28 · 0 |
| Manual arrival (US-32) | `observations/tests/test_manual.py` | 9 · 6 |
| Social sign-in (AT-41) | `accounts/tests/test_social_login.py` | 7 · 50 |
| Logout and token revocation (N52) | `accounts/tests/test_logout.py`; contract `check_auth_api.py` 13-1, 13-2 | 4 · 23 |
| Password reset and change (AT-52) | `accounts/tests/test_password_reset.py` | 0 · 22 |
| Saved homes (US-35) | `accounts/tests/test_saved_places.py` | 1 · 13 |

That is 470 tests in 20 new files; the rest of the growth (1,257 → 1,795) is in existing files,
for example the weekly report's `wake` block and the bike-road share.

App tests added in Iteration 3 (JVM unit unless marked): `HomeListTest`, `MorningCloseTest`,
`SkipMappingTest`, `ManualArrivalTest`, `RerouteAlertTest`, `RerouteRepositoryTest`,
`AppliedRerouteTest`, `ArrivalLedgerTest`, `ArrivalRepositoryTest`, `TripResumeTest`,
`EventEditPatchTest`, `SavedHomesTest`, `RouteBasisTest`, `RoutePreferenceTest`,
`TokenStoreTest`, `AuthRepositorySocialTest`, `SocialLoginTest`, `AuthRepositoryPasswordTest`,
`EmailRuleTest`, `MapCameraMathTest`, `FasterRouteTest`, `FasterRouteMappingTest`,
`PreDepartureCheckTest`, `MissedAlarmsTest`, and `RouteChoiceLayoutTest` (device). JVM `@Test`
methods went from 729 to 950.

---

## 4. Unit & Integration Testing — Results (Iteration 3)

- **Date:** 2026-11-05 (CI); coverage summaries computed on 2026-11-06
- **Commit:** `main` [`5dc51ef`](https://github.com/snuhcs-course/swpp-2026-project-team-18/commit/5dc51ef) (server 0.20.0, deployed)
- **Run:** CI [run 92](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/42046772424), all four jobs passed
- **Where the numbers come from:** test counts from run 92. Backend coverage from the same
  command on a Mac (Python 3.12), 1,795 passed with the same 95.6% total as run 92. App coverage
  from run 92's `app-coverage` and `app-device-coverage` reports, summarized by
  `APP/scripts/coverage_summary.py`
- **Commands:** as in Iteration 2, section 3.5

### 4.1 Summary

| Component | Frameworks | Target | Actual | Iteration 2 | Command / Report |
| --- | --- | --- | --- | --- | --- |
| App — Model: Domain | JUnit 4, JaCoCo | 80% | 97.1% ✅ | 95.6% | `./gradlew jacocoDebugUnitTestReport` → `app/build/reports/jacoco` |
| App — Model: Data | JUnit 4, fakes, JaCoCo | 60% | 67.1% ✅ | 65.3% | same |
| App — ViewModel | JUnit 4, JaCoCo | 30% | 6.6% ⚠️ | 8.9% | same |
| App — View | Compose UI Test, JaCoCo (device) | 15% on a device | 15.8% ✅ (4.1% on the JVM) | 14.2% | `./gradlew jacocoDebugAndroidTestReport` → `app/build/reports/jacoco` |
| App — Platform | JUnit 4, JaCoCo | 30% | 13.9% ⚠️ | 11.9% | same |
| Backend — Computation | pytest, pytest-django, pytest-cov | 90% | 95.0% ✅ | 93.3% | `python -m pytest --cov` → `backend/htmlcov` |
| Backend — API | pytest, pytest-django, pytest-cov | 85% | 96.0% ✅ | 95.5% | `python -m pytest --cov` → `backend/htmlcov` |

### 4.2 Tests run

| Suite | Level | Tests | Passed | Failed | Skipped | Time |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| Backend pytest | Unit 998 · integration 797 | 1,795 | 1,795 | 0 | 0 | 47 s |
| App JVM tests | Unit | 950 | 950 | 0 | 0 | in a 5-minute job with lint and build |
| App device tests (API 34 emulator) | Integration | 34 | 34 | 0 | 0 | 5-minute job |
| App–server contract (8 suites), CI without a Kakao key | Integration | 275 checks | 241 | 0 | 34 | 22 s job |

- **App JVM tests:** 950 is the number of JUnit `@Test` methods; none is `@Ignore`d, and Gradle
  fails the job on any failing test. Lint: 0 errors.
- **Skipped contract checks (34):** they look up real routes and need `KAKAO_REST_API_KEY`, which
  CI doesn't have. `check_timezone.py` prints no count and passed.
- **End-to-end:** `qa/demo/run.py` was not rerun in Iteration 3. Instead each new screen was
  checked on the emulator against a local server (`front-iter3.md`, "에뮬레이터 확인" 1–8). Not
  checked yet: social sign-in with real accounts, the notification buttons (manual arrival,
  reroute) on a physical phone, and the pre-departure check on screen.

### 4.3 Coverage against targets

Five of seven targets are met. The View layer reached its device target (15.8%) with the 34
device tests, including the new seven-card route layout. The Domain and Data layers grew with
the pure logic split out of the new features (`HomeList`, `EventEditPatch`, `ArrivalLedger`,
`RouteBasis`, `MapCameraMath`).

### 4.4 Below target, and what we will do

| Layer | Actual | Why | Plan for Iteration 4 |
| --- | --- | --- | --- |
| ViewModel | 6.6% (30%) | `HomeViewModel` (about 4,400 lines) holds the state of most screens; the new logic went into domain and repository classes, which are tested, rather than into it | Split `HomeViewModel` by screen and test the state transitions with fake repositories |
| Platform | 13.9% (30%) | Alarm, tracking service and workers need the Android framework; the new logic around them (`ManualArrival`, `TripResume`, `PreDepartureCheck`) was tested as plain classes | Device tests for the alarm receiver and the tracking service restart |

---

## 5. AI Module Testing

The AI modules are the learned estimates and the LLM summary. The metrics and targets come from
the plan in
[Testing, Iteration 1, section 7](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter1%E2%80%90testing).

### 5.1 Plan

| Module | Metric | Target | Edge cases | Tests now |
| --- | --- | --- | --- | --- |
| M1 prep time (blocks, GPS departures) | MAE, quantile calibration | ≤ 12 min global, ≤ 7 min personal after 2 weeks (N13) | No observations, all-nighter, slept elsewhere, cancelled event | `planning/tests/test_estimators.py`, `test_gps_prep.py`, `test_block_range.py`, `test_prep_exclusion.py` |
| M2 travel correction (route, time of day, walking speed) | MAE improvement over raw Kakao | ≥ 20% (N14) | First trip on a route, weekend headways, heavy rain, a switched route | `prediction/tests/test_learning.py`, `test_train_models.py`, `planning/tests/test_travel_factors.py` |
| Safety buffer | On-time rate against the promised τ | Within the calibration buckets of AT-18 | Too few mornings, a lagging travel correction, skipped events | `planning/tests/test_buffers.py` |
| LLM weekly summary | Summary uses only the week's figures; fallback when the LLM fails | Every number in the sentence appears in the figures; a template sentence on any failure | LLM not configured, failure or timeout (15 s for the whole call), empty week | `reports/tests/test_summary.py`, `test_llm.py` |
| M3 natural-language input | Place accuracy, tag macro-F1, hallucination rate | F1 ≥ 0.85, no invented places | Emoji or abbreviation-only titles, online events, mixed language | Not started |

### 5.2 Data used

The modules are tested on constructed cases in the unit tests above, since real data is still
too thin to measure MAE. The nightly training of 2026-11-05 on the production database reported:

| Training step | Result |
| --- | --- |
| Route correction | 5 usable trips → 6 correction rows; 9 trips dropped for no decision-time route minutes, 4 for an unfinished departure–arrival pair |
| Walking speed · time of day | 0 users with a walking event · 2 time-of-day rows |
| Global artifact | 14 block observations of 2 kinds; mean daily prep 10.45 min (sd 8.56, 2 days) |
| Personal artifacts | No user has 15 observations yet |
| Safety buffer | 9 users, all unchanged (too few mornings) |
| Recompute of the next 7 days | 8 alarms changed, 2 unchanged, 2 skipped as about to ring |

### 5.3 Results

- **M1, M2, buffer:** the unit tests pass (section 4.2), including the cases found with real data
  in Iteration 3: walking events stored as `"도보"` rather than `"walk"`, a Kakao response
  replayed as a regression test for the missing "152 → 2호선" route, and mornings of going back to
  sleep, now left out of prep learning (0.5–1.5× of the set prep time). MAE against raw Kakao
  (N13, N14) can't be measured until real trips with decision-time route minutes accumulate;
  this moves to Iteration 4.
- **LLM summary:** the tests cover the template fallback, the 15 s limit on the whole call (added
  in 3.0 after streamed calls of 48 s and 65 s in Iteration 2), and the check that every number
  in the sentence comes from the figures ("세분화" is no longer read as a Korean number).
  A review of real summaries by the team was agreed on 10-26; its results weren't recorded.

---

## 6. Acceptance Testing

### 6.1 Plan

The `[CORE]` acceptance tests on the
[Requirements page](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter1%E2%80%90reqspec)
are the candidates for the user acceptance test (in class, 2026-11-16) and are frozen after this
iteration. Each runs on the APK of the UAT build against the shared server, with a prepared
account whose events and past mornings are seeded so the reports aren't empty.

| AT | Story | What it checks | Status (3.0) | How it will be run | Who |
| --- | --- | --- | --- | --- | --- |
| AT-2 | US-1 | Another user's event returns 404, not 403 | ✅ | Automated (`common/test_security_audit.py`, CI) | Sooyeon Kim |
| AT-5 | US-4 | Prep + travel + buffer = start − alarm, each labeled measured or fixed | ✅ | User adds an event and reads ④ | Jinho Kim |
| AT-6 | US-5 | The alarm fires on a locked screen and after a reboot | ✅ emulator | On a phone: lock, then reboot before the alarm | Junha Park |
| AT-7 | US-6 | Departure and arrival detected and uploaded | ✅ emulator | Walk a short route with the phone; check ④ and the report | Sooyeon Kim |
| AT-10 | US-8 | Unchecking a block moves the alarm later | ✅ (N10 not met) | User unchecks a block on event blocks | Jinho Kim |
| AT-13 | US-11 | Registered alarms stay when the server can't be reached | ✅ | Airplane mode after registering; automated `SyncDecisionTest` | Junha Park |
| AT-14 | US-11 | A refresh failing on a 5xx or the network keeps the user signed in | ✅ | Automated `RefreshOutcomeTest`; airplane mode after the access token expires | Junha Park |
| AT-16 | US-13 | The probability is blank until both prep and travel have a spread | ✅ | A new account opens ④ | Jinho Kim |
| AT-18 | US-15 | The calibration report per 0.05 τ bucket | ✅ | The seeded account opens ⑧ | Sooyeon Kim |
| AT-21 | US-15 | Personal plans leave less slack than a fixed buffer at a comparable on-time rate | ❌ no fixed-buffer baseline yet | Replay the recorded mornings with a fixed buffer once enough exist (Iteration 4–5) | Sooyeon Kim |
| AT-24 | US-23 | The alarm fires 7 mornings in a row on a physical Galaxy phone | ❌ | One week on a team member's phone (Android 14+), locked, power saving, one reboot | Junha Park |

### 6.2 Results

Results in Iteration 4.

---

## 7. Heuristic Evaluation

In class on 2026-11-04, students from other teams used our app and rated it against the course's
ten usability heuristics, from 0 (no problem) to 4 (usability catastrophe), each with a reason
and a suggestion. They used the APK built from `dev` at `b8d6802`: `main` as of 11-03 with both
`front-iter3` merges, plus demo controls that move the GPS and fast-forward time. Three of the
seven evaluator sheets came back filled in, from Teams 6, 8 and 1. The full sheets are in
`team18-iter3-he.xlsx`.

### 7.1 Ratings

| Heuristic | Team 6 | Team 8 | Team 1 | Highest |
| --- | --- | --- | --- | --- |
| Visibility of system status | 2 | **3** | 1 | 3 |
| Match between system and the real world | 1 | 1 | **3** | 3 |
| User control and freedom | **3** | 0 | 2 | 3 |
| Consistency and standards | 0 | 0 | 0 | 0 |
| Error prevention | 0 | 1 | 2 | 2 |
| Recognition rather than recall | 1 | 0 | 2 | 2 |
| Flexibility and efficiency of use | 0 | 0 | 2 | 2 |
| Aesthetic and minimalist design | 2 | 2 | **3** | 3 |
| Help users recognize, diagnose and recover from errors | 0 | 1 | 1 | 1 |
| Help and documentation | 1 | 2 | 2 | 2 |
| Sum | 10 | 10 | 18 | |

Four ratings were major problems (3) and none was a catastrophe (4). All three evaluators found
no problem with consistency: the fonts, styles and icons are the same across screens. Team 8
found the wording close to the Kakao apps they know.

### 7.2 Major issues

1. **Too much on screen, and the key facts don't stand out** (visibility 2 and 3, aesthetic 2,
   2 and 3). Home shows a lot at one level, so nothing catches the eye first. Team 8 asked to drop
   what isn't needed, make where and when much stronger, and add a bottom tab bar (home, profile,
   current route). Team 6 asked for more levels in the visual hierarchy.
2. **Developer language on screen** (match 1 and 3, aesthetic 3, visibility 1). Team 1 listed
   texts that read like log lines: "카카오와 연결 중" (connecting to Kakao), "표본 부족" (too few
   samples), "고른 것만 서버로 보냄" (only the selected ones go to the server), "범위가 변동 폭의
   재료임" (the range feeds the spread). Team 6 didn't know at first what "준비 시간" (prep time)
   meant.
3. **The alarm the app proposes feels fixed** (user control 3, Team 6). The evaluator expected to
   edit or approve the computed schedule and time, and called some way to change it essential.
   The risk choice and the edit screen already move the alarm, so they were either not found or
   not enough.
4. **No help or first-run guide** (help 1, 2 and 2, from all three). With many features, how the
   app learns and what each setting does are hard to work out alone. The evaluators asked for a
   tutorial, info buttons or a help page.

### 7.3 Other findings

| Finding | Heuristic (rating, team) | Suggestion |
| --- | --- | --- |
| Setting a time on the clock dial is hard and invites mistakes; the jump from hours to minutes surprises | Error prevention (2, Team 1); match (1, Team 8) | Typing or a vertical scroll picker; a short pause before the switch to minutes |
| Going back works only with the on-screen button | User control (2, Team 1) | Swipe back as well |
| Text buttons look like plain text | Recognition (2, Team 1) | Icons on the main buttons |
| Adding an event in a hurry takes too many steps | Flexibility (2, Team 1) | A quick-add mode |
| Transit lines are two greys and a green; what green means is unclear | Match (1, Team 8) | A clearly different color for each route |
| Choosing "집" (home) by mistake as the destination has no easy way back; nothing warns when a second address is entered as home | Error prevention (1, Team 8); errors (1, Team 8) | A back step after the choice; a warning |
| A failed nickname change doesn't say why | Errors (1, Team 1) | Name the cause in each error message |

Team 6 added that people value seeing data they never saw organized, which makes the records an
asset; with today's usability, though, many users would leave, so better usability is the way to
raise retention.

### 7.4 Areas for improvement

In order of how severe and how widely reported:

1. **Visual hierarchy.** On Home and the event screens, put the destination, alarm and departure
   time first and move the details behind a tap; consider a bottom tab bar.
2. **UX writing.** Go through every screen and replace status and log wording with plain words;
   explain prep time where it is first asked.
3. **Control over the alarm.** Let the user adjust and confirm the computed alarm, make the risk
   choice and the edit screen easier to find, and support swipe back.
4. **Input.** An easier time input than the dial, and a quick-add mode for events.
5. **Help.** A short first-run guide and info buttons on the learned values.
6. **Smaller fixes.** Distinct route colors, undo and a warning around home, specific error
   messages, icons on text buttons.

---

## 8. Alpha & Beta Testing

To be completed in Iteration 5.
