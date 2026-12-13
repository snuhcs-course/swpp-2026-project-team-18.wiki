# JustInTime — Testing Documentation (Iteration 5)

This page is also the team's final Testing Documentation. Test status is checked against `main` `839b2ac` (2026-12-10), with the CI runs of `09d2f47` (12-12) and `d32ea2e` (12-13, the evaluated build) added in 4.5; the beta results in 8.2.1 are the final extract of 12-12.

## At a glance

| Area | Result | Where |
| --- | --- | --- |
| Automated tests on the final build `d32ea2e` | Backend 3,095 passed (coverage 96.1%); app JVM 1,961 passed (JVM line coverage 33.5%); 134 device tests, 0 failed; app–server contract passed. CI green. | 4 |
| AI modules | Learning vs fixed buffer: N13 ✅, N14 ✅ (48.7% lower travel error), AT-21 sign test ❌ (p = 0.791). Weekly summary v6: acceptance 0.892, 0 invented numbers, rating 4.1 ✅. | 5 |
| UAT cycle 2 (11-23) | 16 of 16 ringing steps; findings fixed after the cycle. | 6 |
| Alpha (11-30), 4 in-class testers | SUS 88.75, 20 of 20 tasks; 14 issues (A-1 – A-14): 11 fixed or resolved, 2 won't fix, 1 out of scope. | 8.1 |
| Beta (12-06 – 12-12), 4 in-class + 4 out-of-class testers | Ring delay p95 1.19 s ✅; 0 crashes, 0 ANRs ✅; 0 server errors; 1 of 5 cohort alarms with no ring record ⏳; first alarm within 24 h 2 of 4 ❌; 7 trips (O4 needs 12); survey favourable, no help requests. | 8.2 |
| Final build on a phone (12-13) | S1–S5 and account deletion passed with the submitted APK (`team18-final.apk`, tag `v0.19.2`). | Release Readiness Report 4.2 |
| Open | Cause of the alarms with no ring record; per-alarm and battery logs. | 8.2.1, 9.3 |

The release decision is in the [Release Readiness Report](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Release-Readiness-Report).

## 1. Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 5.0 (draft) | 2026-11-22 | Page started for Iteration 5. Section 4.4: the first end-to-end run against the shared server (11-22). The other sections are filled in during the iteration |
| 5.1 (draft) | 2026-11-30 | UAT cycle 2 results from the sheet (now section 6.3) and the in-class alpha of 11-30 (section 8.1) |
| 5.2 (draft) | 2026-11-30 | Responsibilities and schedule (2). Unit and integration results of 11-28 and 11-30 (4.1–4.3). AT-21 offline evaluation and the weekly-summary set (5). UAT cycle 2 scenarios and acceptance criteria, changes since cycle 1, results by scenario, key findings (6.1–6.5). Alpha: reading of the results, changes, unresolved issues with reasons (8.1). New section 9, Telemetry: data collected, metrics and their user stories, evidence against the success criteria |
| 5.3 (draft) | 2026-12-01 | Section 9: crashes are reported as counts with their details, no crash rate; ANR target below 1% (Beta Testing Plan 1.2) |
| 5.4 (draft) | 2026-12-01 | Section 9: response time split into server's own time (judged on N8 / N9), external API calls and total time (reported) (Beta Testing Plan 1.3) |
| 5.5 (draft) | 2026-12-03 | Section 5.2: results of `PROMPT_VERSION` 5 (12-02) and the `PROMPT_VERSION` 6 run and first rating (5.2.1) |
| 5.6 (draft) | 2026-12-03 | Alpha follow-up (8.1): the issues fixed in app 0.19.0 (versionCode 20) and server 0.23.0 with their commits and checks, the alpha build, the unresolved issues. Backend coverage of `main` (4.1) and the app suites of 12-02 (4.2). Heuristic-evaluation items left from Iteration 4 (7). 6.3: tester 1's step-2 comment corrected to the sheet's text. 8.1: A-10 and A-12 resolved, A-11 won't fix, A-13 out of scope (team, 12-03). 4.1, 4.3: View coverage on a device, 50.7% |
| 5.7 (draft) | 2026-12-04 | 6.5: documented the onboarding back-path fix and that it is not yet checked on a physical phone; updated server deployment notes to shared 0.23.0. 9.2–9.3: five consecutive alarm mornings confirmed by the team (AT-24, N1, N2), with per-alarm CSV not yet attached; updated LLM-summary evidence to PROMPT_VERSION 6 results (acceptance 0.892, human rating 4.1) |
| 5.8 (draft) | 2026-12-04 | Expanded 8.2 with a concise pre-beta protocol from the linked Beta Testing Plan; actual results remain pending because the beta has not started. Checked alpha-fix commit associations; no related GitHub issues or pull requests were found, and this is noted in 8.1 |
| 6.0 (draft) | 2026-12-11 | Final: page marked as the final Testing Documentation. Section 4: test status checked against `main` `839b2ac` from CI run 48462208134 (backend 3,086 passed, 96.1%; 134 device tests, 0 failed), the CI failures after 12-04 with their failing lines (4.5), the tests added or changed since 12-04. Section 5: AI-module tests at `839b2ac` (288 passed) and no evaluation re-run. 8.2: beta plan marked as run; new 8.2.1 with interim beta results (12-07–12-09) against the Beta Testing Plan thresholds, its limits and the open items. New 8.3: unplanned internal UI findings of 12-09, untriaged, with items 4 and 14 checked against `839b2ac`. Section 9: evidence rows point to 8.2.1; final marks left pending; `upstream_ms` recorded as never built. 5.1 reading: the slack comparison corrected to the eval's figure (786 vs 544 min, 30.8% less with learning) and the 1.83 vs 1.75 travel figure attributed to u1 |
| 6.1 (draft) | 2026-12-13 | 8.2.1: final beta figures (KST 12-06 – 12-12, the PM's read-only extract of 12-12) replace the interim ones: cohort of the 4 new sign-ups plus a view of all 10 active accounts, O1–O4 results, response time and LLM use (0 calls). Feedback commits `839b2ac`, `09d2f47` (12-12) and `d32ea2e` (12-13, app 0.19.2, the evaluated build and the submitted APK). The account-deletion endpoint of `09d2f47` was missing on the shared server earlier on 12-13 and is there later that day. 9.3: final-evidence column and the collection note updated to match. Crashlytics, read by the team on 12-13: 0 crashes and 0 ANRs in the beta period (8.2.1, 9.3). Section 4 still reports `main` at `839b2ac` |
| 6.2 | 2026-12-13 | "At a glance" summary added at the top. Testers stated as 4 in-class + 4 out-of-class (8.2.1). Open items filled: JVM tests and coverage on `d32ea2e` (1,961 passed, 33.5%), survey and help requests, beta defects by severity, the accounts behind the missing ring records, the reason for 0 LLM calls; the 14 internal findings triaged S3 / S4 (8.3) |

Status: ✅ met · ⚠️ below target · ❌ failed · ⏳ pending

---

## 2. Test Responsibility & Schedule

### 2.1 Who

Roles rotate each iteration. In Iteration 5 Sooyeon Kim is the PM, Jinho Kim does the app, and
Junha Park the server.

| Component | Responsible | Tests |
| --- | --- | --- |
| Android app | Jinho Kim | JVM unit tests (`APP/app/src/test`), device integration tests (`.../androidTest/.../integration`), the signed beta build, Crashlytics |
| Backend, AI evaluation and telemetry commands | Junha Park | pytest in `backend/apps/*/tests`; `eval_learning_baseline`, `eval_weekly_summary`, `telemetry_daily`, `beta_summary` |
| UAT, alpha, beta and this page | Sooyeon Kim (PM) with the team | The UAT and alpha sheets, the beta plan, sections 6–9 |

The policy for new code is unchanged from Iteration 2: the author of a feature writes its tests in
the same commit.

### 2.2 When

| When | What runs | Section |
| --- | --- | --- |
| Every push to `main` and every pull request | The four CI jobs of Iteration 4 (backend pytest, app–server contract, app unit + lint + build, device tests) | 4 |
| 2026-11-22 | End-to-end check against the shared server | 4.4 |
| 2026-11-23 (in class) | UAT cycle 2 | 6 |
| 2026-11-28, 11-30 | All suites on the merged Iteration 5 code; coverage | 4.1–4.3 |
| 2026-11-29 | Offline evaluation of the learning against a fixed buffer (AT-21) | 5.1 |
| 2026-11-30 (in class) | Alpha test | 8.1 |
| 2026-12-07 – 12-11 | Beta, five days | 8.2 |
| 2026-12-12 – 12-13 | Telemetry aggregation (`telemetry_daily`, `beta_summary`), before the request log is purged after 30 days | 9 |

---

## 3. Unit & Integration Testing — Plan

Unchanged from [Testing, Iteration 2, section 3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter2%E2%80%90testing) unless noted here.

---

## 4. Unit & Integration Testing — Results (Iteration 5)

The figures in 4.1–4.3 are taken from the team's verification notes in the repository
(`docs/iter5/schedule-frontend-verification.md` for 11-28, `docs/iter5/schedule-backend-status.md`
for 11-30) and the measurements of 12-03 named there; they were not re-run for this page.

**Final status, checked against `main` `839b2ac` (2026-12-10).** CI run 48462208134 on `839b2ac`
passed all four jobs. The suites were not re-run locally for this page; the figures below are read
from that run's job logs. The `main` runs after 12-04, including two failures, are in 4.5.

| Suite | Result at `839b2ac` (CI run 48462208134) | Same suite before |
| --- | --- | --- |
| Backend pytest | **3,086 passed**, 0 failed, in 108.6 s; coverage 96.1% (10,773 / 11,206 statements) | 3,086 passed, 96.1% (`fc9021e`, 12-03) |
| App JVM tests, lint, debug build | `testDebugUnitTest`, `lintDebug` and `assembleDebug` succeeded. The log does not print the test count. On the final build `d32ea2e`, run locally on 12-13: **1,961 passed, 0 failed**; JVM line coverage 33.5% (9,330 / 27,829 lines, whole app; `jacocoDebugUnitTestReport`) | 1,945 passed (0.19.0, 12-02) |
| App device tests (`com.swpp.wakeup.integration`, API 34 emulator) | **134 tests: 133 passed, 1 skipped** (`HomeViewModelStartupTest`, `.qa` build only), 0 failed. View coverage on a device was not re-measured after `fc9021e` (it needs the device-coverage run, about an hour on an emulator); the six later commits change screens only | 134: 133 passed, 1 skipped; View 50.7% (`fc9021e`, 12-03) |
| App–server contract (throwaway local server) | `run_local_suite.py`: 8 scripts, 0 failed; `check_app_contract.py` 145 passed, 0 failed, 5 skipped | — |
| AI module (learning) tests | 288 passed in the isolated-database job of the daily training run 48476665724 on `839b2ac` (12-10); see section 5 | — |

After `fc9021e` (12-03) the backend changed only in one test (`test_reports.py`) and one CI script
(`check_app_contract.py`). The CI total above matches the 12-03 measurement exactly (433 statements
missed in both), so the backend layer figures of 4.1 (12-03) are kept for `839b2ac`.

### 4.1 Summary

App line coverage on `front-iter5`, app 0.18.0 (19), 2026-11-28, with the same
`coverage_summary.py` layer map as Iteration 4 (no file moved between layers or left out to meet a
target).

| Component | Target | Iteration 5 (11-28) | Iteration 4 final |
| --- | --- | --- | --- |
| App — Model: Domain | 80% | 97.5% ✅ (1,824 / 1,871 lines) | 97.5% |
| App — Model: Data | 60% | 73.5% ✅ (2,871 / 3,907) | 71.3% |
| App — ViewModel | 30% | **32.6% ✅** (1,311 / 4,017) | 7.3% ⚠️ |
| App — View | 15% on a device | **50.7% ✅ on a device** (7,241 / 14,285; `main` `fc9021e`, 12-03); 11.3% on the JVM (11-28) | 34.3% on a device |
| App — Platform | 30% | **43.1% ✅** (1,061 / 2,461) | 13.2% ⚠️ |
| Backend — Computation | 90% | **95.6% ✅** (4,198 / 4,389 statements; `main` `fc9021e`, 12-03) | 95.6% |
| Backend — API | 85% | **96.4% ✅** (6,388 / 6,627; same run) | 96.2% |

### 4.2 Tests run

| Suite | 2026-11-28 (`front-iter5`, app 0.18.0) | 2026-11-30 (`main` `38b3a69`, front and back merged) |
| --- | --- | --- |
| Backend pytest | 2,536 passed, 0 failed or skipped | **3,023 passed**, no missing migration |
| App JVM tests | 1,783 passed, 0 failed or skipped | **1,841 passed** |
| App device tests (`com.swpp.wakeup.integration`) | 107 passed | compile; 111 passed on an emulator on 11-29 |
| Android Lint | 0 errors | 0 errors |
| Signed release build | `assembleRelease` and `lintVitalRelease` succeeded, APK v2 signature verified | — |
| End-to-end against a throwaway local server with a real Kakao key (11-29) | — | `run_local_suite.py` 8 passed; `qa/e2e-iter5` 64 passed, 1 failed (no social-login key on the local server) |

After the alpha fixes, app 0.19.0 (versionCode 20, `front-iter5`, 12-02; `docs/iter5/alpha-feedback-app.md`):
JVM tests **1,945 passed**, lint 0 errors, **134 device tests** without a server passed on an
emulator (1 skipped), including `AlarmRingDeviceTest`, which fires a real `AlarmManager` alarm with
the full-screen permission blocked and the screen off.

**Tests added or changed after the 12-04 docs (`8744879`), up to `839b2ac`.** All four commits are
by Kim Sooyeon; none raised the app version.

| Test | Kind | Commit | Change |
| --- | --- | --- | --- |
| `RouteStopTimelineTest.kt` (new) | JVM, 5 tests | `839b2ac` (12-10) | The stop timeline of the chosen route card (start, board, alight, transfer, arrive, with walking minutes), the one-line boarding summary of the other cards, stop counts for bus and subway, and the fallback to the old segment list when a segment has no stop names |
| `HomeNavigationTest`, `NavStateTest` | JVM | `26efed3` (12-06) | The Trip tab left the tab bar (its composable removed from `TripTabScreen.kt`, which keeps only ④'s "가는 길" card); the tab tests now use the Report and Me tabs |
| `FirstRunGuideTest` | JVM | `26efed3` (12-06) | The first-run coach marks no longer point at the Trip tab; the "+" bubble now names events and the morning routine |
| `test_reports.py` (`TestCalibration::test_weekly_judged_count_matches_the_verdict`) | pytest | `d143bd1` (12-06) | The test counted days with the KST date while its fixture subtracts days from the UTC date, so it failed between 00:00 and 09:00 KST (CI run 47534750027). It now counts with the same UTC date. A test fix only; no server code changed |
| `AlarmDecisionScreenTest`, `Iter5PinnedActionsTest`, `Iter5FrontendSmokeTest`, `Iter5FormActionsTest`; outside the integration package `BackendFeaturesTest`, `PublicSetupTest`, `RouteDisplayTest`, `DemoUi` | Device | `26efed3`, `acc2714`, `839b2ac` | Updated for the new add button and the alarm-detail and event-form layout. `839b2ac` changed `AlarmDecisionScreenTest` to check that the source line ("고정 · 설정한 준비 시간") is no longer in the box, which fixed the 12-09 CI failure (4.5) |

### 4.3 Coverage against targets

The two layers below target in Iteration 4 now meet it: ViewModel 7.3% → 32.6% and Platform
13.2% → 43.1%. The ViewModel gain comes from splitting the large Home view model and putting the
repositories behind interfaces (`AppContainer`, 0.17.0 `3ad4929`), so the view models are tested
with fake repositories. Platform rose with new JVM tests of the platform packages (on 11-28: `alarm`
36.4%, `background` 41.0%, `sensing` 42.3%, `reminder` 50.3%).
View on a device rose from 34.3% to **50.7%** (7,241 / 14,285 lines). It was measured for this page on
`main` `fc9021e` (12-03, app 0.19.0) with `jacocoDebugAndroidTestReport` on the
`com.swpp.wakeup.integration` package, on an API 37 emulator (Asia/Seoul): 134 device tests, 133
passed, 0 failed, 1 skipped (`HomeViewModelStartupTest`, which runs only in the `.qa` build). The
report covers the device tests alone, not merged with the JVM run. The least-covered View packages
on the device are `ui/onboarding` 1.3%, `ui/calendar`, `ui/places` and `ui/nav` 0%, and `ui/home`
13.8%; the best are `ui/help` 90.5% and `ui/morning` 88.7%.

Backend coverage was measured for this page on `main` `fc9021e` (12-03, server 0.23.0) with
`python -m pytest --cov --cov-report=json` and `scripts/coverage_summary.py`, in-memory SQLite:
**3,086 passed**, 0 failed, in 100 s. Total 96.1% (10,773 / 11,206 statements; `support`, shown as
"Other" by the script, 98.4%). The lowest apps are `routing` 92.9% and `routines` 94.3%.

### 4.4 End-to-end check against the shared server (2026-11-22)

Until Iteration 4 the stories built for server 0.21.0 were tested on each side (pytest on the server, unit and device tests in the app) but never together against the shared server, so the Requirements page kept them at 🚧. This run checks the server side of each of those contracts over HTTP on the shared server.

| Item | Value |
| --- | --- |
| When | 2026-11-22 11:39 KST |
| Server | `https://justintime-api.onrender.com`, `/api/health` version **0.21.0** (`main` is at `0a66637` = server 0.22.0 since 11-21, not deployed) |
| How | `check_e2e_iter5.py`: standard-library Python, HTTP only, run from a team member's PC. Same style as `backend/scripts/check_deployed.py`. Validated first against a local 0.22.0 server with the routing replay of `qa/demo/replay_backend.py`, where every check passed |
| Data created | Two test accounts with the `depcheck_e2e_` prefix (removable with `purge_test_accounts.py`), a few events, one saved home, one inquiry marked "[E2E 테스트]" |
| Result | **55 passed · 11 failed · 1 skipped** |

| Area | Requirement | Result |
| --- | --- | --- |
| First-run guide stored on the account: stored, kept on reread, a PATCH of only these fields recomputes nothing, a non-time value → 400 | AT-61 | ✅ |
| Event creation resent with the same `client_request_id` → 200 and the same event | AT-53 | ✅ |
| New event unconfirmed; confirm with another time → 409 `alarm_changed`, with the shown time → 200 | AT-66 | ✅ (confirming again on ④ is not built) |
| User-set time saved (`alarm_source: user`), kept after a recompute; past, too late, too early → 400 with their codes; `DELETE` → recommended | AT-65 | ✅ |
| Change proposal actually raised | AT-67, N57 | ⏭ needs a route or learning change of more than 5 minutes; checked on a phone |
| risk-options 200 with `recommended_key`; no option at 100% | AT-64 | ✅ |
| Repeating event: "this", "following", unknown scope → 400, delete following | AT-68 | ✅ (8 checks) |
| Saved-home names: " 본가 " after "본가" → 409 `saved_place_label_duplicate`, "집" → 409, empty → 400 | AT-72 | ✅ |
| Route history: `recent`, `frequent` 200; unknown `sort`, `limit` out of range → 400 | AT-76 | ✅ |
| Weekly report: `summary_source`, the summary in 해요체 | AT-35, AT-59, AT-75 | ✅ |
| Inquiry: 201; too short → 400 with the field's reason; quoted local part → 400; the team inbox received the mail | AT-63, N59 | ✅ |
| Learning reset: 200 with `reset_at`; an upload stamped before it → `ignored: 1`; no token → 401 | AT-70, N58 | ✅ |
| Login lock: 401 with `remaining_attempts` 4 → 1; 5th → 423 `account_locked` with `locked_until`; right password still 423; unknown email answered the same | AT-69, N54 | ✅ except the header below |
| Every error message received (22) in 해요체 | AT-75, N56 | ❌ 2 of 22 |

**Failures.** Nine checks look for server 0.22.0 fields (`effective_prep_minutes`, `prep_margin_minutes`, `*_precise`, `probability_table`, `arrive_by` times and its 400, `preferred_match`, `samples_needed`, the version itself) and fail because 0.22.0 isn't deployed; they are to pass after the deploy. Two are defects of the deployed server:

| Defect | Detail | Plan |
| --- | --- | --- |
| No `Retry-After` header on the 423 of a locked sign-in | The body has `locked_until` and `retry_after_seconds` (899); the header is missing on the shared server but present on a local 0.22.0 server, so either 0.21.0 lacks it or something in front of the server drops it. The app reads the body, so its countdown is unaffected | Server owner checks with the 0.22.0 deploy |
| Two framework error messages not in 해요체 | "자격 인증 데이터가 제공되지 않았습니다." (no token) and "Datetime의 포멧이 잘못되었습니다. …" (a malformed time in `PATCH profile`) are Django REST framework defaults | Map them in the common error handler |

The Requirements page (4.4) moves the items whose only gap was this run to ✅. The screens of the same stories are checked on a phone with the team's step list; the run is repeated after 0.22.0 is deployed.

### 4.5 CI on `main` after the 12-04 docs

Read with `gh run list --branch main` and the job logs on 2026-12-11; the `09d2f47` and `d32ea2e` rows on 12-13. Times are KST.

| CI run | Commit | When | Result | Failing job and line |
| --- | --- | --- | --- | --- |
| 47534750027 | `26efed3` new alarm add button | 12-06 00:11 | ❌ | Backend pytest: `FAILED apps/reports/tests/test_reports.py::TestCalibration::test_weekly_judged_count_matches_the_verdict - assert 2 == 3` (1 failed, 3,085 passed). A date bug in the test, run between 00:00 and 09:00 KST (4.2) |
| 47535633836 | `d143bd1` testing fix | 12-06 00:20 | ✅ all four jobs | — |
| 48216012684 | `acc2714` alarm detail and event form layout | 12-09 11:48 | ❌ | Device integration tests (`앱 통합 테스트 (에뮬레이터)`): `AlarmDecisionScreenTest > 계산된 알람은 시각과 함께 준비 이동 여유 근거를 보여준다 FAILED`, `java.lang.AssertionError: Failed to assert the following: (Text + InputText + EditableText contains '고정 · 설정한 준비 시간' (ignoreCase: false))`. The layout change removed that line from the box; the test still expected it. 1 of 134 failed, 1 skipped. The other three jobs passed |
| 48462208134 | `839b2ac` boarding and transfer stops on route cards | 12-10 12:09 | ✅ all four jobs | — (the test now checks that the line is gone) |
| 48983821869 | `09d2f47` beta testing feedback on setup, settings and headers | 12-12 23:10 | ✅ all four jobs | — (backend 3,095 passed, 96.1%; 134 device tests, 1 skipped, 0 failed). Adds `test_account_delete.py`, `HomeLocationFillTest`, `DeleteAccountViewModelTest` |
| 49084030516 | `d32ea2e` home setting ui fixed (place picker ✓; app 0.19.2, versionCode 22) | 12-13 16:51 | ✅ all four jobs | — (backend 3,095 passed, 96.1%; 134 device tests, 1 skipped, 0 failed). No test added |

**Status.** `main` is green at `839b2ac`, at `09d2f47` (12-12) and at `d32ea2e` (12-13), which came after this
page's check. `09d2f47` adds in-app account deletion with a new server endpoint (`POST auth/me/delete`); the shared
server returned 404 for it earlier on 12-13 and 401 (present, sign-in needed) later that day, still reporting
0.23.0. `d32ea2e` changes the place picker and raises the app to 0.19.2 (versionCode 22). Both failures were in the tests, not
in the app or server code: a date bug in a backend test, and a device test that still expected a
removed line. Each was fixed by the next commit.
The daily training workflow also passed on `839b2ac` (run 48476665724, 12-10). Which commit is the
final evaluated build is `d32ea2e` (`d32ea2e0a6f940f45f5c91ca34f2c39abe93d61d`, 12-13), the latest `main` and the commit of the submitted APK (0.19.2, versionCode 22); its CI row is above.

---

## 5. AI Module Testing

**Status at `main` `839b2ac`.** The learning tests (`apps/prediction`, trip closing, plan revision,
estimators, GPS prep, refresh, buffers) run before every training run on an isolated database:
**288 passed** in the daily training run 48476665724 on `839b2ac` (12-10). The offline evaluations
below (5.1, 5.2) were not re-run for the final page; each keeps the commit it names. No backend
source file changed after `fc9021e` (12-03, `PROMPT_VERSION` 6; section 4). The first measurements
on real mornings are the beta O4 figures in 8.2.1 (7 completed trips, below the minimum of 12).

### 5.1 Learning against a fixed-buffer baseline (AT-21, N13, N14)

**What and why.** The project's claim (US-24, US-30, US-31) is that the learned alarm is closer to
real mornings than raw Kakao travel time plus the declared prep time and a fixed buffer. Real trips
were too few to measure this in Iteration 4, so, following the TA's feedback, a frozen set of
constructed mornings with known true prep and travel times is replayed through the real server code
with and without learning (`docs/iter5/learning-baseline-eval.md`).

| Item | Value |
| --- | --- |
| Set | 7 constructed users, 126 mornings: slow prep, fast prep, travel 25% slower than Kakao, noisy, accurate, a snoozer, a new user with 6 mornings. Personal plans (≥ 10 earlier mornings): 60 |
| Learning arm | The production code unchanged (`compute_and_store`, `train_models`: route, walking-speed and time-of-day corrections, buffer adjustment) |
| Baseline arm | Start − fixed 10 min − raw Kakao − declared prep (the stage-1 alarm) |
| Thresholds | Declared and committed before the first run; not changed after it |
| Run | 2026-11-29, `a529dfa`, `python manage.py eval_learning_baseline --settings=config.settings.test --out ../docs/iter5/evidence/learning-baseline`; a second run gave byte-identical files. After the P40 refactoring the result is the same (`schedule-backend-status.md`) |

| Metric | Result | Threshold | Status |
| --- | --- | --- | --- |
| Prep MAE, global (N13) | 4.31 min (declared prep: 6.76) | ≤ 12.0 | ✅ |
| Prep MAE, personal plans (N13) | 4.01 min (declared prep: 6.95) | ≤ 7.0 | ✅ |
| Travel MAE reduction vs raw Kakao (N14) | 0.487 (1.93 vs 3.77 min) | ≥ 0.20 | ✅ |
| Slack reduction at a matched on-time rate (AT-21) | 0.308 (543.6 vs 786.1 min) | ≥ 0.20 | ✅ |
| Sign test on per-morning slack (AT-21 "significantly") | p = 0.791 (baseline left more slack on 25 mornings, learning on 30, tie 5) | ≤ 0.05 | ❌ |

| Arm (60 personal plans) | On-time rate | Late | Slack left, total (per morning) |
| --- | --- | --- | --- |
| Learning (current server) | **0.933** | 4 | 543.6 min (9.06) |
| Baseline, fixed 10 min | 0.717 | 17 | 485.3 min (8.09) |
| Baseline, buffer matched to 0.933 (16 min) | 0.933 | 4 | 786.1 min (13.10) |

**Reading.** With the same fixed 10-minute buffer the baseline is on time 71.7% of mornings
against 93.3% for the learned alarm; to reach 93.3% the baseline needs a 16-minute buffer for
everyone and then leaves 786 min of total slack against 544 min for the learned alarm (30.8% less with learning). The gain is concentrated in users whose declared prep or
Kakao time is wrong (prep MAE 9.66 → 1.99 min for slow prep; travel MAE 10.34 → 1.79 min for the
user 25% slower than Kakao). Where the declared value was already right, learning is no
better (on travel it is slightly worse for u1, whose Kakao time was right: 1.83 vs 1.75 min), and for slow users the single matched
buffer leaves less slack than learning, so the per-morning sign test is not significant. **AT-21
is therefore ❌ by its declared criterion**; the four other thresholds are met. The plan promised
0.993 on average and delivered 0.933 (reported only). Limits: constructed normal habits, no
snoozing beyond longer prep, one deterministic run, and not a substitute for the beta measurement
of N13 and N14 (section 9).

### 5.2 Weekly summary evaluation set (declared in Iteration 4, section 5.3)

| Item | Status |
| --- | --- |
| Set and command | ✅ committed in `c3ea88f`: `backend/apps/reports/eval/weekly_summary_cases.json`, 42 cases (declared: at least 35), and `python manage.py eval_weekly_summary` |
| Run against the real LLM | ✅ 2026-12-02, model `openai/gpt-4.1-mini`, `PROMPT_VERSION` 5, commit `c96f481`, one run; 37 allowed weeks, 37 calls, 0 call failures |
| Human rating of 10 allowed cases by two raters | ✅ 2026-12-02, two raters (8 LLM texts, 2 template fallbacks) |

| Metric | Result | Threshold | |
| --- | --- | --- | --- |
| First-call acceptance (`check_text`) | 0.676 (25 / 37) | ≥ 0.8 | ❌ |
| Shown summaries passing the checks or the template | 1.000 | 1.0 | ✅ |
| Invented numbers | 0 | 0 | ✅ |
| Template without an LLM call for not-allowed weeks | 1.000 | 1.0 | ✅ |
| Mean human rating | **4.1** (rater 1: 4.7, rater 2: 3.5; n = 20) | ≥ 4.0 | ✅ |

**Rejections (12, the template was shown instead).** `not_haeyo` 6 (endings such as "…했답니다"),
`number_word` 6 ("한 번", "네 번", including "한 번도").

**What the raters found** (not caught by the automatic checks):

- A wrong number: edge-03 says "평균 6분 늦었어요", but its only late arrival was 4 minutes; the 6 is
  the mean of the lateness cause. late-01 words the same field as the mean lateness of all late days.
- With a single late arrival, texts still say "가장 많이", "최대", "주된", "평균".
- The template fallback reads awkwardly at the extremes ("5번 중 0번", "3번에서 3번").
- Weeks with few or missing records are judged too firmly (miss-01 "목표 달성" with 3 of 6
  recorded; thin-01 mentions an alarm count that the facts do not support as a highlight).
- Suggestions could say what the app will do (e.g. "○분 더 일찍 깨워 드릴게요").

**Decision.** This run is the record for `PROMPT_VERSION` 5. The thresholds and the set stay as
declared. A prompt revision for the points above is run as `PROMPT_VERSION` 6 on the same set and
reported next to this one. Ratings: `docs/iter5/evidence/weekly-summary-human-ratings.csv`.

#### 5.2.1 `PROMPT_VERSION` 6 (2026-12-03)

**What changed** (`backend/apps/reports/summary.py`, commit `fc9021e`, from the findings above; the set,
`check_text` and the thresholds are unchanged):

- Prompt: no "~답니다", "~랍니다", "~네요" endings; counts as digits ("1번", never "한 번");
  `top_cause_mean_min` defined as how much longer that step took than planned, not minutes late;
  rule 10, one late arrival is told without "평균 / 최대 / 주된", and an all-late week as "모두 늦었어요";
  rule 11, when half or more of the events have no arrival, no verdict on the target; rule 12, no praise
  and nothing that is not in the facts.
- Template: "N번 모두 정시 / 모두 늦어" instead of "N번 중 N번 / 0번"; a week with half or more
  unrecorded says the rate is uncertain; a one-arrival thin week has its own sentence; when every late
  arrival was a travel overrun of 3 min or more on average, the suggestion names the minutes.

**Run.** 2026-12-03, model `openai/gpt-4.1-mini`, `PROMPT_VERSION` 6, the same 42-case set, one run
(on `1425722` with the change applied; the change was then committed as `fc9021e`); 37 allowed weeks,
37 calls, 0 call failures.

| Metric | v5 (`c96f481`) | v6 | Threshold | v6 |
| --- | --- | --- | --- | --- |
| First-call acceptance (`check_text`) | 0.676 (25 / 37) | **0.892 (33 / 37)** | ≥ 0.8 | ✅ |
| Shown summaries passing the checks or the template | 1.000 | 1.000 | 1.0 | ✅ |
| Invented numbers | 0 | 0 | 0 | ✅ |
| Template without an LLM call for not-allowed weeks | 1.000 | 1.000 | 1.0 | ✅ |
| Mean human rating (same 10 cases, two raters) | 4.1 | **4.1** (rater 1: 4.8; rater 2: 3.4) | ≥ 4.0 | ✅ |

**Rejections (4).** `number_word` 3 ("한 번도", which the prompt forbids: ord-02, late-05, buf-01),
`not_haeyo` 1 ("없었답니다", ord-08).

**Still not caught by the automatic checks** (read from the 37 texts):

- A median written as a mean (bound-02, edge-01) and a field name shown as is (ord-10,
  `median_slack_min`).
- miss-01 says the 90% target was exceeded with 3 of 6 recorded, against rule 11.
- edge-03 calls arrival records "출발 기록"; ord-03 and buf-04 compare with "평소" instead of the plan.
- Rater 1 gave 4 to ord-03 and late-01: the suggestion still does not say how the app will change the
  alarm. Not added in v6, because the alarm moves with the learned estimates by an amount the summary
  cannot promise.

- Rater 2 (3.4; lowest 2 for buf-04) scored the wording and missing facts: the on-time rate and the
  90% target are left out in 5 of the 8 LLM texts (ord-03, ord-06, late-01, late-02, buf-04); a mean is
  written as "모두 N분" (late-02, buf-04); buf-04 suggests "6분 일찍" with a number the summary never
  states; facts and the suggestion are joined with "~고" (ord-06, late-01); thin-01 says "지금까지" for a
  finished week; the template still says "이 주". Rater 2 found v6 better than v5 on edge-03's wrong
  number, the one-late-week superlatives, and the hedge for a week with missing records.
- The two raters agree on no case exactly (rater 1 judged usefulness, rater 2 wording). The mean meets
  the threshold, but rater 2's points are candidates for a v7 prompt: the rate and target first, numbers
  in the suggestion only when the summary already states them, and the suggestion as its own sentence.

Ratings: `weekly-summary-rating-v6.csv` (project files; both raters' scores and notes).

---

## 6. Acceptance Testing

The UAT method, the persona and the cycle-1 results are in [Testing, Iteration 4, section 6](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter4%E2%80%90testing).

### 6.1 Cycle 2 — Test scenarios and acceptance criteria

Persona (sheet, "User Story" tab): *Anne, an undergraduate who wants to wake up as late as possible
without being late to school.* Following the course notice for cycle 2 (core features and the user
flow, within 45 minutes), the scenarios are one 45-step flow that a tester runs on their own phone,
grouped into five user stories. Each step is a Given → When → Then case (section 6.3 lists them).

| Scenario (UAT story) | User story (sheet) | Requirements | Steps | Acceptance criteria |
| --- | --- | --- | --- | --- |
| Alarm Setting | As a student, I want to add an event with time, destination and route, so that I get an alarm right away | US-3, AT-4, AT-26 | 1–20 | Sign-up and home setup reach an empty Home with a hint. The add sheet keeps [알람 맞추기] disabled and names what is missing until destination, time and route are set. The wake-up time shown with its prep, travel and margin is the one on Home's card. A start time already past is refused with a reason and nothing is created. Editing the arrival to 10:00 moves the alarm about 1 hour later |
| Alarm Control | As a student, I want to see why my alarm is set at that time and change it myself, so that I decide how much margin I take | US-13, US-40, AT-64, AT-65 | 21–26 | "왜 오전 ○:○○인가요?" shows prep, travel and margin. [시각 바꾸기] offers three quick picks with time and on-time probability. A wheel time is saved, marked "직접 정한 시각", and compared with the recommendation. [추천 시각으로 되돌리기] returns to the recommended time |
| Alarm Ringing | As a user, I want the alarm to fire over the lock screen and in silent mode, so that I can fall asleep trusting it | US-5, AT-6 | 27–28, 33–35 | An alarm set 6–8 min ahead rings at that time over the lock screen; snooze stops it and it rings again after 5 min in silent mode with sound and vibration; dismissing ends it for good |
| Alarm Ringing in Harsh Conditions | As a user, I want my alarm to fire and my schedule to stay visible without internet, so that a network outage can't make me late | US-11, AT-13, AT-14 | 29–32 | In airplane mode Home shows "오프라인 · ○분 전 정보" and still lists today's and tomorrow's events and alarms; the alarm fires over the lock screen while offline |
| Detect Movement and Arrival | As a user, I want my arrival recorded after I dismiss the alarm and to see how often I arrived on time, so that my alarms improve without daily input | US-6, US-32, US-15, US-16, US-27 | 36–45 | After dismissal the trip shows "이동 중", then "도착 완료" or an [도착했어요] button that records the arrival; the arrival counts in this week's report; logout cancels the account's alarms; the demo account's report shows on time 4 of 5, an AI summary whose numbers match the counts, and the cause of a late day |

**Pass rule.** A step passes when the tester accepts it; a scenario passes when every step passes
for every tester. Rejected steps get a severity (1 severe … 4 minor). Each step also gets a
satisfaction score of 1–5. Target, as in cycle 1: every scenario accepted, with no severity-1 or
-2 defect left open.

### 6.2 Changes since round 1

| | Cycle 1 (2026-11-16) | Cycle 2 (2026-11-23) |
| --- | --- | --- |
| Format | 15 separate Given · When · Then cases | One 45-step flow following Anne from install to the weekly report (the course's "user flow" format). The 21-step draft of 11-17 (Iteration 4, section 6.3) grew to 45 steps |
| Stories | Alarm Setting, Alarm Ringing, Detect Movement and Arrival, Harsh Conditions, Singular Alarm Rings | Singular Alarm Rings (US-26, all 3 cases accepted in cycle 1) replaced by **Alarm Control**, the newest and least tested feature |
| What a tester can do in a classroom | 6 cases "hard to test": real movement, a server outage, a whole night | Harsh conditions rewritten as airplane mode; the alarm set 6–8 min ahead so it rings in the session; movement as a short walk with the [도착했어요] fallback; the report checked on a demo account with past weeks |
| Re-runs of cycle-1 defects | — | Case 3 (past start time) is step 16; case 2 (edit time, place and route) is steps 18–20 |
| Testers · build | 1 tester · 0.14.0 · server 0.21.0 (or 0.20.0) | 2 testers · 0.17.0 (local APK) and 0.16.0 · server 0.22.0 |
| Steps accepted | 7 / 15 (47%) · 2 rejected · 6 not tested | **81 / 90 (90%)** · 8 rejected · 1 not tested; on the newer build 43 / 45 (96%) |
| Satisfaction of accepted steps | 4.6 (n = 7) | 4.89 (n = 81) |
| Cycle-1 defects | Case 2 (severity 1), case 3 (severity 4) | Steps 18–20 accepted by both testers. Step 16 accepted on 0.17.0 and rejected on 0.16.0 with the cycle-1 symptom ("added" message, no alarm) |

### 6.3 Results — Cycle 2 (2026-11-23)

Source: the "tester 1" and "tester 2" tabs of the cycle-2 sheet (*UAT Sheet Cycle 2 - Team 18*,
read on 2026-11-30). Two testers ran the 45-step flow on 11-23, each on a Galaxy S22: Koo Bonjae
(tester 1) and Ahn Suhyeon (tester 2). Tester 1's date field reads "2025.12.04", left over from the
sheet's example tab; the session was on 11-23. Tester 1 used JustInTime 0.17.0, an APK
that Sooyeon Kim built locally from the app work in progress; that work was committed
later as 0.17.0 (versionCode 18, `3ad4929`, 11-28). Tester 2 used the earlier 0.16.0 (versionCode
17, `1179ab8`, 11-20) and wrote "이전 버전에서 테스트" (tested on an earlier version) next to five of
six rejections. The shared server was 0.22.0 (Nov 23 meeting log).
Severity is the sheet's scale (1 severe … 4 minor). Satisfaction is 1–5.

| # | Requirement | Case (Given → When → Then, shortened) | ± | Tester 1 | Sat. | Tester 2 | Sat. | Notes (tester's comment, translated) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Alarm Setting | App just installed from ONE store → open it → sign-in screen with email, password and sign-up link | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 2 | Alarm Setting | Sign-in screen → sign up and agree to the terms → "집이 어디인가요?" (where is your home?) opens | + | ✅ Accepted | 3 | ✅ Accepted | 5 | T1: tapping an address in the list should select it right away ("리스트의 주소를 누르면 바로 선택되게 하면 좋을 것 같음") |
| 3 | Alarm Setting | Home setup → search and pick 서울대입구역 → prep-time screen opens | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 4 | Alarm Setting | Prep-time screen → pick 20 min and save → saved message, next guide screen | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 5 | Alarm Setting | First-run guide → next … start (skip calendar) → empty Home with the add-event hint | + | ✅ Accepted | 5 | ✅ Accepted | 4 | T2: back in the guide should return to the previous guide page; it landed on Home |
| 6 | Alarm Setting | Permission prompts → allow all → 내 정보 › 알림·권한 shows everything on | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 7 | Alarm Setting | 내 정보 › 아침 루틴 → add three items with min/max and save → the row lists 3 items | + | ✅ Accepted | 4 | ✅ Accepted | 5 | T1: a routine button on Home would be better |
| 8 | Alarm Setting | Home → [+ 일정 추가] → sheet with [알람 맞추기] disabled and the missing fields named | − | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 9 | Alarm Setting | Add sheet → pick 서울대학교 302동 → destination set, the line names what is left | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 10 | Alarm Setting | Destination set → tomorrow 9:00 → "이동 경로만 정하면 돼요" (just the route) | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 11 | Alarm Setting | Destination and time set → "어떻게 가요?" → route list with time and fare | + | ✅ Accepted | 3 | ✅ Accepted | 5 | T1: quality of the recommended route? |
| 12 | Alarm Setting | Route list → pick the top route, [이 경로로 정하기] → route shown, [알람 맞추기] enabled | + | ✅ Accepted | 5 | ✅ Accepted | 4 | T2: having to scroll down to confirm the route is inconvenient; a confirm button at the top right would help |
| 13 | Alarm Setting | All 3 fields set → [알람 맞추기] → "내일 오전 ○:○○에 깨워 드릴게요" with prep, travel and margin | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 14 | Alarm Setting | Wake-up sheet → [이 시각으로 알람 맞추기] → Home's next-alarm card shows the same time | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 15 | Alarm Setting | Home → look at 내일 (tomorrow) → the 9:00 row shows its alarm with the switch on | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 16 | Alarm Setting | Add sheet with a destination → today, a time already past → reason above the button, button disabled (re-run of cycle-1 case 3) | − | ✅ Accepted | 5 | ❌ Rejected, severity 4 | 3 | T2: tested on an earlier version ("added" message shown, no alarm set) |
| 17 | Alarm Setting | Past time picked → close the sheet → no new event on Home | − | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 18 | Alarm Setting | The 9:00 event → [일정 수정] → destination, time and route fields (re-run of cycle-1 case 2) | + | ✅ Accepted | 5 | ✅ Accepted | 4 | T2: [일정 수정] and [수정 저장] should be reachable without scrolling |
| 19 | Alarm Setting | Edit screen → arrival 10:00, [수정 저장] → "일정을 수정했어요" | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 20 | Alarm Setting | Home after the edit → next-alarm card → about 1 hour later than before | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 21 | Alarm Control | Next-alarm card → tap it → 알람 screen with "왜 오전 ○:○○인가요?" (prep, travel, margin, times) | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 22 | Alarm Control | 알람 screen → [시각 바꾸기] → three quick picks with time and on-time probability | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 23 | Alarm Control | Quick picks → [빠듯하게] (tight) and set → alarm changed to a later time | + | ✅ Accepted | 4 | ✅ Accepted | 5 | T1: even 빠듯하게 shows 99% on time, so the difference is unclear |
| 24 | Alarm Control | 알람 screen → wheel to 30 min earlier → "추천(…)보다 30분 이른 알람이에요", no probability | + | ✅ Accepted | 5 | ❌ Rejected, severity 2 | 2 | T2: tested on an earlier version, the dial could not be changed; quick picks worked |
| 25 | Alarm Control | Wheel moved → set → alarm changed and marked "직접 정한 시각" (time you set) | + | ✅ Accepted | 5 | ❌ Rejected | 2 | T2: same as above |
| 26 | Alarm Control | Own time set → [추천 시각으로 되돌리기] → back to the recommended time, mark removed | + | ❌ Rejected, severity 4 | 3 | ❌ Rejected | 2 | T1: went back to the previous quick pick (빠듯하게), not the recommended time |
| 27 | Alarm Ringing | Home → add today's event 2 hours ahead → in 오늘 (today) with its alarm on | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 28 | Alarm Ringing | Today's 알람 screen → wheel to 6–8 min ahead and set → Home's card shows that time | + | ✅ Accepted | 5 | ❌ Rejected, severity 2 | 2 | T2: tested on an earlier version |
| 29 | Harsh Conditions | Before the alarm → airplane mode, reopen the app → "오프라인 · ○분 전 정보" and the offline notice | − | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 30 | Harsh Conditions | Offline Home → look at the lists → today's and tomorrow's events and alarms still shown | − | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 31 | Harsh Conditions | Offline, screen locked → alarm time comes → alarm over the lock screen with sound and vibration | − | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 32 | Harsh Conditions | Ringing alarm → look at it → "지금 일어날 시각", [5분 뒤 다시] and [일어났어요 · 이동 기록 시작] | − | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 33 | Alarm Ringing | Ringing alarm → [5분 뒤 다시] (snooze) → screen closes, sound stops | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 34 | Alarm Ringing | Airplane mode off, silent mode on, locked → wait 5 min → rings again with sound and vibration | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 35 | Alarm Ringing | Ringing again → [일어났어요 · 이동 기록 시작] → closes and doesn't ring again | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 36 | Detect Movement and Arrival | In the classroom, tracking started → open the 이동 (trip) tab after 1–2 min → "이동 중" (on the way) | + | ✅ Accepted | 5 | ⏳ Not tested | 3 | T2: "couldn't check" |
| 37 | Detect Movement and Arrival | 이동 중 card → wait 1–2 min → "도착 완료" (arrived), or an [도착했어요] button if GPS is weak | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 38 | Detect Movement and Arrival | Card with [도착했어요] → tap it → "도착 완료" with minutes early, button gone | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 39 | Detect Movement and Arrival | Arrival recorded → open 리포트 (report) → this week includes today's arrival | + | ❌ Rejected, severity 3 | 3 | ❌ Rejected, severity 1 | 2 | T1: the completed event was not in the report; what counts as completing an event (reaching the destination?). T2: tested on an earlier version |
| 40 | Detect Movement and Arrival | Own tests done → 내 정보 › 계정 › [로그아웃] → sign-in screen, the account's alarms cancelled | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 41 | Detect Movement and Arrival | Sign-in → demo account → Home with no upcoming events | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 42 | Detect Movement and Arrival | Demo account → 리포트, ‹ to last week → on time 4 of 5 with dots per weekday; older weeks back to September | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 43 | Detect Movement and Arrival | Last week's report → read the summary → an AI paragraph whose numbers match the counts | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 44 | Detect Movement and Arrival | Last week's report → tap a late day → event, minutes late and cause shown | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |
| 45 | Detect Movement and Arrival | Demo account → [로그아웃] → sign-in screen | + | ✅ Accepted | 5 | ✅ Accepted | 5 |  |

| Measure | Result |
| --- | --- |
| Testers, sessions | 2 testers, 1 session each (11-23) |
| Cases passed | Tester 1: 43 / 45 accepted · 2 rejected · Tester 2: 38 / 45 accepted · 6 rejected · 1 not tested |
| Satisfaction of accepted cases | Tester 1: mean 4.86 (3–5, n = 43) · Tester 2: mean 4.92 (4–5, n = 38) · both: 4.89 (n = 81) |
| SUS · usefulness question | Not part of cycle 2 (SUS is used in the alpha, section 8) |
| Defects found | Case 26 (severity 4) and case 39 (severity 3 / 1), found by both testers; fixed after the session (below). Tester 2's cases 16, 24, 25 and 28 failed on 0.16.0 and passed for tester 1 on 0.17.0 |

**Overall comment (debrief, translated, shortened).** On "집이 어디인가요?" and the route confirmation
there is no visible button to go on, and it took long to find it by scrolling. Back from a setup
screen goes straight to Home, so the setup can't be reached again; it should return to the previous
step. The save button on the edit screen should be reachable without scrolling. It is unclear when
the morning-routine screen appears; an "add routine" button on Home would help. The three quick
picks often show nearly the same probability; offer times far enough apart to differ. Routes should
consider fare (from 서울대입구 to Bldg. 220 the app suggested bus 3500). Tapping 도착했어요 away from the
planned destination gave no report. The trip tab could go, with its UI inside the alarm detail page,
and that page should drop what isn't needed: the information added for trust feels unnecessary, and
boxes read better than text. The report is liked.

**Results by scenario** (steps accepted per tester).

| Scenario | Steps | Tester 1 (0.17.0) | Tester 2 (0.16.0) | Scenario passed | Deviations |
| --- | --- | --- | --- | --- | --- |
| Alarm Setting | 20 | 20 / 20 | 19 / 20 | ❌ (tester 2) | Step 16 rejected on 0.16.0 |
| Alarm Control | 6 | 5 / 6 | 3 / 6 | ❌ | Step 26 rejected by both (restore goes to the last quick pick); steps 24–25 rejected on 0.16.0 (wheel couldn't be changed) |
| Alarm Ringing | 5 | 5 / 5 | 4 / 5 | ❌ (tester 2) | Step 28 rejected on 0.16.0 (wheel) |
| Alarm Ringing in Harsh Conditions | 4 | 4 / 4 | 4 / 4 | ✅ | — |
| Detect Movement and Arrival | 10 | 9 / 10 | 8 / 10 | ❌ | Step 39 rejected by both (an arrival before the start not in the report); step 36 not checked by tester 2 |
| **Total** | 45 | **43 / 45 (96%)** | **38 / 45 (84%)** | 1 of 5 | 81 / 90 steps (90%) |

Every lock-screen, silent-mode, snooze and offline step (27, 29–35) was accepted by both testers
on both builds.

### 6.4 Key findings

1. **The alarm itself met its criteria.** All ringing and offline steps passed for both testers
   (16 / 16 step results) with satisfaction 5 in every one. The only scenario that passed outright
   is the harsh-conditions one.
2. **Two real defects, found by both testers:** "restore the recommendation" returned to the last
   quick pick (step 26, severity 4), and an arrival recorded before the event start did not count
   in the report (step 39, severity 3 and 1). Both are fixed in code (6.5) and not yet re-checked
   on a phone.
3. **The build matters as much as the code.** Five of tester 2's six rejections were on the older
   0.16.0 and passed for tester 1 on 0.17.0; tester 2 wrote "tested on an earlier version" beside
   them. The build on each tester's phone has to be checked and recorded before a session.
4. **Finding the next action is the main usability problem.** No visible button to go on after
   choosing a home or a route, edit/save below the fold, back during setup and the first-run
   guide landing on Home, and no entry to the morning routine from Home.
5. **The alarm screen needs fewer, clearer parts.** Quick picks with nearly the same probability
   (step 23: "even 빠듯하게 shows 99%"), information added for trust felt unnecessary, boxes read
   better than text, and the trip tab could live inside the alarm screen.
6. **Routes should consider fare** (bus 3500 suggested for a short trip). The weekly report was
   liked (steps 42–44 all accepted with satisfaction 5).

### 6.5 What changed after cycle 2

The cycle-2 findings were addressed in 0.18.0 (versionCode 19, 0f8f2ef, 11-28) and in later commits on main that did not raise the app version.
As of 2026-12-04, the shared server reports 0.23.0; the server-side changes listed below are deployed.

| Cycle 2 finding | Change | Version |
| --- | --- | --- |
| Case 26: "추천 시각으로 되돌리기" returns to the last quick pick | Restoring the recommendation also clears the stored risk level, so the true default comes back (`0f8f2ef`, `4840430`) | 0.18.0 |
| Case 39: an arrival before the start is not in the report; what counts as completing an event | App: completion only from an arrival, never from the start time passing (0f8f2ef). Server: completed = GPS arrival or confirmed manual arrival, even before start; manual arrival away from the destination is marked arrival_position=far and left out of buffer learning (96285ae, 43369bf, cf66d96) | 0.18.0 · shared server 0.23.0 live (12-04) |
| No visible button to go on in home setup (case 2) and route confirmation (case 12); save on the edit screen needs scrolling (case 18) | Confirm, save and edit actions pinned outside the scroll area (`0f8f2ef`) | 0.18.0 |
| Where is the morning routine? | A morning-routine entry on Home (`0f8f2ef`) | 0.18.0 |
| Quick picks with nearly the same probability | App shows only quick picks at least 5 minutes apart (0f8f2ef); the server spreads the three picks at least 5 minutes apart and the app names them (b71ee84, cb33731) | 0.18.0 and later · shared server 0.23.0 live (12-04) |
| Routes ignore fare (bus 3500) | A transit route up to 5 min slower and ₩500 or more cheaper is recommended, with the fare-saving explanation (ad1328b, app ba66da3) | after 0.18.0 · shared server 0.23.0 live (12-04) |
| The trip tab; a crowded alarm detail page | Trip progress, arrival and map moved into the alarm screen and the trip tab only links there; prep, travel and margin shown as boxes with their source, the repeated timeline removed (`0f8f2ef`) | 0.18.0 |
| Back during sign-up setup and the first-run guide lands on Home instead of the previous step (debrief; case 5, tester 2) | ✅ Fixed: system Back in setup and the first-run guide now returns to the previous step instead of marking the step as skipped or closing the guide. The fix has not yet been checked on a physical phone | Reported fixed 2026-12-04; phone check pending |

**Result of the changes so far.** The automated checks of 0.18.0 on 11-28 (`docs/iter5/schedule-frontend-verification.md`; JVM 1,783 and device 107 tests passed) cover the pinned actions, quick picks, recommendation restore and trip-screen layout. The server-side changes in this table are deployed to the shared 0.23.0 server (12-04). The onboarding back-path fix is reported complete but still needs a physical-phone check; whether new users complete setup unaided remains measured in the beta (O2).
---

## 7. Heuristic Evaluation — Remaining Items

The items left open in [Testing, Iteration 4, section 7.2](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter4%E2%80%90testing),
checked against the code on `main` `fc9021e` (12-03).

| Theme | Left in Iteration 4 | Iteration 5 | Status |
| --- | --- | --- | --- |
| H2-1 Wording | About 4 sentence-like lines, about 57 short labels and the τ symbol | No user-facing string in the app contains τ any more. The server's own and framework error messages are in 해요체 with a test that scans them (P28). The 51 places under 12 sp were raised to 12 sp (`894785f`). Short state labels ending in ~음 / ~됨 remain ("기록 없음" 8 places, "측정 안 됨" 6, "계획 없음", "늦음" …) | 🚧 labels left; they are short tags, not sentences |
| H2-3 Confirming the alarm | Confirming again after a recompute was not designed | Home and the alarm screen offer "이 알람 확인" for a computed future alarm the server reports as unconfirmed; it disappears once confirmed (`0f8f2ef`, `2994464`). In 0.19.0 it sits inside the alarm card (`b1a4641`) | ✅ |
| H2-4 Help | One help answer named a renamed button | The risk-level FAQ was rewritten with the quick-pick names (`cb33731`) | ✅ |
| H2-6 Button levels | Primary and secondary buttons not consistent app-wide | Confirm, save and edit actions are pinned outside the scroll area as the one primary action (`0f8f2ef`); the alarm detail uses four equal tiles instead of three stacked buttons (`b1a4641`). No separate app-wide audit was made | 🚧 |
| H2-7 Back | Predictive-back preview | The setup and intro back paths now return to the previous step (section 6.5); the predictive-back preview itself is still not enabled and has not been checked on a phone | 🚧 preview only; non-blocking |
| H2-10 Route choice | A legend for the route bar | The route confirm button is pinned and always visible (`0f8f2ef`); extra transit routes are under "더 보기" (`0afdea0`). No legend for the bar | 🚧 |

The onboarding back-path correction is recorded in section 6.5 and has not yet been checked on a physical phone. The predictive-back preview remains a separate, non-blocking item.
---

## 8. Alpha & Beta Testing

### 8.1 Alpha Testing

**Plan.** In-class alpha on 2026-11-30 with four testers from other teams, assigned by the course,
each on their own phone with the team present to observe. Before the session the testers installed
the app, signed up and set their home ("setup finished before testing": yes for all four). They ran
five scenarios taken from the UAT stories (*Alpha Testing Sheet - Team 18*, "Team Info" tab), then
filled in the System Usability Scale (SUS) and three open questions. For each scenario the sheet
records completion (success unaided / with difficulty / failed), where the tester got stuck, and
free comments. Build: app 0.18.0 (versionCode 19) from `main` `38b3a69`, the merged Iteration 5
code of 11-30, with the server of the same commit (version string 0.22.0) (`docs/iter5/alpha-feedback-server.md`).

| ID | Scenario | Target | UAT story |
| --- | --- | --- | --- |
| S1 | Set an alarm by arrival time (destination, arrive-by time, route) | 6 min | Alarm Setting |
| S2 | See why the alarm is at that time ("왜 오전 ○:○○인가요?"), change it, then go back to the recommended time | 5 min | Alarm Control |
| S3 | The alarm rings on the lock screen, snooze, and rings again in silent mode | 12 min | Alarm Ringing |
| S4 | Airplane mode: Home still shows events and alarms offline | 3 min | Alarm Ringing in Harsh Conditions |
| S5 | Two events on one day: only the first alarm is on | 4 min | Singular Alarm Rings |

**Results.**

| Tester | Prior alarm apps | Match to target user (1–5) | S1 | S2 | S3 | S4 | S5 | SUS |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tester 01: Park Dongje | Built-in alarm, Alarmy | 4 | ✅ | ✅ | ⚠️ with difficulty | ✅ | ✅ | 90.0 |
| Tester 02: Hong Jeonga | None | 4 | ✅ | ✅ | ✅ | ✅ | ✅ | 92.5 |
| Tester 03: Jo Seongmin | None | 4 | ✅ | ✅ | ⚠️ with difficulty | ✅ | ✅ | 92.5 |
| Tester 04: Kim Gyurim | None | 4 | ✅ | ✅ | ✅ | ✅ | ✅ | 80.0 |

✅ success unaided · ⚠️ success with difficulty

| Measure | Result |
| --- | --- |
| Testers, date | 4 testers, 2026-11-30 |
| Task completion | 20 / 20 completed; 18 unaided, 2 with difficulty (both S3) |
| SUS | mean 88.75 (80.0–92.5, n = 4) |
| Q1: is the suggested wake-up time believable? (1–5) | 4, 4, 4 and "reasonable" (tester 04 gave no number). Doubts: the route the tester usually takes was not offered (01, 03); travel time seems to use the traffic at the moment the event is added, not at 9 a.m. (02) |
| Q2: is the prep / travel / margin breakdown clear? | Yes for all four |
| Q3: would you replace your alarm app? | 3 would consider it, 1 would not (prefers a linked built-in alarm app). Needed first: alarms without a route (naps, cooking), weekdays for routine items |
| Setup problems | Kakao login did not work (tester 02) |

**Reading the results against the criteria.** All 20 scenario runs were completed (100%), 18
unaided (90%). The SUS mean of 88.75 (lowest 80.0) is well above 68, the usual average for the
SUS. The two runs with difficulty were both the ringing scenario (S3) and had one cause, the
lock-screen permission (A-1). All four testers found the prep / travel / margin breakdown clear
(Q2), which is what the Alarm Control story asks for; three of four found the wake-up time
believable (4 of 5), and their doubts were about routes and traffic (A-2, A-12), not about the
breakdown.

**Issues found, changes and status.** Severity uses the UAT scale (1 severe … 4 minor). The team
rated and decided them at the meeting of 11-30 ([Nov 30 meeting log](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Nov-30-Meeting-Log):
"important" → 2, "minor" → 3 or 4). The changes were built on 12-01 and 12-02: server 0.23.0
(`c96f481`, 12-01; `docs/iter5/alpha-feedback-server.md`) and app 0.19.0, versionCode 20
(`19bd1ba`, 12-02; `docs/iter5/alpha-feedback-app.md`), merged into `main` (`58cd5f8`, 12-03). The
changed screens are drawn in Figma (*Iteration 5 · 알파 피드백 · 2026-12-02*). The server change is
additive: an 0.18.0 app keeps working against 0.23.0, and the app sends the new `scope` only to a
server of 0.23.0 or later.

| # | Issue (scenario; testers) | Severity | Change made | Commits | Status (12-03) |
| --- | --- | --- | --- | --- | --- |
| A-1 | The alarm did not show on the lock screen until the tester turned on the full-screen notification setting (S3; 01, 03) | 2 | (1) The sound now comes from a foreground service, not from the alarm screen, so the alarm rings even without the full-screen permission and can be stopped from its notification ("끄기", "5분 뒤 다시"). (2) The permission is asked in the first-run permission step, with a Home banner "잠금 화면에 알람이 뜨지 않아요 [켜기]" and an explanation in Me › 알림·권한. Android does not let an app grant it itself, so the app opens the setting | `03e9423`, `7411b6a`, `70b2dbf`, `4e36c22` | ✅ built; emulator: with the permission blocked and the screen off, a real `AlarmManager` alarm rang on the alarm stream and stopped from the notification. On a phone with a PIN lock (0.19.0, 12-04): "5분 뒤 다시" and "끄기" in the notification worked without asking for the PIN ✅ |
| A-2 | The tester's usual route is not among the candidates (S1; 01, 03) | 2 | Server: no cap on transit candidates; everything in the one Kakao response is returned, and routes beyond the 7 main ones or much slower are marked `extra`. App: the main routes as before, the others under "더 보기 (N개)"; an `extra` route never becomes the default | `d154711`, `a23eeed`, `06c24ef`, `0afdea0` | ✅ built; against `38b3a69` the order, badges and recommendation of the main routes were identical on 9,000 random inputs |
| A-3 | Changing the alarm time of a repeating event changes only that day (S2; 01) | 2 | Setting or resetting the alarm time of a repeating event asks "이 일정만 / 이후 일정 모두"; "following" keeps the same lead before the start for later occurrences (`PUT/DELETE …/alarm/time` `scope`) | `e343f67`, `7404f53` | ✅ built (`test_recurrence_alarm_time.py`) |
| A-4 | The three large buttons at the bottom of the alarm screen cover the content (S2; 03) | 2 | No pinned bottom buttons on the alarm detail; four tiles: 일정 수정 · 준비 항목 · 안 가요 · 일정 삭제. "시각 바꾸기" sits next to the time | `b1a4641` | ✅ built |
| A-5 | The app focuses on waking up, not on when to leave (S5; 03) | 2 | The server gives `last_depart_at` = start − expected travel (no buffer, no τ quantile). The phone sets a second alarm there; if there is no departure, arrival or "안 가요" by then it rings "지금 나가도 늦어요" (logged as `late_fired`, kept out of prep learning) | `4266eb4`, `f74c9d8`, `2491d60` | ✅ built; server 0.23.0 is live (`/api/health`, 12-04). Emulator (12-04): `AlarmRingDeviceTest` 3 / 3 passed, including the late alarm ringing through `AlarmManager` with the screen off and logging only `late_fired`, and snooze from the notification; the 55 JVM tests for the late alarm passed. On a Galaxy S23 with a real 0.23.0 plan (12-04) the "지금 나가도 늦어요" alarm rang ✅ |
| A-6 | Routine items that are not daily must be unchecked on every new event (Q3; 02) | 3 | Weekdays per routine block (매일 · 평일 · 주말 or single days); a block is included by default only on its weekdays | `e4aab61`, `3c0aced` | ✅ built |
| A-7 | The large time on the ringing screen is not the alarm time (S1; 03) | 3 | The time this alarm actually rang is shown large (the snoozed time after a snooze) | `a32e1c6` | ✅ built |
| A-8 | The calendar-link check mark looks broken (S1; 01) | 4 | A drawn check centred in the box instead of the "✓" glyph, in all 8 check boxes | `b9f3a2f` | ✅ built |
| A-9 | The "왜 오전 ○:○○인가요?" boxes change size and position with longer text (S2; 03) | 4 | Fixed box width and height; the screen's content stops widening at 600 dp | `b1a4641` | ✅ built |
| A-9b | Found while fixing: the hour wheel crossing 11↔12 did not flip AM/PM | 4 | AM/PM follows the hour wheel, midnight included | `3c25f6a` | ✅ built |
| A-10 | Kakao login does not work (setup; 02) | ⏳ | Fixed by the team on 12-03 | — | ✅ resolved (12-03) |
| A-11 | A "매일" (every day) option for repeat (S1; 01, 03) | 4 | Not changed for events (routine blocks got 매일 · 평일 · 주말 in A-6) | — | Won't fix (team decision, 12-03), explained below |
| A-12 | Travel time does not reflect morning traffic (Q1; 02) | ⏳ | Covered by the learned time-of-day travel factor | — | ✅ resolved (12-03), explained below |
| A-13 | Alarms without a route, set by clock time (naps, cooking) (Q3; 01; S3; 03) | ⏳ | Not changed | — | Out of scope for the beta (team decision, 12-03) |
| A-14 | Link with the built-in alarm app (Q3; 03); choose an alarm sound (01) | — | Not planned (dropped at the 11-30 meeting) | — | Won't fix |

**GitHub issue/PR links.** The alpha-fix rows list direct commits. A repository check on 2026-12-04 found no associated pull requests for those commits and no matching GitHub issues; the commit IDs above are the available traceability references, so no unrelated issue/PR links are added.

**Results of the changes.** Severity-2 issues: 5 of 5 built. Severity 3–4: 4 of 5 built (A-11
won't fix), plus one found while fixing. App 0.19.0 on 12-02: JVM tests 1,945 passed, lint 0 errors,
134 device tests without a server passed on an emulator (1 skipped). While drawing the changes in
Figma the team also fixed the "지금 나가도 늦어요" headline breaking inside a word and four touch
areas under 48 dp (`07cd96a`). On a phone with a PIN lock (12-04) the notification buttons worked
without the PIN. Not yet checked on a phone: starting the trip record after "끄기" with location set to "while using the app". The
late alarm with a real 0.23.0 plan was checked on a Galaxy S23 (12-04). Whether the changes work for users is measured in the beta
(O1 missed alarms and ring delay for A-1, A-5; the final survey for A-2, A-4).

Remaining limits of the changes, decided by the team: the late alarm rings separately only when
`last_depart_at` is at least 1 minute after the wake-up alarm (otherwise the wake-up alarm says
"지금 나가도 늦을 수 있어요"); it only sees departures recorded on this phone, so with location
off it can ring after the user has left; the routine weekdays don't yet affect the GPS-learned
prep time, which pools all mornings.

**Issues not built and why** (status decided by the team on 12-03).

- **A-10 Kakao login.** The tester finished setup before the session another way, so it did not
  block the test. The team fixed it on 12-03; Kakao sign-in is checked again on the beta build.
- **A-11 "매일".** Repeat is chosen by weekday chips, so every day is possible by selecting all
  seven; only a one-tap shortcut is missing (severity 4). The routine weekday picker of A-6 has
  매일 · 평일 · 주말 shortcuts. The team decided not to add them to the event repeat picker.
- **A-12 Morning traffic.** The raw travel time comes from the Kakao route lookup made when the
  event is added. The server then multiplies it by a learned time-of-day factor per hour and day
  type (`planning/estimators.py`, `_time_factor`), but that factor starts at 1.0 and only moves
  with recorded trips, so a new user's first mornings use the lookup-time minutes. The beta
  measures how much the learned correction closes the gap (N14, section 9). The team treats A-12
  as resolved by this correction; a departure-time lookup is a follow-up only if the beta shows it
  does not close the gap.
- **A-13 Alarms without a route.** The product is an alarm computed backwards from an arrival
  (prep + travel + margin); a plain clock alarm is what the built-in app already does, and it
  would add a second alarm model to the scheduler. The team decided it is out of scope for the beta.
- **A-14 Built-in alarm app and alarm sound.** Dropped at the meeting. Android lets an app hand an
  alarm to the clock app (`AlarmClock.ACTION_SET_ALARM`) but not read or manage that app's alarms,
  so a real link is not possible; at most JustInTime could send its alarm time there. Choosing a
  sound does not affect the goal of waking up on time.

**What testers liked.** Short loading and an app that is intuitive for an alarm (02); the tutorial
screens (03); the breakdown into prep, travel and buffer made the time understandable (04).

### 8.2 Beta Testing

**Plan (run 2026-12-07 – 12-11).** Planned distribution is a signed release build through the ONE Store; testers who cannot use the store receive the same signed APK and install guide. Record the actual app version/commit and shared-server version from `/api/health` at day 0 and at the end. Target cohort: about 3 course-assigned in-class testers and about 4 invited out-of-class testers on Android 14+; only testers who consent are included in measured results. Use period: 5 days, 2026-12-07–12-11, with no team help during use. Objectives: O1 alarm reliability, O2 first alarm without help, O3 real use, O4 learning accuracy. Feedback uses the in-app report, tester chat and Crashlytics; the PM triages daily, files defects with severity/component labels, and tracks test, CI, release and phone verification. Full thresholds and procedure: [Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan).

**Results.** The beta ran from 12-07. The figures below are the **final extract for KST 12-06 00:00 – 12-12
afternoon**: `telemetry_daily` (S-4), `beta_summary` (S-6) and read-only queries on the shared server's database,
delivered by the PM on 12-12. They replace the interim figures of 12-09. Crash and ANR counts come from the
Firebase Crashlytics console, read by the team on 12-13 for the beta period. Survey data are still missing.

#### 8.2.1 Beta results

**What was measured.**

| Item | Final extract (12-06 – 12-12) |
| --- | --- |
| Build | Beta APK versionName 0.19.0, versionCode 20. Requests by app version: 0.19.0 1,226, 0.18.0 42. `main` moved on after the beta build without a version bump until `d32ea2e` (12-13, 0.19.2, versionCode 22) (4.2, 4.5). Evaluated build: `main` `d32ea2e` |
| Server | Shared server 0.23.0, on `/api/health` on 12-04 and 12-13; no server code changed on `main` from 12-03 to 12-12, so the beta ran on 0.23.0. The server part of `09d2f47` (12-12, account deletion) was missing earlier on 12-13 and is on the shared server later that day (401 without sign-in), still under 0.23.0 |
| Distribution | A signed APK file given to each tester (the plan's fallback; the ONE store listing was not used for the beta) |
| Period | 7 days, one more on each side than the planned 12-07 – 12-11; the last day is partial |
| Testers | **8: 4 in-class (the alpha testers) and 4 out-of-class.** The out-of-class testers are the 4 accounts that signed up in the period (T1–T4, the per-tester "cohort" below). The in-class testers signed up at the alpha and are among the 6 earlier accounts; the "all" view (10 active non-QA accounts) contains them and may contain team accounts. A per-tester run over exactly the 8 needs their IDs (`beta_summary --users`) before the logs are purged on 2027-01-05 |
| Use | Daily active accounts 3 / 6 / 6 / 5 / 6 / 6 / 8; 28 events created (10 by the app's `POST events`); 9 alarms rang (11 rings, 2 snoozes), 9 dismissed; 8 departures and 8 arrivals, all arrivals by GPS; 24 weekly report views; 1 alarm time change; 1 proposal rejected, 0 accepted; 0 in-app problem reports |
| Requests | 1,647 requests, 0 server errors (5xx); 1,268 of them signed in |

**Results against the [Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan) thresholds.**
Status: ✅ met · ❌ not met · ⏳ pending. "Cohort" is T1–T4; "all" is the 10 active accounts.

| Metric | Definition source | Threshold | Result (12-06 – 12-12) | Status |
| --- | --- | --- | --- | --- |
| Missed alarms (N1) | BTP O1; 3.2 "Missed alarm" | 0 caused by the app | Cohort: 1 of 5 alarms in force has no ring record (T1); 5 moved and 1 cancelled before their time are not counted. All: 5 of 14, one account 4 of 4 and another 1 of 4 | ⏳ open: two accounts, T1 (1 alarm) and one earlier account (4 of 4). The records can't tell an app fault from a force-stop, a phone that was off, a battery saver or a record never uploaded; telling them apart needs a per-alarm database query and the two testers' answers (Release Readiness Report 2.3) |
| Ring delay (N2) | BTP O1; 3.2 "Ring delay" | p95 ≤ 5 s | Cohort p50 0.25 s, **p95 1.19 s** (n = 4); all p50 0.11 s, p95 1.53 s (n = 9) | ✅ met |
| ANR rate | BTP O1 (v1.2) | < 1% | Daily active users 3–8, so one tester with an ANR on any day exceeds 1%. **0 ANRs** (Crashlytics), so 0% on every day | ✅ met |
| Crashes | BTP O1 (v1.2) | counted with details, each triaged; no rate | **0 crashes** (Crashlytics), nothing to triage | ✅ met |
| Alarm within 24 h of sign-up | BTP O2 | ≥ 80% of testers | 2 of 4 (50%) | ❌ not met |
| Time from sign-up to first alarm, median | BTP O2; 3.2 | ≤ 10 min | 972.8 min: T1 4.9 min, T3 6.1 min, T2 about 32 h, T4 no alarm | ❌ not met |
| "I could set it up without help" | BTP O2; 5.1 | ≥ 80% agree | Favourable (team summary of the final survey); 0 help requests | ✅ met |
| Active days, median | BTP O3 | ≥ 4 of 5 days, scaled to 7 days by `beta_summary` | 4.5 of 7 (cohort); 4 of 7 (all) | ❌ not met |
| Mornings with an alarm, median | BTP O3 | ≥ 3 of 5 days, scaled likewise | 0.5 (cohort); 0 (all; 4 of 10 accounts had an alarm ring) | ❌ not met |
| Trip completion | BTP O3; 3.2 | ≥ 70% | Cohort 2 of 3 (66.7%); all **7 of 8 (87.5%)**. Arrivals all by GPS (3 and 8), 0 by the button | ❌ cohort (n = 3); ✅ all |
| Retention to the end | BTP O3 | ≥ 60% | 4 of 4 (100%); all 90% | ✅ met |
| Prep time MAE (N13) | BTP O4 | ≤ 12 min | Cohort 4.54 min (n = 2); all 11.91 min (n = 7) | ⏳ insufficient data (12 trips needed) |
| Travel time MAE vs raw Kakao (N14) | BTP O4 | ≥ 20% lower | Cohort 6.76 vs 7.76 min, 12.9% lower (n = 2); all 10.14 vs 10.42 min, **2.7% lower** (n = 7) | ⏳ insufficient data |
| Calibration gap per τ bucket (N15) | BTP O4 | ≤ 0.10, buckets with ≥ 3 arrivals | All, τ 0.90–0.95: on time 0.80 (n = 5), gap −0.10 | ⏳ insufficient data |
| On-time rate (AT-31) | BTP O4 | reported, no threshold | Cohort 1 of 2 (τ 0.9); all 6 of 7 (85.7%), promised τ 0.864 on average | reported |
| Response time, server's own time (N8, N9) | BTP 3.2 (v1.3) | `POST events`, recompute p95 ≤ 300 ms; `routes/candidates` p95 ≤ 2 s | Not measurable: `upstream_ms` was never built (limits below) | not judged |
| Response time, total | BTP 3.2 | reported | 1,268 signed-in requests: p50 29 ms, p95 1,104 ms, 89.3% under 500 ms. `routes/candidates` (n = 44): p50 3,516 ms, p95 5,445 ms. `POST events` (n = 10): p50 1,081 ms, p95 2,188 ms. Recompute (n = 7): p95 1,678 ms. Endpoints with no external call over 500 ms at p95: `POST observations/batch` 1,150, `GET risk-options` 635, `GET events` 609, `POST alarm-logs/batch` 596 ms | reported |
| Server error rate | BTP 3.2 | reported | 0 of 1,647 requests | reported |
| LLM summary acceptance in the beta | BTP 4.3 | first-call acceptance ≥ 80% | 0 LLM calls (`LlmCall`) up to the extract (12-12 afternoon), so no new summary was written; each of the 24 views showed the template or a summary stored earlier (not recorded which). By design (`llm_allowed`), a week is summarized by the LLM only if it has an arrival and is finished or past Sunday 12:00 KST; the beta week (12-07 – 12-13) opened at 12-13 12:00, after the extract, and the week before had no tester arrivals | not measurable |
| SUS, trust, summary usefulness | BTP 5.1; 4.3 | summary usefulness: tester mean ≥ 4.0; SUS and trust reported | Survey favourable (team summary); summary usefulness not rated because no LLM summary was shown | reported |

**Limits of these figures.**

- The samples are small: in the cohort 4 testers, 4 alarms rang and 2 completed trips; across all accounts 9 alarms
  and 7 trips. O4 needs 12 trips.
- Per-tester figures cover the 4 out-of-class testers; the 4 in-class testers are only in the all-accounts view,
  which may include team accounts.
- **Response time is total time, including Kakao.** The Beta Testing Plan (v1.3) asked for an `upstream_ms` field to
  split our server's own time from external API time. It was never implemented, so N8 and N9 can't be judged as the
  plan defined them.
- 19 of the 28 events carry no app version (they look server-created; not checked).
- Crash and ANR counts are totals read in the Crashlytics console, not an export. Crashlytics sends a crash or ANR
  when the app next starts, so one on a phone where the app was never opened again would be missing.

**Feedback and defects.** Two changes came from beta feedback, both after the beta build: `839b2ac` (12-10) shows
where to board and transfer on the route cards, and `09d2f47` (12-12) adds "현재 위치 사용" to the home-address step,
a link to add calendars after the first import, shorter terms links and in-app account deletion. The deletion
endpoint reached the shared server later on 12-13. `d32ea2e` (12-13) shows a place chosen on the map or from the current
location with a ✓ instead of a "변경" link that cleared it. No problem report came through the app, and no GitHub issue was filed.
The final survey was favourable and testers asked no setup or usage questions (team summary, 12-13). Beta defects
by severity: the alarms with no ring record (S1 if the app caused them, open); route cards without stops (S3, fixed
`839b2ac`); home location, calendars, terms links and the "변경" link (S3–S4, fixed `09d2f47`, `d32ea2e`). No crash,
no ANR.

The release decision based on these figures is in the
[Release Readiness Report](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Release-Readiness-Report).

### 8.3 Internal findings (unplanned, triaged 12-13)

These were not part of any test plan. An AI agent found them on 12-09 while taking poster
screenshots on an emulator: a debug build of `main` `acc2714` (app 0.19.0) against a local server
with seeded `qa_` data. No tester or team member reported them, and they are not in the beta
figures above. Items 4 and 14 were re-checked against the code of `839b2ac`, the only later commit;
the others were not re-checked.

| # | Finding | Status |
| --- | --- | --- |
| 1 | Home's next-alarm row shows "9:00AM Algorithms Lecture", the English AM format; everything else uses 오전/오후 | **S4**, open; found 12-09 on `acc2714` |
| 2 | Alarm times on event rows have no 오전/오후 (16:44 shows as "4:44", 12:58 as "12:58"). The app always uses a 12-hour clock, whatever the phone's setting | **S4**, open; found 12-09 on `acc2714` |
| 3 | The 가는 길 timeline ends with arrival at 8:52 and labels it "수업 시작 5분 전"; 8:52 is 8 minutes before 9:00. The label uses the buffer, not the timeline | **S3**, open; found 12-09 on `acc2714` |
| 4 | Travel time disagrees across screens: the detail screen says 25분, the route card 23분; the route card shows "8:37 - 9:00", arrival exactly at the start with no buffer | Not fixed by `839b2ac`: that commit only adds the stop list to the route-choice cards (new code in `RouteChoiceLogic.kt` and `RouteChoiceScreen.kt`, nothing removed). The card's time range (`RouteChoiceLogic.timeLine`, via `routeTimes`) and the travel minutes are unchanged. **S3**, open; found 12-09 on `acc2714` |
| 5 | During a trip, Home says "오후 5:15 도착 예정" while the live trip card says "오후 4:04 예상 도착" | **S3**, open; found 12-09 on `acc2714` |
| 6 | The ringing screen draws dark status-bar icons on its dark background, so they are nearly invisible | **S4**, open; found 12-09 on `acc2714` |
| 7 | In the block editor, the 월–일 chip row sticks out past the page's side margins | **S4**, open; found 12-09 on `acc2714` |
| 8 | The block editor says "정시 도착 확률은 이동 기록도 쌓여야 나와요", yet shows a probability (99%) with no travel records | **S3**, open; found 12-09 on `acc2714` |
| 9 | The 내 정보 row "준비 시간 · 평소 30분" conflicts with the routine-based plan (47–56 min) | **S3**, open; found 12-09 on `acc2714` |
| 10 | The weekly report uses "지난주" for two different weeks: viewing last week, the headline "지난주 5번 중 4번" is that week, while the summary's "지난주 60%" is the week before | **S3**, open; found 12-09 on `acc2714` |
| 11 | Home's + button covers the last visible event's switch | **S3**, open; found 12-09 on `acc2714` |
| 12 | The time sheet has a large empty area between the result text and its buttons | **S4**, open; found 12-09 on `acc2714` |
| 13 | The 아침 기록 screen shows decimal minutes, such as "55.5분" and "0.4분" | **S4**, open; found 12-09 on `acc2714` |
| 14 | On the 내 이동 card, the name "지수" appears twice, and the route stop list repeats "출발 / 출발" | Not fixed by `839b2ac`: the card's stop list (`CheckpointCard.kt` → `RouteTimeline.kt`) still passes "출발" as the start name and gives that row the label "출발"; neither file changed in `839b2ac`. The repeated name was not re-checked. **S4**, open; found 12-09 on `acc2714` |

---

## 9. Telemetry

The full plan, with the objectives O1–O4 and their thresholds, is
[Beta Testing Plan, sections 1 and 3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan).
This section lists what is collected, what is tracked, how each metric answers a user story, and
the evidence available so far. The final beta values (12-06 – 12-12) are in
[8.2.1](#821-beta-results).

### 9.1 Usage data collected

The app sends no separate analytics events. The metrics are computed from records the server
already stores as part of normal use, plus Firebase Crashlytics. QA and team accounts (`qa-ui-…`,
`depcheck_…`) are excluded from every count and from learning (N26, `apps/common/cohort.py`).

| Source | What it records | Kept |
| --- | --- | --- |
| `ApiRequestLog` | Every API request: user, route, method, status code, `duration_ms`, app version (`X-App-Version` header) | 30 days |
| `AlarmLog` | Per alarm: `scheduled`, `fired`, `snoozed`, `dismissed`, `silenced`, with the alarm time (`alarm_at`) and when it happened | — |
| `TripObservation` | Departure and arrival, by GPS or by the [도착했어요] button, with the distance to the destination for a manual arrival. No coordinates are stored since 0.17.0 (on-device location) | — |
| `Event`, `PlanRevision` | Events added and edited; the plan at decision time: prep, travel, buffer, raw Kakao minutes, promised on-time probability τ | — |
| `User` | Sign-up time (`date_joined`) | — |
| `LlmCall` | Weekly-summary LLM calls and whether `check_text` accepted the answer | — |
| Firebase Crashlytics | Crashes and ANRs with stack trace, app version and device (release and debug builds; off in the QA build) | Crashlytics |

Two commands read these records; neither writes to the database or calls an external API, and
their output has tester numbers (T1…Tn) only, no ids, names, places or coordinates.

| Command | Output | Commit |
| --- | --- | --- |
| `telemetry_daily` (S-4) | Per day and app version: daily active users, sign-ups, events added, alarms fired / dismissed / snoozed / silenced, departures and arrivals, alarm time changes, proposal accepts and rejects, weekly report views, requests, server errors and error rate; the top 20 routes; p50 / p95 latency per route | `bda0e72` |
| `beta_summary` (S-6) | Per tester, week and cohort: every O1–O4 metric with its threshold and a status (`pass`, `fail`, `review`, `insufficient`, `not_measured`) | `6a559dc` |

### 9.2 Metrics tracked and how they relate to the user stories

| Metric | Definition | Threshold | User stories / requirements | Objective |
| --- | --- | --- | --- | --- |
| Missed alarms | Alarms in force with no fired within 60 s of alarm_at (moved, cancelled, superseded by the first-alarm-of-the-day rule are not missed) | 0 caused by the app over 5 consecutive mornings | US-5, US-11, US-23 (fires 5 days in a row), N1, N2 | O1 |
| Ring delay | First `fired` − `alarm_at`, p50 / p95 | p95 ≤ 5 s | US-5, N2 | O1 |
| ANR rate | Testers with ≥ 1 user-perceived ANR ÷ daily active testers (Crashlytics) | < 1% | Course requirement | O1 |
| Crashes | Number of crashes and of testers with one, per app version; each with screen, stack trace, device and its issue (Crashlytics) | counted, no rate claimed; each triaged | Course requirement (crash reports) | O1 |
| Time to first alarm | First `scheduled` − `date_joined`, median | ≤ 10 min; ≥ 80% within 24 h | US-25 (a tester sets it up alone), US-38 (first-run guide), US-3 | O2 |
| Active days · alarm mornings · retention | Days with a request; days with a `fired`; active on one of the last two days | median ≥ 4 / 5 · ≥ 3 / 5 · ≥ 60% | US-25 (uses it for a week), US-24 | O3 |
| Trip completion | Dismissed alarms followed by a departure and an arrival before start + 2 h | ≥ 70% | US-6 (automatic departure and arrival), US-32 (manual arrival) | O3 |
| Feature usage | Events added, alarm time changes and proposal answers, route lookups, weekly report views, calendar import, problem reports | reported | US-3, US-40, US-48, US-27, US-15 | O3 |
| Prep time MAE | Mean \|predicted − observed prep\| (dismissal → departure) | ≤ 12 min (N13) | US-31 (prep learning), US-30 | O4 |
| Travel time MAE | Corrected estimate vs raw Kakao, reduction | ≥ 20% (N14) | US-30, US-24 | O4 |
| Calibration | Promised τ vs observed on-time rate per τ bucket (≥ 3 arrivals) | gap ≤ 0.10 (N15) | US-13 (on-time probability), US-15 (promised rate) | O4 |
| On-time rate per tester and week | Arrivals on time ÷ arrivals, with the promised τ | reported (AT-31) | US-24, US-15, US-16 (late causes) | O4 |
| Response time: server's own time | p50 / p95 of `duration_ms − upstream_ms` (minus the wait on external APIs) | `POST events` and recompute p95 ≤ 300 ms (N8); `routes/candidates` p95 ≤ 2 s (N9) | US-3, US-48 | quality |
| Response time: external API calls | p50 / p95 of `upstream_ms` (Kakao, Seoul bus / subway), number of calls, failures and timeouts | reported (outside the team's control) | US-3, US-48 | quality |
| Response time: total | p50 / p95 of `duration_ms`, the time the user waited | reported | US-3, US-48 | quality |
| Server error rate | 5xx ÷ requests, per day and app version | reported | US-11 | O1, O3 |
| LLM summary acceptance | Answers accepted by `check_text` on the first call ÷ calls | ≥ 80% (5.2) | US-27 (weekly summary) | AI |

O4 metrics are judged only with at least 12 completed trips across testers; below that they are
written as "insufficient data, n = …", not as passed or failed. US-24 also asks for the change in
sleep; the server has no sleep record, so it is not claimed as measured. A proxy (how much later
the personalized alarm rang than raw Kakao + a fixed buffer) is available in `beta_summary`;
whether to report it is ⏳ a team decision.

### 9.3 Evidence so far

**The instruments are built and tested.** `telemetry_daily`: 75 new tests (31 aggregation, 10
version recording, 34 QA exclusion), whole backend 2,500 passed on 11-28. `beta_summary`:
`apps/common/tests/test_beta_summary.py` covers the KST day boundaries, tester numbering and QA
exclusion, every missed-alarm rule, the ring-delay percentile at the 5,000 ms boundary, the minimum
sample rule and that no personal data is printed. Both were checked on constructed records in an
in-memory SQLite database, not on the production database. Crashlytics is on in the release and debug builds
and off in the QA (`e2e`) build (`crashlyticsEnabled`). The figures in 8.2.1 come from the PM's read-only extract of 12-12
(KST 12-06 00:00 – 12-12 afternoon), made with these two commands and read-only queries. The
`upstream_ms` field that 9.2 needs for "server's own time" was never built, so response time is
reported as total time only.

**Success criteria and what shows them today.**

| Criterion | Evidence now | Status now | Final evidence |
| --- | --- | --- | --- |
| Alarm rings on the lock screen, in silent mode, offline | UAT cycle 2 steps 27, 29–35: 16 / 16 accepted; alpha S3 completed 4 / 4 (2 with difficulty, A-1) | ✅ in class | Beta O1, [8.2.1](#821-beta-results): 4 of 5 alarms in force rang in the cohort, 9 of 14 across all accounts; the rest untriaged ⏳ |
| No missed alarms, ring delay p95 ≤ 5 s (N1, N2) | Team-confirmed five-morning physical-device run (AT-24): no missed alarms and every ring within 5 s; detailed per-alarm log is not yet attached (alarms.csv is empty) | ✅ team-confirmed (AT-24); beta final ⏳ | AT-24; beta O1 in [8.2.1](#821-beta-results): ring delay p95 1.19 s (cohort) and 1.53 s (all) ✅; 1 of 5 (cohort) and 5 of 14 (all) alarms with no ring record, untriaged ⏳ |
| ANR rate < 1%; crashes counted and triaged | App 0.19.0 was in testers' hands from 12-07 (8.2.1) | ✅ | Crashlytics, read 12-13, [8.2.1](#821-beta-results): 0 crashes, 0 ANRs over the beta period ✅ |
| A new user reaches a first alarm alone | Alpha S1 (set an alarm, target 6 min): 4 / 4 unaided; UAT steps 1–15: 30 / 30 accepted | ✅ in class | Beta O2 in [8.2.1](#821-beta-results): ❌ 2 of 4 within 24 h, median 972.8 min |
| Usability | Alpha SUS 88.75 (n = 4); UAT satisfaction 4.89 (n = 81) | ✅ | Beta final survey, [8.2.1](#821-beta-results) ⏳ |
| Prep MAE ≤ 12 min (N13) | Offline set: 4.31 global, 4.01 personal (5.1) | ✅ offline | Beta O4 in [8.2.1](#821-beta-results): 4.54 min (cohort, n = 2), 11.91 min (all, n = 7); insufficient data |
| Travel MAE ≥ 20% lower than Kakao (N14) | Offline set: 48.7% lower (5.1) | ✅ offline | Beta O4 in [8.2.1](#821-beta-results): 12.9% (n = 2) and 2.7% (n = 7) lower; insufficient data |
| Less slack at the same on-time rate, significantly (AT-21) | 30.8% less slack ✅, sign test p = 0.791 ❌ (5.1) | ❌ offline | — |
| Calibration gap ≤ 0.10 (N15) | Offline: promised 0.993, delivered 0.933 overall (gap 0.06, not per bucket) | ⏳ | Beta O4 in [8.2.1](#821-beta-results): τ 0.90–0.95 gap −0.10 (n = 5); insufficient data |
| Response time (N8, N9), judged on the server's own time | Can't be measured as planned: the external-call time (`upstream_ms`) was never built, so our server's time can't be split from Kakao's. Total time is in [8.2.1](#821-beta-results) (signed-in requests p95 1,104 ms; `routes/candidates` p95 5,445 ms) | not judged | Total time from `telemetry_daily` for the beta period, reported with this limit |
| Weekly summary quality | PROMPT_VERSION 6 (2026-12-03): first-call acceptance 0.892 (33/37 allowed weeks); two-rater mean 4.1/5 (n=20), up from 0.676 in v5 | ✅ v6 meets the ≥80% acceptance and ≥4.0 human-rating thresholds | eval_weekly_summary, v6 human-rating set; in the beta 0 LLM calls, so no real-week acceptance ([8.2.1](#821-beta-results)) |

**Collection.** Planned for 12-12 – 12-13 with the consented cohort's ids:

```bash
cd backend
python manage.py telemetry_daily --from 2026-12-07 --to 2026-12-11 --users <cohort ids> --csv telemetry-daily.csv
python manage.py beta_summary --from 2026-12-07 --to 2026-12-11 --users <cohort ids> --csv beta-summary.csv
```

Done on 12-12 by the PM for KST 12-06 00:00 – 12-12 afternoon, with the period's 4 new non-QA sign-ups as
the cohort, plus read-only queries; the result is in [8.2.1](#821-beta-results). The commit the commands
ran on is not recorded. If the consented list differs from T1–T4, `beta_summary --users` is run again
before 2027-01-05, when the request logs are purged.
