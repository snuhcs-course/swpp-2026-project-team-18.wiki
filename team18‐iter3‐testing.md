# JustInTime — Testing Documentation (Iteration 3)

## 1. Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 3.0 (draft) | 2026-10-30 | Structure for Iteration 3: the plan carried over from Iteration 2, the tests added so far, test counts on `main` `af9f8c7`, and the AI module and acceptance test sections to be filled in |

Status: ✅ met · ⚠️ below target

---

## 2. Test Responsibility & Schedule

### 2.1 Who

Roles rotate each iteration. _Iteration 3 roles: to be filled in._

| Component (layer) | Responsible | Tests they write and maintain |
| --- | --- | --- |
| Android app: View, ViewModel, Model (domain, data), Platform | _TBD_ | JVM unit tests in `APP/app/src/test`; device integration tests in `APP/app/src/androidTest/.../integration` |
| Backend: Computation (`planning`, `prediction`, `routing`) and API apps | _TBD_ | pytest unit and API integration tests in `backend/apps/*/tests`; the HTTP contract suites in `backend/scripts/check_*.py` |
| End-to-end flows | _TBD_ | `PublicSetupTest`, `DemoFlowTest` and the `qa/demo/run.py` runner |
| CI, coverage tooling, test infrastructure, documentation | _TBD_ | `.github/workflows/ci.yml`; coverage tasks and summary scripts; `backend/conftest.py`; shared fakes (`APP/app/src/sharedTest`) |

**Policy for new code**: the same as in Iteration 2
([Testing, Iteration 2, section 2.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter2%E2%80%90testing)).
Each feature added so far in Iteration 3 came with its tests in the same commit (section 3).

### 2.2 When

The schedule is the one from Iteration 2: CI on every push to `main` and every pull request
(four jobs: backend pytest, app–server contract, app unit tests with lint and build, app
integration tests on an API 34 emulator), the `verify` job before every daily training run at
23:17 KST, end-to-end flows before demos, and coverage re-measured at the end of the iteration.

So far in Iteration 3 the server commits went straight to `main`, and `back-iter3` (the
missed-alarm notice, `a62269a`) was merged into `main` without a pull request (`af9f8c7`,
10/29). CI
[run 86](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/40898867536)
on that commit passed all jobs.

The daily training run of 10/29 failed in its training step, after `verify` passed. The
deployed server was still on 0.12.0 on 10/30, so the production database most likely lacks
the 0.13–0.14 migrations that the job checks for (`migrate --check`) before it trains.
_To be confirmed together with the training data question from the 10/26 meeting (박준하)._

---

## 3. Unit & Integration Testing — Plan

Unchanged from Iteration 2: test levels, frameworks, coverage targets by layer, exclusions and
commands are in
[Testing, Iteration 2, section 3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter2%E2%80%90testing).

Tests added in Iteration 3 so far (`main` `af9f8c7`):

| Feature | Tests | Unit · integration |
| --- | --- | --- |
| Safety buffer from lateness (US-30) | `planning/tests/test_buffers.py` | 29 · 2 |
| Prep from GPS departures, block range filter (US-31) | `planning/tests/test_gps_prep.py`, `planning/tests/test_block_range.py` | 34 · 1 |
| Recompute without a route lookup | `planning/tests/test_refresh.py` | 20 · 3 |
| Event edit (AT-26) | `events/tests/test_event_edit.py` | 5 · 30 |
| Prep when leaving from elsewhere (US-34) | `events/tests/test_include_prep.py` | 1 · 16 |
| Not attended (US-33) | `events/tests/test_skip.py`; contract `scripts/check_events_api.py` case 19 | 13 · 12 |
| Default route from past choices (AT-43) | `events/tests/test_route_preference.py` | 14 · 1 |
| Up to five transit routes, merged bus variants (AT-42) | `routing/tests/test_transit_variety.py`, `routing/tests/test_transit_merge.py` | 26 · 0 |
| Manual arrival (US-32) | `observations/tests/test_manual.py` | 9 · 6 |
| Social sign-in (AT-41) | `accounts/tests/test_social_login.py` | 7 · 50 |
| Logout and refresh-token revocation (N52) | `accounts/tests/test_logout.py`; contract `scripts/check_auth_api.py` 13-1, 13-2 | 4 · 23 |
| Missed alarm notice (app) | `APP/app/src/test/.../alarm/MissedAlarmsTest.kt` | JVM unit |

Counts are pytest's collected tests per file, split by the `integration` marker.

_App tests for the screens still to be built (edit, include prep, not attended, manual arrival,
social sign-in): to be added with those screens._

---

## 4. Unit & Integration Testing — Results (Iteration 3)

- **Date:** _TBD_ (end of the iteration)
- **Commit:** _TBD_
- **Run:** _TBD_
- **Where the numbers come from:** _TBD_
- **Commands:** as in Iteration 2, section 3.5
- **On `main` now** (`af9f8c7`, 2026-10-30): backend 1,583 passed (896 unit, 687 integration),
  local run (macOS, Python 3.12); 738 JVM `@Test` methods. CI
  [run 86](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/40898867536)
  passed all four jobs. Coverage was not measured again

### 4.1 Summary

| Component | Frameworks | Target | Actual | Date | Command / Report |
| --- | --- | --- | --- | --- | --- |
| App — Model: Domain | JUnit 4, JaCoCo | 80% | | | `./gradlew jacocoDebugUnitTestReport` → `app/build/reports/jacoco` |
| App — Model: Data | JUnit 4, fakes, JaCoCo | 60% | | | same |
| App — ViewModel | JUnit 4, JaCoCo | 30% | | | same |
| App — View | Compose UI Test, JaCoCo (device) | 15% on a device | | | `./gradlew jacocoDebugAndroidTestReport` → `app/build/reports/jacoco` |
| App — Platform | JUnit 4, JaCoCo | 30% | | | same |
| Backend — Computation | pytest, pytest-django, pytest-cov | 90% | | | `python -m pytest --cov` → `backend/htmlcov` |
| Backend — API | pytest, pytest-django, pytest-cov | 85% | | | `python -m pytest --cov` → `backend/htmlcov` |

### 4.2 Tests run

| Suite | Level | Tests | Passed | Failed | Skipped | Time |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| Backend pytest | Unit · integration | | | | | |
| App JVM tests | Unit | | | | | |
| App device tests (API 34 emulator) | Integration | | | | | |
| App–server contract (8 suites) | Integration | | | | | |
| End-to-end (`run.py`) | End-to-end | | | | | |

### 4.3 Coverage against targets

_To be filled in._

### 4.4 Below target, and what we will do

_To be filled in._

---

## 5. AI Module Testing

The AI modules are the learned estimates and the LLM summary. The metrics and targets come from
the plan in
[Testing, Iteration 1, section 7](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter1%E2%80%90testing).

### 5.1 Plan

| Module | Metric | Target | Edge cases | Tests now | Evaluation |
| --- | --- | --- | --- | --- | --- |
| M1 prep time (blocks, GPS departures) | MAE, quantile calibration | ≤ 12 min global, ≤ 7 min personal after 2 weeks (N13) | No observations, all-nighter, slept elsewhere, cancelled event | `planning/tests/test_estimators.py`, `test_gps_prep.py`, `test_block_range.py` | _TBD_ |
| M2 travel correction | MAE improvement over raw Kakao | ≥ 20% (N14) | First trip on a route, weekend headways, heavy rain | `prediction/tests/test_learning.py`, `test_train_models.py` | _TBD_ |
| Safety buffer (3.0) | On-time rate against the promised τ | _TBD_ | Too few mornings, a lagging travel correction | `planning/tests/test_buffers.py` | _TBD_ |
| LLM weekly summary | _TBD_ | _TBD_ | LLM not configured, call fails or times out, empty week | `reports/tests/test_summary.py`, `test_llm.py` | _TBD_: test it and share feedback (김진호, 10/26 meeting) |
| M3 natural-language input | Place accuracy, tag macro-F1, hallucination rate | F1 ≥ 0.85, no invented places | Emoji or abbreviation-only titles, online events, mixed language | Not started | — |

### 5.2 Data used

_To be filled in: which accounts and mornings, and how QA accounts are kept out (N26)._

### 5.3 Results

_To be filled in._

---

## 6. Acceptance Testing

### 6.1 Plan

The `[CORE]` acceptance tests on the
[Requirements page](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter1%E2%80%90reqspec)
are the candidates for the user acceptance test and are frozen after Iteration 3. Status as of
version 3.0 (draft):

| AT | Story | What it checks | Status | How it will be run | Who |
| --- | --- | --- | --- | --- | --- |
| AT-2 | US-1 | Another user's event returns 404, not 403 | ✅ | _TBD_ | _TBD_ |
| AT-5 | US-4 | Prep + travel + buffer = start − alarm, each labeled measured or fixed | ✅ | _TBD_ | _TBD_ |
| AT-6 | US-5 | The alarm fires on a locked screen and after a reboot | ✅ emulator | _TBD_ | _TBD_ |
| AT-7 | US-6 | Departure and arrival detected and uploaded | ✅ emulator | _TBD_ | _TBD_ |
| AT-10 | US-8 | Unchecking a block moves the alarm later | ✅ (N10 not met) | _TBD_ | _TBD_ |
| AT-13 | US-11 | Registered alarms stay when the server can't be reached | ✅ | _TBD_ | _TBD_ |
| AT-14 | US-11 | A refresh failing on a 5xx or the network keeps the user signed in | ✅ | _TBD_ | _TBD_ |
| AT-16 | US-13 | The probability is blank until both prep and travel have a spread | ✅ | _TBD_ | _TBD_ |
| AT-18 | US-15 | The calibration report per 0.05 τ bucket | ✅ | _TBD_ | _TBD_ |
| AT-21 | US-15 | Personal plans leave less slack than a fixed buffer at a comparable on-time rate | ❌ no fixed-buffer baseline yet | _TBD_ | _TBD_ |
| AT-24 | US-23 | The alarm fires 7 mornings in a row on a physical Galaxy phone | ❌ | _TBD_ | _TBD_ |

### 6.2 Results

Results in Iteration 4.

---

## 7. Alpha & Beta Testing

To be completed in Iteration 5.
