# JustInTime — Testing Documentation (Iteration 4)

## 1. Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 4.0 (draft) | 2026-11-16 | Structure for Iteration 4. Results of a local run on `front-iter4` `a52d9b2` (the app of `main` `d296ce4` plus the server of `back-iter4` `86a1293`, server 0.21.0, not deployed): test counts and coverage by layer, the tests added since Iteration 3, CI runs 93–94, AI module changes, the UAT plan as submitted on 11-13 with the result table to fill in after the sessions of 11-16 and 11-18, and the heuristic evaluation findings written as issue → change → result |
| 4.0.1 (draft) | 2026-11-16 | Corrections after an independent check against the code: which commit brought the duration wheel, the prep screen and the contact sheet (`d296ce4`); review rounds with their own test file (2 of 8); the breakdown of the 136 tests added to existing files; why `EndpointErrorsTest` was removed; `reminder` counted as "Other", not Platform; the probability preview uses the prep + travel distribution; "~함 / ~음" texts also remain on the new Home |
| 4.0.2 (draft) | 2026-11-16 | Section 5.3: the evaluation set for the weekly summary, with its cases, assertion method and thresholds, declared before the set is built or run |
| 4.0.3 (draft) | 2026-11-16 | Server 0.21.0 deployed: `back-iter4` was merged into `main` (`a175b4d`, without a pull request) at 15:46 KST on the day of the first UAT session, and the shared server answers 0.21.0. CI run 95 on `a175b4d` (2.2, 4.2); the UAT plan and results record the server version of each session (6.1, 6.2); "server" in section 7 now means 0.21.0 on `main` |
| 4.1 | 2026-11-19 | Iteration 4 final. Results re-run on `main` [`16b232e`](https://github.com/snuhcs-course/swpp-2026-project-team-18/commit/16b232e) (app 0.15.1, server 0.21.0): `fffab60` (11-17), `back-iter4` `82e044e`, `front-iter4` `e598e97` and `4ecf9bc`, and a lint fix. All four suites pass; the device test that failed on 11-16 passes and the View target is measured (section 4). UAT cycle-1 results from the sheet and the cycle-2 plan (6.2, 6.3). Heuristic-evaluation results re-checked against the final code (section 7) |
| 4.2 | 2026-11-20 | UAT cycle 2 is on 11-23 (the course schedule), not 11-18 (2.2, 6.3). The final code is `main` [`9496202`](https://github.com/snuhcs-course/swpp-2026-project-team-18/commit/9496202) (11-19, 22:00): three app fixes after 4.1 (`0a15bc5` token-refresh deadlock, `17816cd` HE feedback, `0b3d308` UI). App suites re-run on it (section 4; the backend did not change); CI run 98 passed all four jobs. Section 7 re-checked for the three commits |
| 4.3 | 2026-11-20 | Server 0.22.0 on `back-iter4` (`0a66637`, 14 commits of 11-20 afternoon): not merged or deployed by the team's decision; `main` and the shared server stay at 0.21.0 until after UAT cycle 2. Its backend and contract suites were run locally (section 4.2); its AI-module changes are in 5.1 and their effect on the planned evaluation set in 5.3 |

Status: ✅ met · ⚠️ below target · ❌ failed · ⏳ pending

---

## 2. Test Responsibility & Schedule

### 2.1 Who

Roles rotate each iteration. In Iteration 4 Jinho Kim is the PM, Sooyeon Kim does the app, and
Junha Park the server.

| Component (layer) | Responsible | Tests they write and maintain |
| --- | --- | --- |
| Android app: View, ViewModel, Model (domain, data), Platform | Sooyeon Kim (app, committed to `main`) | JVM unit tests in `APP/app/src/test`; device integration tests in `APP/app/src/androidTest/.../integration` |
| Backend: Computation (`planning`, `prediction`, `routing`) and API apps, including the new `support` app | Junha Park (server, on `back-iter4`) | pytest unit and API integration tests in `backend/apps/*/tests`, including the tests of each review round |
| End-to-end flows and the UAT | Jinho Kim (PM) with the team | The UAT sheet (`team18-iter4-uat.xlsx`) and the sessions of 11-16 and 11-23 (section 6) |
| CI, coverage measurement, test documentation, the heuristic evaluation follow-up | Jinho Kim (PM) | `.github/workflows/ci.yml`; this page; the issue → change → result table (section 7) |

**Policy for new code**: the same as in Iteration 2
([Testing, Iteration 2, section 2.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter2%E2%80%90testing)):
the author of a feature writes its tests in the same commit. In Iteration 4 the server work also
went through a written review per request, and the review fixes came with tests: in a separate
file for two rounds (`test_recurrence_scope_review.py`, `test_learning_reset_review.py`) and in the
existing test files for the others. One fix, the 해요체 wording of the generic error messages
(`799e2bd`), changed text without a new test.

### 2.2 When

| When | What runs | Must pass |
| --- | --- | --- |
| Every push to `main` and every pull request (GitHub Actions, [`ci.yml`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/.github/workflows/ci.yml)) | Four jobs: backend pytest with coverage; app–server contract (8 HTTP suites against a throwaway local server); app unit tests with coverage, lint and debug build; app integration tests with coverage on an API 34 emulator | All four. Lint blocks errors only |
| Before a server request is merged into `back-iter4` | pytest on the developer's machine, then a review round whose fixes come with tests | All tests |
| Before a server branch is merged into `main` and deployed | The four CI suites on the merged code (this page, section 4) | All four |
| Daily at 23:17 KST ([`train-models.yml`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/.github/workflows/train-models.yml)) | The `verify` job on a fresh test database, then `migrate --check` against production | Both; the training doesn't start otherwise |
| 2026-11-16 and 11-23 (in class) | The user acceptance test | Section 6 |
| End of each iteration | Coverage re-measured; this page updated | — |

**What happened in Iteration 4.** The app work went to `main` in three commits: `4ae1b27` (own
event types, 11-10), `47ee685` (tabs, Home, trip and report tabs, intro, help, the time wheel,
11-12) and `d296ce4` (alarm-time sheet, duration wheel and prep screen, nickname, learning reset,
contact, 11-13). CI ran once on them:
[run 94](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/43795831229) on
`d296ce4` (started 11-16) passed the backend, contract and app unit jobs and **failed the device
integration job** (section 4.2). The previous run,
[93](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/42368385661) on
`86ba415` (11-07, the last Iteration 3 merge), passed all four jobs. The server work stayed on `back-iter4` and was merged into `front-iter4` on
11-16 without a pull request; section 4 is a local run of that merged code. The same day at
15:46 KST `back-iter4` was also merged into `main` (`a175b4d`, again without a pull request) and
deployed, so CI ran only after the merge: [run 95](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/43819062902) on `a175b4d` passed the backend,
contract and app unit jobs and failed the device integration job, like run 94. The plan in the
table above (CI before a server merge) was not followed this time. The daily training passed every day from 11-07 to 11-15 (runs 32–40, on `86ba415`).

**The final merge (11-19).** `main` then received `fffab60` (11-17, the app's `front-iter4` up to
`76e7799`: the add sheet, past-time check, own alarm time, wording) and, on 11-19,
[`16b232e`](https://github.com/snuhcs-course/swpp-2026-project-team-18/commit/16b232e): `back-iter4`
`82e044e`, `front-iter4` `e598e97` and `4ecf9bc`, a lint fix and the version 0.15.1. This time all
four suites were run locally on the merged code **before** `main` moved (section 4). The local lint
run failed on new code (`MissingPermission`, `AlarmNotifications.kt:177`, a proposal notification
posted without the `POST_NOTIFICATIONS` check), which would have failed the CI app job; it was fixed
with the inline check the other notifications use, and the suites were run again. A pull request
was prepared but couldn't be opened from the PM's tools, so `main` was fast-forwarded to the
verified branch `iter4-final`. [CI run 97](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/44438086703) on `16b232e` passed **all four jobs**, the first fully green run since run 93.
The same evening (22:00) the app owner merged three more app fixes into `main`
([`9496202`](https://github.com/snuhcs-course/swpp-2026-project-team-18/commit/9496202): Park Junha's `0a15bc5`, which stops a token-refresh deadlock behind the
endless loading, and Kim Sooyeon's `17816cd` "fix: he feedback" and `0b3d308` "fix: ui related
issues"); [CI run 98](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/44529297085) on it passed all four jobs, and the daily training (run 44) ran on
it. `9496202` is the Iteration 4 final code; its app version is still 0.15.1 (16). On 11-20 `main`
moved once more to `1179ab8`, which only sets the app version to 0.16.0 (17) for the alpha build
uploaded to ONE store.

**Server 0.22.0, not merged (11-20).** In the afternoon of the deadline Park Junha pushed 14 server
commits to `back-iter4` ([`0a66637`](https://github.com/snuhcs-course/swpp-2026-project-team-18/commit/0a66637), based on `1179ab8`): one on-time probability
formula without 100% (BE-P100, BE-H3c), an AI summary for weeks with few records (BE-LLM1, BE-R2), a
preferred route from the last trip (BE-PREF), a "지하철만 이용" (subway only) badge and the fare field
(BE-BADGE, BE-FARE), the prep minutes of the alarm that will ring (BE-H3f), route times aligned to an
arrival target (BE-11), each with its review fixes, and one migration (`planning/0015`). The team
decided **not to merge or deploy it before UAT cycle 2 (11-23)**: the ONE store review and the cycle-2
sheet use the deployed 0.21.0, and the app 0.16.0 does not read the new fields yet. The backend and
contract suites pass on `0a66637` (section 4.2); CI runs only on `main` and pull requests, so it has
not run on this branch.

---

## 3. Unit & Integration Testing — Plan

Unchanged from Iteration 2: test levels, frameworks, coverage targets by layer, exclusions and
commands are in
[Testing, Iteration 2, section 3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter2%E2%80%90testing).
The targets were not changed in Iteration 4.

Backend test files added in Iteration 4 (counts at `a52d9b2`, split by the `integration` marker):

| Feature | Tests | Unit · integration |
| --- | --- | --- |
| User-set alarm, confirmation, change proposals, recommended preset (BE-H3) | `planning/tests/test_alarm_control.py`, `test_alarm_control_api.py` | 137 · 31 |
| Recurring-event scope "this / following" (BE-A2) | `events/tests/test_recurrence_scope.py`, `test_recurrence_scope_review.py` | 1 · 46 |
| Login lock after 5 wrong passwords (BE-A3) | `accounts/tests/test_login_lock.py` | 19 · 27 |
| Learning reset (BE-RESET) | `planning/tests/test_learning_reset.py`, `test_learning_reset_review.py` | 24 · 11 |
| In-app inquiry (BE-H4b) | `support/tests/test_inquiries.py` | 20 · 15 |
| Route history (recent and most used) | `events/tests/test_route_history.py` | 13 · 7 |
| Intro and coachmark "seen" on the profile (BE-H4) | `accounts/tests/test_guide_seen.py` | 0 · 16 |

That is 367 tests in 10 new files. The other 136 of the growth (1,795 → 2,298) are in existing
files: `reports/tests/test_summary.py` +67 (the 해요체 checks, BE-R1), `test_saved_places.py` +51
(the name rule, BE-H9), `test_security_audit.py` +10, `test_settings.py` +4, and 4 more in three
other files.

App test files added since the Iteration 3 snapshot (JVM unit unless marked):
`NavStateTest`, `HomeLabelsTest`, `TripTabLogicTest`, `ReportTabLogicTest`,
`ReportTabMappingTest`, `MeTabLogicTest`, `FirstRunGuideTest`, `GuideSeenRulesTest`,
`HelpFaqTest`, `TimeWheelTest`, `DurationWheelTest`, `PrepValueRulesTest`,
`AlarmTimeChoiceTest`, `ProbabilityRuleTest`, `RecurrenceScopeTest`, `RecurrenceScopeUiTest`,
`NicknameRuleTest`, `InquiryTest`, `LearningResetTest`, `WeeklyReportReminderLogicTest`,
`TagEditErrorTest`, and from the last Iteration 3 fixes of 11-06 – 11-07 `AddDraftTest`,
`SaveErrorsTest`, `TagAddErrorTest`, `HomeSetupErrorsTest`, `RouteChoiceRulesTest`,
`PrepReasonTest`, `SavedPlacesRepositoryTest`, `SavedHomeSyncTest`,
`AuthRepositoryEmailVerifyTest`; device tests `HelpScreenTest`, `PrepTimeScreenTest`,
`TimeWheelSheetTest`. `RiskChoiceJosaTest` was removed with the risk-choice screen ⑤, which the
alarm-time sheet replaced (`d296ce4`); `EndpointErrorsTest` was replaced by `SaveErrorsTest` and
`RouteChoiceRulesTest` in the Iteration 3 fixes (`6d6627b`).

---

## 4. Unit & Integration Testing — Results (Iteration 4)

- **Date:** 2026-11-20 for the app suites on `9496202`; 2026-11-19 for the backend and contract
  suites on `16b232e`, whose backend is the same (the run of 11-16 on `front-iter4` `a52d9b2` is kept
  in the "11-16" columns)
- **Commit:** `main` [`9496202`](https://github.com/snuhcs-course/swpp-2026-project-team-18/commit/9496202), the Iteration 4 final code: app 0.15.1 (16), server
  0.21.0; [CI run 98](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/44529297085) on the same commit passed all four jobs
- **Where:** a local run on Windows 11 with Python 3.12, Android Studio's JBR and an Android 36
  emulator (a second emulator, `SWPP_APP`, selected with `ANDROID_SERIAL`), with the CI commands
- **Commands:** as in Iteration 2, section 3.5; coverage summaries from
  `backend/scripts/coverage_summary.py` and `APP/scripts/coverage_summary.py`

### 4.1 Summary

| Component | Frameworks | Target | Final (`9496202`) | 11-16 | Iteration 3 | Command / Report |
| --- | --- | --- | --- | --- | --- | --- |
| App — Model: Domain | JUnit 4, JaCoCo | 80% | 97.5% ✅ | 97.2% | 97.1% | `./gradlew jacocoDebugUnitTestReport` → `app/build/reports/jacoco` |
| App — Model: Data | JUnit 4, fakes, JaCoCo | 60% | 71.3% ✅ | 70.0% | 67.1% | same |
| App — ViewModel | JUnit 4, JaCoCo | 30% | 7.3% ⚠️ | 7.1% | 6.6% | same |
| App — View | Compose UI Test, JaCoCo (device) | 15% on a device | 34.3% ✅ (11.2% on the JVM) | not measured | 15.8% | `./gradlew jacocoDebugAndroidTestReport` |
| App — Platform | JUnit 4, JaCoCo | 30% | 13.2% ⚠️ | 14.1% | 13.9% | `./gradlew jacocoDebugUnitTestReport` |
| Backend — Computation | pytest, pytest-django, pytest-cov | 90% | 95.6% ✅ | 95.6% | 95.0% | `python -m pytest --cov` → `backend/htmlcov` |
| Backend — API | pytest, pytest-django, pytest-cov | 85% | 96.2% ✅ | 96.2% | 96.0% | same |

The backend total is 96.0% (8,932 statements). The new `support` app (inquiries, 98.4%) is not
yet in the layer map of `backend/scripts/coverage_summary.py` and is shown there as "Other"; it
belongs to the API layer.

### 4.2 Tests run

| Suite | Level | Tests | Passed | Failed | Skipped | Time | 11-16 (`a52d9b2`) |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| Backend pytest | Unit 1,302 · integration 997 | 2,299 | 2,299 | 0 | 0 | 97 s | 2,298 passed |
| App JVM tests | Unit | 1,425 | 1,425 | 0 | 0 | with coverage, lint and the debug build | 1,221 passed |
| App device tests (Android 36 emulator) | Integration | 71 | 71 | 0 | 0 | 1 min 12 s with the coverage report | 55 of 56 passed |
| App–server contract (8 suites), without a Kakao key | Integration | 275 checks | 241 | 0 | 34 | — | the same |
| *Server 0.22.0 on `back-iter4` `0a66637` (not deployed), 11-20* | | | | | | | |
| Backend pytest | Unit 1,358 · integration 1,014 | 2,372 | 2,372 | 0 | 0 | 56 s | coverage 96.0% (computation 95.7%, API 96.2%) |
| App–server contract (8 suites), without a Kakao key | Integration | 275 checks | 241 | 0 | 34 | — | the same as 0.21.0 |

- **Lint** (part of the app job) failed once on the merged code and passes after the fix (section 2.2).
- **The device test that failed on 11-16** (it passes on the final code). `SignupScreenTest` — "서버가 닉네임을 거절하면 칸 아래와 카드에 이유가
  보이고 고치면 칸의 이유가 사라진다" (when the server refuses the nickname, the reason shows under
  the field and in the card, and editing the nickname clears the field's reason),
  `SignupScreenTest.kt:202`. After the nickname is replaced with "수연", the node
  `signup_nickname_error` still reads "쓸 수 없는 닉네임이에요". The test was added with the
  nickname work (H2-11) in `d296ce4`. The logs of CI runs 94 and 95 need a sign-in to read, so that this was the
  job's only failure is likely but not confirmed. It passes on `16b232e` and `9496202`.
- **App JVM tests:** 1,425 JUnit tests, none `@Ignore`d; the 204 new ones since 11-16 come with the add sheet,
  the alarm proposals, login lock, route choice and trip resume (for example `AlarmProposalTest`,
  `LoginLockTest`, `RouteChoiceLogicTest`, `RoutePrefillTest`, `TripResumeTest`,
  `LateAlarmProbabilityTest`). New device tests: `AlarmAfterStartSheetTest`, `LoginLockScreenTest`,
  `ProposalCardTest`, `ReportSummaryCardTest`, `RouteAutoFieldTest`, and in `17816cd`
  `ProblemReportRowTest`.
- **Contract suites:** the same 275 checks as Iteration 3; none of them covers the 0.21.0
  endpoints yet (those are covered by pytest only). The 34 skipped checks need
  `KAKAO_REST_API_KEY`.
- **End-to-end:** `qa/demo/run.py` (Iteration 2) was not rerun; its UI steps still use the
  pre-tab layout in places. The UAT (section 6) is this iteration's end-to-end check.

### 4.3 Coverage against targets

Five of the seven targets are met on the final code; ViewModel and Platform stay below (4.4). The
View target on a device is measured again (34.3%, against 15.8% in Iteration 3) now that every
device test passes. Since `17816cd` the coverage script counts the `reminder` package as Platform,
so there is no "Other" row in the app table any more. Domain and Data grew with the pure
logic of the new screens (`AlarmTimeChoice`, `ProbabilityRule`, `NicknameRule`, `Inquiry`,
`LearningReset`) and the report mapping (`ReportMapping`, tested by `ReportTabMappingTest`). The new tab and screen logic is in plain classes beside the
screens (`TripTabLogic`, `ReportTabLogic`, `MeTabLogic`, `HomeLabels`, `HelpFaq`), which are
tested on the JVM but counted as View.

### 4.4 Below target, and what we will do

| Layer | Actual | Why | Plan |
| --- | --- | --- | --- |
| ViewModel | 7.3% (30%) | `HomeViewModel` grew again with the tabs, sheets and reminders. The split planned in Iteration 3 was not done | Split `HomeViewModel` by tab in Iteration 5 together with the design-pattern refactoring, and test the state transitions with fake repositories |
| Platform | 13.2% (30%) | The alarm, tracking, background and calendar code (the packages `coverage_summary.py` counts as Platform) needs the Android framework, and Iteration 4 added few platform tests. The `reminder` package is in that map since `17816cd` | Device tests for the alarm receiver and the tracking service |

---

## 5. AI Module Testing

The plan (modules, metrics, targets, edge cases) is unchanged from
[Testing, Iteration 3, section 5.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter3%E2%80%90testing).

### 5.1 What changed in Iteration 4

| Module | Change | Tests |
| --- | --- | --- |
| LLM weekly summary | The prompt asks for 해요체 and forbids "~습니다" and "한번 ~해 보세요"; `check_text` now rejects a summary any sentence of which doesn't end in 해요체 (`not_haeyo`), and the template sentence is used instead. `PROMPT_VERSION` 2 → 4, so stored summaries are regenerated (BE-R1) | `reports/tests/test_summary.py` |
| Prep, travel, buffer | Learning reset deletes a user's observations and learned values in one transaction and recomputes the plans; uploads stamped before the reset are accepted but left out of learning (`ignored`) (BE-RESET) | `planning/tests/test_learning_reset.py`, `test_learning_reset_review.py` |
| On-time probability | The app previews the probability of any wheel time from the prep + travel distribution of risk-options (the cumulative value, uniform inside a bucket); the server returns the probability of a user-set time (`user_alarm_probability`). On 11-18 (`82e044e`) risk-options also fills the three quick picks' probability when only prep or only travel variance is known, from the same distribution the wheel reads; the plan's own `on_time_probability` stays empty then | `AlarmTimeChoiceTest`, `LateAlarmProbabilityTest`; `test_alarm_control.py`, `events/tests/test_risk_options.py` |

**On `back-iter4` (server 0.22.0, not deployed; section 2.2):**

| Module | Change | Tests |
| --- | --- | --- |
| On-time probability | One formula, P(prep + travel ≤ start − alarm), for the plan, the three quick picks, a new 1-minute wheel table, user-set times and proposals (`planning/on_time.py`, BE-P100, BE-H3c). A probability is given when either prep or travel variance is known; decimals 0.1–99.9 go in new `*_precise` fields, and the integer fields the app reads are capped at 99, so no screen says 100% | `planning/tests`, `events/tests/test_risk_options.py` |
| LLM weekly summary | The LLM is called from 1 arrival (was 3). Weeks with 1–2 arrivals get no rates or target in the prompt, and a reply with %, "목표" or "정시율" falls back to the template; a week in progress is summarized after Sunday 12:00. The summary and the calibration verdict count the same records (`judged_count`). `PROMPT_VERSION` 5 (BE-LLM1, BE-R2) | `reports/tests/test_summary.py`, `test_reports.py` |

### 5.2 Results and open items

- The unit tests of every module pass (section 4.2). They check that each calculation is
  implemented as specified (for example a 12–18 minute block becomes mean 15, sd 1.5; a parallel
  block counts by max; fixes worse than 150 m are dropped). They don't measure how well the alarm
  predicts real mornings; that is what N13, N14 and AT-21 are for.
- **The MAE targets (N13, N14) are still not measured**: real trips with decision-time route
  minutes remain too few. This moves to the beta of Iteration 5, where real users run the app for
  a week.
- **The guideline asks for a frozen evaluation set** of at least 30 cases committed with its
  thresholds before the results. The repository has no such file yet; the LLM summary is tested
  with constructed cases inside `test_summary.py` and the learning with constructed fixtures. The
  plan and the thresholds for the weekly summary are declared in 5.3 below, before any run.
- The training log of the daily runs of 11-07 – 11-15 (row counts per step, as in Iteration 3,
  section 5.2) was not collected: the Actions logs need a sign-in.
- **Feedback from the TA:** show the learning with concrete metrics and its gain over a baseline,
  and keep a dataset that replays the same situation. Planned for Iteration 5: a frozen set of
  constructed mornings (known prep and travel), run through the real training and alarm code with
  and without learning (raw Kakao, the declared prep, a fixed buffer), reporting MAE, the on-time
  rate and the slack left, committed before the run in the same way as 5.3.

### 5.3 Evaluation set for the weekly summary — plan and thresholds (declared 2026-11-16)

Declared before the set exists and before any run. The cases, the command and these thresholds
are committed to the repository together, by the server owner, before the first run; after that,
cases may be added but not removed or edited, and any addition is listed here.

| Item | Plan |
| --- | --- |
| Module | The LLM weekly summary (`reports/summary.py`, `reports/llm.py`): one paragraph from a finished week's figures, with a template sentence whenever the LLM is not allowed, fails or is rejected |
| Set | `backend/apps/reports/eval/weekly_summary_cases.json`, at least 35 cases, each the weekly figures (`FACT_KEYS`) plus the expected behavior |
| Cases | 10 ordinary finished weeks (3–7 arrivals, mixed results) · 5 weeks with many late arrivals · 5 weeks where the safety buffer moved up or down · 5 weeks with missing records or skipped events · 5 edge weeks (all on time, none on time, rates like 83.3%, one late day of 30+ minutes) · 5 weeks the LLM must not be called for (week not finished, fewer arrivals than `THIN_ARRIVALS`, older than `LLM_MAX_WEEKS_BACK`) |
| Ground truth | The figures are constructed by the team, so the expected facts are known exactly. No real user data is used |
| Assertion per case | Rule checks of `check_text`: at most 400 characters, Korean, no URL, every number taken from the figures, no dates or clock times, no "학습", every sentence in 해요체. A rejected or failed LLM answer must be replaced by the template. For the five not-allowed weeks: the template, and no LLM call. Plus a human rating of 10 allowed cases by two team members, 1–5 for "accurate and useful". No exact string match |
| Thresholds | LLM answers accepted by `check_text` on the first call ≥ 80% · shown summaries that pass the checks or are the template = 100% · invented numbers in shown summaries = 0 · template without an LLM call for not-allowed weeks = 100% · mean human rating ≥ 4.0 |
| Settings to record | `OPENAI_MODEL` at the time of the run (model name and version), no `temperature` or `max_tokens` sent (`llm.py:20`, reasoning models reject them), `PROMPT_VERSION` 4, 8 s per stage and 15 s per call (`llm.py:64–66`), commit hash |
| Command | `python manage.py eval_weekly_summary` (to be written with the set; prints each metric against its threshold) |
| Owner | Park Junha (set and command); human ratings by Kim Jinho and Kim Sooyeon, who don't build the set; results recorded here in Iteration 5 |

**Note added 2026-11-20 (4.3).** Server 0.22.0 on `back-iter4` changes the rules this set tests: the
LLM is called from 1 arrival instead of `THIN_ARRIVALS` (3), thin weeks get their own prompt and
checks, and the prompt version is 5. The set is built against the version that is deployed when it
runs; if that is 0.22.0, the five "not allowed" weeks become weeks with 0 arrivals, weeks in
progress before Sunday 12:00, and weeks older than `LLM_MAX_WEEKS_BACK`, and the thin weeks (1–2
arrivals) get their own cases. The thresholds stay.

---

## 6. Acceptance Testing

### 6.1 Plan

The UAT uses five user stories, chosen by risk and frozen; the sheet `team18-iter4-uat.xlsx` was
submitted on 11-13. Persona: *Anne, an undergraduate who wants to wake up as late as possible
without being late to school.* The test build is the APK submitted with the sheet, against the
shared server: 0.20.0 when the sheet was submitted, 0.21.0 from 11-16 15:46 KST, when
`back-iter4` was merged into `main` ahead of the plan to deploy on 11-19. Each session therefore
records the server version from `/api/health`. One teammate runs each session and one observes; nothing is fixed during
a session. After each session the tester fills in the SUS questionnaire and one usefulness
question.

| UAT requirement | User story | Acceptance tests (Requirements page) |
| --- | --- | --- |
| Alarm Setting | US-3: add an event with time, category, destination and route, and get an alarm right away | AT-4, AT-26, the past start time (event creation errors) |
| Alarm Ringing | US-5: the alarm fires on a locked screen and after a reboot | AT-6 `[CORE]`, silent mode, logout cancels the alarms |
| Detect Movement and Arrival | US-6: departure and arrival recorded automatically | AT-7 `[CORE]`, AT-8, the morning record closes on departure |
| Alarm Ringing in Harsh Conditions | US-11: tomorrow's alarm fires even if the server or network is down | AT-13 `[CORE]`, AT-14 `[CORE]`, airplane mode overnight |
| Singular Alarm Rings | US-26: only the first event of the day wakes me unless I turn others on | AT-27, the switch reset on adding an event, calendar import keeps manual switches |

The cases (Given · When · Then, positive and negative) are in the sheet; they are listed with
their results below.

### 6.2 Results — Cycle 1 (2026-11-16)

Source: the "tester 1" tab of the cycle-1 sheet (the submitted sheet, read on 2026-11-19). One
tester from another team, Cho JeongHyeon, ran it on 11-16 with the APK submitted on 11-13
(0.14.0, app `d296ce4`); the device field was left empty. The shared server was deployed to 0.21.0 at 15:46 KST
that day; which version the session hit was not recorded. Severity is the sheet's scale
(1 severe … 4 minor). Satisfaction is 1–5.

| # | Requirement | Case (Given → When → Then, shortened) | ± | Result | Satisfaction | Notes (tester's comment, translated) |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Alarm Setting | Home set → create an event with a place → the plan comes back and Home shows the alarm | + | ✅ Accepted | 4 | |
| 2 | Alarm Setting | Saved event → change time, place or route in "일정 수정" → recomputed; a new place asks for the route again | + | ❌ Rejected, severity 1 | | The time couldn't be moved earlier than the computed one (the button stayed disabled), and there was no button to change the place or route |
| 3 | Alarm Setting | Today's date → a start time already past → reason under the time field, nothing created, other fields kept | − | ❌ Rejected, severity 4 | | No event was created, but the message said it was |
| 4 | Alarm Ringing | Registered alarm, locked screen → the time comes, also after a reboot → full-screen alarm on time | + | ✅ Accepted | 3 | The screen shows a time but not what that time means |
| 5 | Alarm Ringing | Silent mode, media volume 0 → the time comes → rings and vibrates on the alarm stream | + | ✅ Accepted | 5 | |
| 6 | Alarm Ringing | Account A has alarms → logout → none of A's alarms ring on that phone | − | ✅ Accepted | 5 | |
| 7 | Detect Movement and Arrival | Tracking started at dismissal → leave home, then reach within 100 m of the destination → arrival confirmed at once, trip uploaded | + | ⏳ Not tested | | "Hard to test" (needs real movement) |
| 8 | Detect Movement and Arrival | Arrival recorded, network dropped during upload → resent → saved once | − | ⏳ Not tested | | "Hard to test" |
| 9 | Detect Movement and Arrival | Morning prep record open → departure detected → the record closes | + | ⏳ Not tested | | "Hard to test" |
| 10 | Harsh Conditions | 3 registered alarms → sync can't reach the server → all 3 stay, only a retry is scheduled | − | ⏳ Not tested | | "Hard to test" (a tester can't take the server down) |
| 11 | Harsh Conditions | Expired access token → refresh fails with 5xx or network → still signed in | − | ⏳ Not tested | | "Hard to test" |
| 12 | Harsh Conditions | Tomorrow's alarm registered → airplane mode overnight → fires on time | + | ⏳ Not tested | | "Hard to test" (needs a night) |
| 13 | Singular Alarm Rings | Two events the same day → no switch touched → only the earlier alarm is on | + | ✅ Accepted | 5 | |
| 14 | Singular Alarm Rings | A off, B on by hand → add a later event C → the day goes back to the automatic rule | + | ✅ Accepted | 5 | |
| 15 | Singular Alarm Rings | Manual switches on a day → import that day from the calendar → switches kept | − | ✅ Accepted | 5 | |

| Measure | Result |
| --- | --- |
| Testers, sessions | 1 tester, 1 session (11-16) |
| Cases passed | 7 / 15 accepted · 2 rejected · 6 not tested |
| Satisfaction of accepted cases | mean 4.6 (3–5, n = 7) |
| SUS · usefulness question | ⏳ not recorded in the sheet |
| Defects found | Case 2 (severity 1) and case 3 (severity 4), both in Alarm Setting; fixed in 0.15.0 (below) |

**Overall comment (translated, shortened).** The button that confirms a route sits below the whole
route list and was hard to find; setting an alarm takes long; when a field is missing only the
button turns grey, with no reason; repeating events should be able to skip the route choice; the
UI is dense and not easy to read at a glance.

**What changed for cycle 2** (build 0.15.0, `main` `fffab60`, 11-17):

| Cycle 1 finding | Change in 0.15.0 |
| --- | --- |
| Case 2: the time can't be moved earlier | Any wheel time can be saved as the user's own alarm (server 0.21.0 `PUT events/{id}/alarm/time`) |
| Case 2: no way to change place or route when editing | The edit screen shows "어디로 가요?" (where to?) and "어떻게 가요?" (how?) |
| Case 3: "added" message though nothing was created | A past start time is refused before saving (`PastTimeRule`) |
| A disabled button with no reason | The add sheet names what is missing: "도착지 · 도착 시각 · 이동 경로를 정해 주세요" (set the destination, arrival time and route) |
| Setting an alarm takes long | A new "알람 추가" (add alarm) sheet with three required fields; the title is optional |
| The route button sits below the list; skipping the route for repeating events | Still open in 0.15.0; the route choice screen was redrawn afterwards (`e598e97`, in the Iteration 4 final build) |

### 6.3 Cycle 2 (2026-11-23)

**Plan.** Following the course notice for cycle 2 (core features and the user flow, within 45
minutes), the sheet was rewritten on 11-17 as one 21-step flow of about 40 minutes, written
against build 0.15.0 (`fffab60`) and server 0.21.0; the session is on 11-23, in Iteration 5. "Detect Movement and Arrival", which can't be checked in a
classroom, was replaced by "Alarm Control" (see why the alarm is at that time, then change it);
movement and arrival move to the seven-morning device test (AT-24) and the beta. Harsh conditions
became what a tester can create: airplane mode with the offline Home. The tester sets an alarm 6–8
minutes ahead with the wheel so that it rings within the session, in silent mode and after
snooze. Steps 8 and 9 rerun cycle-1 cases 3 and 2. The rows are in `SWPP-PJ-iter4/uat/cycle2`
(team notes, outside the repository).

**Results.** ⏳ After the session of 11-23; they go here with the SUS and the usefulness
question.

AT-24 (seven mornings in a row on a Galaxy phone) is not part of either sheet and is still open.

---

## 7. Heuristic Evaluation — Applying the Findings

The findings of the heuristic evaluation of 11-04 are in
[Testing, Iteration 3, section 7](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter3%E2%80%90testing).
In Iteration 4 the PM grouped them into eleven themes (H2-1 to H2-11) with the code location of
each finding, and drew one redesigned Figma frame per finding in the section "피드백 적용"
(node `535:9`, 35 frames; the overview board `560:1897` lists the open decisions). The app work
follows those frames.

Severity is the highest rating any evaluator gave (0 none · 1 cosmetic · 2 minor · 3 major ·
4 catastrophe). "App" means the Iteration 4 final code on `main` `9496202` (re-checked on 11-19 for
`16b232e` and on 11-20 for the three commits after it; 4.0 described `d296ce4`); "server" means server 0.21.0 (merged into `main` and deployed on 11-16).
The statuses are checked in the code and its tests; none was run end to end against the shared
server except through the UAT (section 6).

### 7.1 Issue → change → result

| Theme | Issue (severity, evaluators) | Change | Result |
| --- | --- | --- | --- |
| H2-2 | Home shows too much at one level; nothing stands out; hard to move around (3; Teams 6 and 8) | Four bottom tabs (홈 · 이동 · 리포트 · 내 정보) with one back stack each. Home: today's date, one large next-alarm card, then today and tomorrow as plain rows; the report, calendar and routine cards moved to the report and me tabs. A trip tab for the next trip; a me tab of grouped rows with their current values (Figma `540:123`, `545:1080`, `546:1943`, `547:1244`) | ✅ app (`47ee685`; the in-progress trip card on Home since 4.1). Tested by `NavStateTest`, `HomeLabelsTest`, `TripTabLogicTest`, `ReportTabLogicTest`, `MeTabLogicTest`. The trip tab still sends a moving trip to the decision screen ④ (`TripTabScreen.kt:546`) |
| H2-1 | Developer wording and internal explanations on screen (3; Team 1, Team 6) | A wording guide (28 lines) in Figma `554:1897`; the new screens written in 해요체 without internals (no τ, no "카카오와 연결 중"); every server text in 해요체 and LLM summaries checked for it (BE-R1) | 🚧 server done; `fffab60` ("개발자 말투 수정", developer wording fixed) and `17816cd` rewrote most app strings. A scan of the string literals finds 351 "~함 / ~음 / ~됨" style strings at `d296ce4`, 79 at `16b232e` and 61 at `9496202`: about 57 short status labels ("기록 없음", "꺼짐 · …") and about 4 sentence-like lines (for example `CalendarLink.kt:88` "연동할 캘린더를 고를 것", `AuthRepository.kt:136`). τ is still shown in a few places (`AddEventScreen.kt:101`, `TagAddDialog.kt:67`) |
| H2-3 | The computed alarm can't be edited or approved (3; Team 6) | An alarm-time sheet from Home and the decision screen: three presets and a wheel that previews the on-time probability; the risk-choice screen removed. Server: a user-set time that survives recomputes, "확인 전 / 확인함" (not confirmed / confirmed), "바꿀까요" (change it?) proposals with a deadline (BE-H3) | ✅ app since 4.1: any wheel time is saved as the user's own alarm, with revert (`UserAlarmRule`); the new-event sheet confirms the alarm (`AlarmConfirm`); the "바꿀까요" proposal card, a heads-up and the deadline alarm (`ProposalCard`, `ProposalDeadlineReceiver`); since `17816cd` Home, ④ and the sheet show the same server probability for the time that rings (`ConfidenceCopyTest`). Tests `UserAlarmRuleTest`, `AlarmProposalTest`, `AlarmConfirmTest`, device `ProposalCardTest`, `AlarmAfterStartSheetTest`. Still missing: confirming again from ④ after a recompute |
| H2-4 | No help or tutorial (2; all three teams) | Three intro pages after sign-up, a one-time Home coachmark, a help screen with eight questions and search, an "i" sheet for the on-time probability, a contact sheet; "seen" stored on the account (BE-H4) | ✅ app (`47ee685`; the contact sheet in `d296ce4`; the reply-email check since 4.1; a "문제 신고" (problem report) row in me › 도움 since `17816cd`, `ProblemReportTest`, device `ProblemReportRowTest`; `HelpScreenTest`, `HelpFaqTest`, `GuideSeenRulesTest`). One help answer still names the old button '지각 위험 바꾸기' (`HelpFaq.kt:112`); it is [시각 바꾸기] now |
| H2-5 | The clock dial is hard; the jump to minutes surprises (2; Team 1, Team 8) | A scrolling time wheel (hour, minute, AM/PM columns, no automatic jump) and a duration wheel for prep time; the prep screen redrawn with −/+ and quick chips | ✅ app (time wheel `47ee685`, duration wheel and prep screen `d296ce4`; the alarm wheel switches to 1-minute steps when needed; `TimeWheelTest`, `DurationWheelTest`, `TimeWheelSheetTest`, `PrepTimeScreenTest`) |
| H2-6 | Text buttons look like plain text (2; Team 1) | Four button levels in Figma `546:2715`: one filled button per screen, grey secondary, icon tiles, whole-row buttons | 🚧 partly: a gray secondary retry button (`JitButton.kt:53`, six screens including ④'s load-error card), icon tiles on ④, one filled button on the route choice ⑬. No app-wide pass: some actions are still plain orange text ("추천 시각으로 되돌리기", "되돌리기") |
| H2-7 | Back only with the on-screen button (2; Team 1) | Predictive back gesture; fix the sign-up screen, where a back swipe closes the app | 🚧 since `17816cd`: back on sign-up returns to login instead of closing the app, and stays put while a request is running (`LoginActivity.kt:160`, `AuthViewModel.onSystemBack`); in the main app the system back does what ‹ does (`SystemBack.kt`; `SystemBackTest`, `AuthSystemBackTest`, `AuthBackWiringTest`). Not built: the in-app predictive-back preview (the screen following the finger, Figma `547:2427`) |
| H2-8 | Adding an event in a hurry takes too many steps (2; Team 1) | An "알람 추가" (add alarm) sheet with three required fields (where, arrive by, route) for every new event (Figma `545:192`); the server's route history API (recent and most-used routes) for one-tap reuse | ✅ app since 4.1 (`fffab60`): the "알람 추가" sheet with three required fields and a line that names what is missing (`AddEventSheet`, `AddRequired`), a past start time refused before saving (`PastTimeRule`), recent-destination chips from `routes/history?sort=recent` and route prefill (`RecentDestinations`, `RoutePrefill`); since `17816cd` re-picking the same place keeps the route and a draft follows a home move (`AddEndpointsTest`). Tests `AddRequiredTest`, `AddSheetRuleTest`, `PastTimeRuleTest`, `RecentDestinationsTest`, device `RouteAutoFieldTest`. Not used yet: most-used routes (`sort=frequent`) |
| H2-9 | Choosing "집" (home) by mistake can't be undone; nothing warns about a duplicate home (1; Team 8) | Undo after switching the destination to home; the name field refuses "집" and duplicates; the server checks the same rule (409 `saved_place_label_duplicate`, BE-H9) | ✅ app since 4.1: undo after switching the destination to home (`AddEventScreen.kt:1109`), the name rule at the field (`SavedHomeLabel`, `SavedHomeLabelTest`), the server's 409 shown (`HomeSetupErrors.kt:20`). A saved home can't be renamed |
| H2-10 | What the route colors mean is unclear (1; Team 8) | Line names inside the route bar, a legend, dotted walking, a color-guide sheet (Figma `546:1043`, `547:1415`) | 🚧 partly: the route choice ⑬ was redrawn (`e598e97`) with a bar of mode icons, minutes and line colors (`RouteChoiceScreen.kt:555`) and the line names below it; walking is dotted on the map. No legend or color-guide sheet; line names are not inside the bar |
| H2-11 | A failed nickname doesn't say why (1; Team 1) | A hint and character count under the nickname field, the 20-character rule shown while typing, the server's reason under the field and in a red card | ✅ app (`d296ce4`, `NicknameRuleTest`; the live password-mismatch line since 4.1). The device test that failed in 4.0 (`SignupScreenTest`) passes on `16b232e` (section 4.2) |

### 7.2 Unresolved, and why

| Theme | Why it is not done | Plan |
| --- | --- | --- |
| H2-7 (rest) | The system back now works everywhere (`17816cd`); the predictive-back preview is a design extra | Iteration 5, if time allows |
| H2-6, H2-10 (rest) | Lower severity (1–2); partly done with the redrawn screens | Iteration 5: the button levels app-wide, a legend for the route bar |
| H2-1 (rest) | About 4 sentence-like lines, about 57 short labels and the τ symbol remain, spread over many files | Iteration 5, with the wording guide |
| H2-3 (rest) | Confirming was moved to the new-event sheet on 11-16; confirming again after a recompute was not designed | Decide in Iteration 5 whether ④ needs it |
| H2-4 (rest) | One help answer names a button that was renamed | A one-line fix in `HelpFaq.kt` |

The UAT cycle-1 tester raised three of the same points (section 6.2): no reason on a disabled
button (H2-8, done), a hard-to-find route button (H2-10, ⑬ redrawn after cycle 2) and a dense screen
(H2-2).

---

## 8. Alpha & Beta Testing

To be completed in Iteration 5.
