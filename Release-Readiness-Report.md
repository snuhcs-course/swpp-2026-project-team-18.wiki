# JustInTime — Release Readiness Report

Team 18 · SWPP 2026 · Final (1.2, 2026-12-13)

## At a glance

| | |
| --- | --- |
| **Decision** | **Conditional Go.** The release build is pinned and passed the phone re-check (C3 ✅); release once every alarm with no ring record is explained (C1). If an alarm was missed because of the app and is not fixed, the decision is No-Go. |
| **Evaluated build** | `main` **`d32ea2e`** (app 0.19.2, versionCode 22), server code of `09d2f47` on the shared Render server (reports 0.23.0). |
| **Beta** | KST 12-06 – 12-12 (7 days; planned 12-07 – 12-11) on app 0.19.0. |
| **Testers** | **8**: 4 in-class (the alpha testers of 11-30) and 4 out-of-class (invited, signed up during the beta). |
| **Works** | Alarms that rang were on time (p95 1.19 s, target ≤ 5 s). 0 crashes, 0 ANRs, 0 server errors in 1,647 requests. After an alarm, 7 of 8 dismissals led to a recorded departure and arrival. Final survey favourable, no help requests. |
| **Does not work yet** | 1 of 5 alarms of the out-of-class testers (5 of 14 across all accounts) has no ring record, cause unknown. Only 2 of 4 new testers set an alarm within 24 h. Learning not yet shown in the field (7 trips, 12 needed). No new LLM summary was generated up to the data extract (12-12 afternoon); by design the beta week could first be summarized after Sun 12-13 12:00. |
| **AI** | Guarded and safe to ship; benefit proven only on the controlled set (N13, N14 met; AT-21 sign test failed). Weekly summary v6 meets every threshold offline. |
| **Top next steps** | P0: triage the alarms with no ring record. P1: longer field run to 12+ trips; fix first-alarm drop-off. |

Status marks: ✅ met · ⚠️ partly met · ❌ not met · ⏳ open · "insufficient data" = below the plan's minimum sample.

This report evaluates the beta against the
[Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan) (v1.3).
Details live in [Testing, Iteration 5](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing);
this page summarizes them and links there.

---

## 1. Executive Summary and Release Decision

### 1.1 What was evaluated

| Item | Value |
| --- | --- |
| Evaluated build | `d32ea2e0a6f940f45f5c91ca34f2c39abe93d61d` (12-13), the latest `main`. CI passed all four jobs on it. |
| Submitted APK | `team18-final.apk`: release build 0.19.2 / 22, team release key (certificate SHA-256 `09cdd396…6097fe`), file SHA-256 `5e589e08…b455de` (checked with `aapt2` and `apksigner`). |
| Beta app | 0.19.0 / 20, first built from `d143bd1` on 12-06 and rebuilt on 12-09 and 12-10 under the same version. Requests by version: 0.19.0 1,226, 0.18.0 42 (one account stayed on an older build). |
| Server | Shared Render server running `main`'s server code. 0.23.0 throughout the beta; the account-deletion endpoint of `09d2f47` was deployed on 12-13 (`POST auth/me/delete` answers 401 without sign-in). `d32ea2e` changes no server code. |
| Testers | Plan: about 3 in-class and about 4 out-of-class. Actual: **4 in-class + 4 out-of-class = 8**. The 4 out-of-class testers are the 4 accounts that signed up during the beta (T1–T4). The 4 in-class testers signed up at the alpha (11-30) and are among the 6 earlier accounts that were active in the beta. |
| Distribution | Signed APK file given to each tester (team, 12-13). The plan named the ONE store listing first and the APK as fallback. |
| Changes after the beta build | `839b2ac` boarding and transfer stops on route cards; `09d2f47` home "현재 위치 사용", add calendars later, shorter terms links, in-app account deletion; `d32ea2e` place picker shows the chosen place with ✓ instead of a "변경" link that cleared it. All three answer tester feedback; none was in the testers' build. |

### 1.2 Which numbers describe which testers

The server cannot tell testers from other accounts, so the figures come in two views:

- **Out-of-class cohort (T1–T4, n = 4).** Per-tester figures from `beta_summary`.
- **All active accounts (n = 10).** The 4 out-of-class testers plus the 6 earlier accounts, which include the 4
  in-class testers and may include team members' own accounts. Used where the cohort is too small.

A per-tester run over exactly the 8 testers needs their account IDs (`beta_summary --users`), which only the PM's
private consent list holds. It was not run before submission; it must be run before the request logs are purged on
2027-01-05.

**Denominators.** Adoption metrics (O2 first alarm, O3 active days and retention) count every tester who signed up,
including one who never set an alarm (T4): leaving them out would hide exactly the drop-off these metrics exist to
catch. Accuracy metrics (ring delay, trip completion, MAE) only exist for events that happened, so they already cover
only testers who used the feature; their *n* is given each time.

### 1.3 Key findings

| Objective (plan) | Result | Status |
| --- | --- | --- |
| O1 Alarm rings reliably | Ring delay p95 1.19 s (cohort, n = 4), 1.53 s (all, n = 9). 0 crashes, 0 ANRs. **1 of 5 cohort alarms (T1) and 5 of 14 overall have no ring record**. | ⚠️ open (C1) |
| O2 First alarm without help | 2 of 4 new testers within 24 h (target ≥ 80%); median 972.8 min (target ≤ 10). Survey: set-up without help ✅, 0 help requests. | ❌ |
| O3 Real use | Retention 4 of 4 ✅; active days 4.5 of 7 ❌; alarm mornings median 0.5 ❌; trip completion 2 of 3 cohort ❌, 7 of 8 all ✅. | ❌ |
| O4 Learning beats a fixed plan | 7 completed trips (12 needed); travel error 2.7% below raw Kakao. | insufficient data |
| Course telemetry | 0 server errors / 1,647; median 29 ms, 89.3% under 500 ms, p95 1,104 ms (Kakao routing is the slow tail). | ⚠️ |
| AI, controlled | N13, N14 ✅; AT-21 sign test ❌ (p = 0.791); weekly summary v6 ✅ (two human raters). | ⚠️ |
| AI, beta | 0 LLM calls up to the extract (12-12 afternoon), so no new summary; the 24 report views showed the template or a summary stored before the beta (not checked); reason in 3.3. | not measured |

Unplanned findings: the beta app was 0.19.0, not the planned 0.22.0, and five commits shared that version; no GitHub
issue was filed and the plan's labels were never created; 0 in-app problem reports; the nightly learning job ran
7.6–16.9 h late every night; 14 internal UI inconsistencies (triaged in 4.4); account deletion reached the server only
on 12-13.

### 1.4 Release decision: Conditional Go

**Why Go.** Alarms that rang were on time on testers' own phones, in line with UAT cycle 2 (16 of 16 ringing steps)
and the five-morning device run (AT-24). The app, server and build are stable: 0 crashes and 0 ANRs (Crashlytics),
0 server errors, CI green on `d32ea2e` (backend 3,095 tests, 96.1% coverage; 1,961 JVM tests; 134 device tests). The
chain after the alarm works (7 of 8). The AI features are guarded: a summary that fails the checks is never shown,
learning stays within its bounds, and a failed recompute keeps the last good alarm. Testers reported no problems in the
final survey.

**Why conditional.** The plan allows 0 alarms missed because of the app, and alarms with no ring record are not yet
explained. The release build itself is pinned and re-checked (C3).

| # | Condition | Verified by | Status (12-13) |
| --- | --- | --- | --- |
| C1 | Each alarm with no ring record is traced to a cause outside the app (phone off, force-stop, battery saver, late upload), or the app cause is fixed with a test that fails before and passes after. | Triage table in Testing 8.2.1; the fix's test in CI; a phone check. | ⏳ Open: accounts identified (2.3), cause not yet. |
| C2 | No crash on the alarm path and 0 ANRs in the beta. | Crashlytics | ✅ 0 crashes, 0 ANRs |
| C3 | Release build pinned: git tag on `d32ea2e`, server commit confirmed in the Render deploy log, S1–S5 and account deletion re-run on a phone with `team18-final.apk`. | Tag; deploy log; phone results. | ✅ Met (12-13): tag [`v0.19.2`](https://github.com/snuhcs-course/swpp-2026-project-team-18/releases/tag/v0.19.2) on `d32ea2e`; the Render deploy shows the latest `main` server code; S1–S5 and account deletion passed on a phone with `team18-final.apk` (Kim Sooyeon). |

O2, O3 and O4 limit how useful the app is, not whether it can be relied on, so they are P1 work (5.2), not conditions.

### 1.5 Plan vs actual

| Plan item | Plan | Actual | Effect |
| --- | --- | --- | --- |
| Beta app version | 0.22.0, `versionCode` raised with each fix. | 0.19.0 (20) for five commits; 0.19.2 (22) only in `d32ea2e`. | Builds identified by commit, not version. |
| Period | 5 days, 12-07 – 12-11 | 7 days, 12-06 – 12-12 afternoon | O3 thresholds scaled by `beta_summary`. |
| Testers | ~3 in-class, ~4 out-of-class. | 4 + 4 | Per-tester figures cover the 4 out-of-class testers (1.2). |
| `upstream_ms` split | Server time judged on N8 / N9 | Not built | N8 / N9 not judged; total time reported. |
| Bug tracking | GitHub issue per defect, labelled. | 0 issues; labels not created | Defects traced by commit |
| Distribution | ONE store listing, APK as fallback. | Signed APK to every tester. | Testers could stay on an older APK (one account on 0.18.0). |
| Tester chat | KakaoTalk open chat | Slack `testing-team18` | — |
| LLM summary in the beta | First-call acceptance ≥ 80% on real weeks. | 0 calls | Not measurable (3.3) |

---

## 2. Quantitative Telemetry Analysis

### 2.1 Data sources

| Source | Gives | Notes |
| --- | --- | --- |
| Final extract (PM, 12-12): `telemetry_daily` (S-4), `beta_summary` (S-6), read-only queries | Daily usage, per-route latency, per-tester O1–O4. | Shared database, read-only, no names, places or coordinates. Definitions: [`telemetry-daily.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/09d2f47/docs/iter5/telemetry-daily.md), [`beta-summary.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/09d2f47/docs/iter5/beta-summary.md) |
| Firebase Crashlytics | Crashes, ANRs | Read by the team on 12-13: 0 and 0. |
| Final survey and Slack tester channel | O2 survey item, comments, help requests. | Team summary (12-13): all responses favourable; no setup or usage questions. |
| GitHub Actions | CI results, nightly training times. | `gh run list`, 12-13 |

The interim extract of 12-09 (used on the poster, labelled "data as of 2026-12-09") is superseded.

### 2.2 Usage

| Date | Active users | Sign-ups | Events created | Alarm rang | Dismissed | Departures | Arrivals | Weekly report views | Requests |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 12-06 | 3 | 1 | 4 | 0 | 0 | 0 | 0 | 6 | 159 |
| 12-07 | 6 | 1 | 7 | 1 | 1 | 1 | 2 | 4 | 252 |
| 12-08 | 6 | 0 | 5 | 3 | 2 | 2 | 2 | 4 | 234 |
| 12-09 | 5 | 0 | 2 | 3 | 2 | 2 | 1 | 2 | 209 |
| 12-10 | 6 | 1 | 3 | 2 | 2 | 2 | 2 | 3 | 336 |
| 12-11 | 6 | 0 | 1 | 2 | 2 | 1 | 1 | 4 | 219 |
| 12-12 | 8 | 1 | 6 | 0 | 0 | 0 | 0 | 1 | 238 |
| **Total** | – | **4** | **28** | **11** | **9** | **8** | **8** | **24** | **1,647** |

Most-used features (signed-in requests, 1,268 in all): Home event list 318, profile 306, routine blocks 85, saved
places 81, alarm-log upload 79, route choice 44, weekly report 24, place search 24, alarm confirmations 12, event
creation 10. Alarm-time changes 1, proposal rejections 1, in-app problem reports 0. Full table in
[Testing 8.2.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#821-beta-results).

**Reading.** The core loop was used, but thinly: 44 route lookups, 9 alarms rang, 8 trips. Testers opened the app on
most days but rarely woke up with it.

### 2.3 Reliability (O1)

| Metric | Definition | Threshold | Result | Status |
| --- | --- | --- | --- | --- |
| Ring delay | first `fired` − `alarm_at` | p95 ≤ 5 s (N2) | Cohort p50 0.25 s, p95 1.19 s (n = 4); all p95 1.53 s (n = 9) | ✅ |
| Alarm with no ring record | alarm in force with no `fired` within 60 s; moved or cancelled alarms excluded. | 0 caused by the app | Cohort 1 of 5 (T1); all 5 of 14 | ⏳ C1 |
| Crashes / ANR rate | Crashlytics | crash on alarm screen = S1; ANR < 1%. | 0 / 0% | ✅ |
| Server errors | 5xx ÷ requests | reported | 0 of 1,647 | — |

**Which accounts.** The 5 alarms belong to two accounts: **T1** (an out-of-class tester, 1 of their alarms) and
**one earlier account with 4 of 4** (an in-class tester or a team member; the extract does not say which). One cause
on that phone could explain all four.

**What the records can and cannot say.** The app writes a `fired` record when the alarm rings and uploads it later
through a background worker (`AlarmLogQueue`, `ObservationUploadWorker`). So a missing record means one of: the phone
was off; the app was force-stopped (Android then deletes all its scheduled alarms; this is the cause the team found for
the missed alarm of 10-27); a battery saver blocked the alarm; or the alarm rang but its record was never uploaded.
Crashlytics shows no crash, so an app crash is unlikely. Telling these apart needs, per alarm, whether that account
uploaded any later alarm log, opened the app afterwards, or had a newer plan, plus asking the two testers. That query
needs database access the report's authors did not have on 12-13, so C1 stays open.

### 2.4 Performance

`duration_ms` is server processing time (no network). The course asks for under 500 ms.

| Scope | n | p50 | p95 | Under 500 ms |
| --- | --- | --- | --- | --- |
| All signed-in requests | 1,268 | 29 ms | 1,104 ms | 89.3% |

| Group | p95 ≤ 500 ms | Over 500 ms at p95 |
| --- | --- | --- |
| Reads (profile, routines, saved places, event detail, tags, history, weekly report, calibration) and alarm confirm / skip | ✅ all | — |
| Our server's own work | — | Home event list 609 ms, alarm-time options 635 ms, alarm-log upload 596 ms, trip upload 1,150 ms (it recomputes plans). |
| Waits on Kakao / transit / sign-in | — | route candidates 5,445 ms (p50 3.5 s), event create 2,188 ms, recompute 1,678 ms, event edit 929 ms, place search 593 ms, social sign-in 914 ms, email sign-in 2,312 ms. |

N8 (`POST events`, recompute ≤ 300 ms) and N9 (route candidates ≤ 2 s) are defined on server time without external
calls; `upstream_ms` was never built, so they are **not judged**. The Render free plan sleeps after 15 min, so part
of the tail may be cold starts (estimate).

### 2.5 Workflow (O2, O3)

| Metric | Threshold | Result | Status |
| --- | --- | --- | --- |
| First alarm within 24 h of sign-up | ≥ 80% | 2 of 4 (T1 4.9 min, T3 6.1 min, T2 ~32 h, T4 none) | ❌ |
| Time to first alarm, median | ≤ 10 min | 972.8 min | ❌ |
| "I could set it up without help" (survey) | ≥ 80% agree | Favourable (team summary of the final survey). | ✅ |
| Help requests during setup | counted | 0 | ✅ |
| Active days, median | ≥ 4 of 5, scaled to 7 | 4.5 of 7 (cohort) | ❌ |
| Alarm mornings, median | ≥ 3 of 5, scaled | 0.5 (cohort); 4 of 10 accounts had an alarm ring. | ❌ |
| Retention to the end | ≥ 60% | 4 of 4; all 90% | ✅ |
| Dismissal → departure → arrival | ≥ 70% | Cohort 2 of 3; all 7 of 8, every arrival by GPS. | ❌ cohort (n = 3), ✅ all |

**Reading.** The testers who finished setup reached an alarm in 5–6 minutes and said setup was easy, yet half of the
new testers did not set an alarm on the first day. The survey and the logs disagree, so the drop-off is probably not
confusion but motivation or timing (nothing to wake up for that week). This is a guess; the next field run should ask
at the point of drop-off.

### 2.6 Learning in the field (O4)

| Metric | Threshold | Cohort (n = 2) | All (n = 7) | Status |
| --- | --- | --- | --- | --- |
| Prep MAE (N13) | ≤ 12 min | 4.54 min | 11.91 min | insufficient data |
| Travel error vs raw Kakao (N14) | ≥ 20% lower | 12.9% lower | 2.7% lower | insufficient data |
| Calibration, τ 0.90–0.95 bucket (N15) | gap ≤ 0.10 | — | 0.80 on time (n = 5), gap −0.10 | insufficient data |
| On-time rate (AT-31) | reported | 1 of 2 | 6 of 7 vs promised 0.864 | — |

The single late trip has not been classified by the plan's failure classes (4.4 of the plan); one trip cannot change
the conclusion, which is that the field does not yet support the controlled gain.

### 2.7 Limitations

Small samples (4 testers in the cohort, 7 trips overall; every O4 metric is below its minimum of 12 trips). Per-tester
figures cover the 4 out-of-class testers only (1.2). No server/external latency split. Several builds report 0.19.0.
The cause of a missing ring record cannot be read from server records. Crash and ANR counts are console totals; a crash
on a phone where the app never started again would not be reported.

---

## 3. App-Specific AI Quality Evaluation

### 3.1 Features and criteria

| Feature | Criteria (plan 4.1, 4.3) |
| --- | --- |
| M1 Prep estimate (dismissal → leaving) | N13: prep MAE ≤ 12 min |
| M2 Travel correction per route, time of day, walking speed | N14: MAE ≥ 20% below raw Kakao |
| Buffer and on-time probability | N15: calibration gap ≤ 0.10; AT-21: significantly less slack than a fixed buffer at the same on-time rate. |
| LLM weekly summary | First-call acceptance ≥ 80%; shown text passes the checks or is the template (100%); 0 invented numbers; rating ≥ 4.0. |

### 3.2 Controlled evaluation

**Learning vs a fixed buffer** (126 constructed mornings of 7 users, thresholds committed before the single run;
[`learning-baseline-eval.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/839b2ac/docs/iter5/learning-baseline-eval.md),
[Testing 5.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#51-learning-against-a-fixed-buffer-baseline-at-21-n13-n14)):

| Metric | Result | Threshold | Status |
| --- | --- | --- | --- |
| Prep MAE (N13) | 4.31 min (declared prep alone 6.76) | ≤ 12 | ✅ |
| Travel MAE reduction (N14) | 48.7% | ≥ 20% | ✅ |
| Slack at matched on-time rate | 30.8% less | ≥ 20% | ✅ |
| Sign test on per-morning slack (AT-21) | p = 0.791 | ≤ 0.05 | ❌ |

**Weekly summary, `PROMPT_VERSION` 6** (42 frozen weeks, `openai/gpt-4.1-mini`;
[Testing 5.2.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#521-prompt_version-6-2026-12-03)):
first-call acceptance 0.892 ✅, shown text valid 1.000 ✅, invented numbers 0 ✅, template for not-allowed weeks 1.000
✅, mean rating 4.1 from two human raters ✅ (rater 1: 4.8, rater 2: 3.4).

### 3.3 Beta-use evidence

| Feature | Beta (12-06 – 12-12) | Status |
| --- | --- | --- |
| M1, M2, buffer | 7 trips: prep MAE 11.91 min, travel 2.7% below Kakao, 6 of 7 on time. | insufficient data |
| LLM summary | 24 weekly report views and **0 LLM calls** up to 12-12 afternoon, so no new summary was written. A view shows the template or a summary stored earlier for the same figures; which one each view showed was not recorded. | not measured |

**Why there were no LLM calls.** `llm_allowed` in
[`summary.py`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/d32ea2e/backend/apps/reports/summary.py)
calls the LLM for a week only if (a) the week has at least one recorded arrival and (b) the week is finished, or it is
past **Sunday 12:00 KST** of that week. The beta fell on the week of Mon 12-07 – Sun 12-13, so its summary could not
be generated before 12-13 12:00, after the extract. The previous week (11-30 – 12-06) had no arrivals for the new
testers, whose first arrival was on 12-07. Both rules are by design (don't summarize a half-finished or empty week).
The first real summaries are expected on weekly-report views after 12-13 12:00; that also depends on the OpenAI key
being set on the shared server, which the repository cannot show. Check: `LlmCall` rows dated 12-13 or later.

**Unplanned: nightly learning ran late.** The training workflow, scheduled for 23:17 KST, started 7.6–16.9 h late on
all six nights (GitHub's scheduler); five runs started after 09:00, so morning alarms used the day-before-yesterday's
route and buffer learning. Prep learning is not delayed (an uploaded departure triggers a recompute).

### 3.4 Successes, failures, user impact

| | Evidence | User impact |
| --- | --- | --- |
| ✅ Wrong declarations corrected | Controlled: slow-prep user's MAE 9.66 → 1.99 min; slow walker's travel error 10.34 → 1.79 min. | Alarm moves toward the user's real pace. |
| ✅ Safe summaries | v6: 0 invented numbers; a failing text is never shown. | No wrong figures on screen. |
| ❌ Cold start | New user late on the first three mornings (up to 3.9 min) until the buffer grew. | First mornings can be a few minutes late. |
| ❌ Probability over-promises | Controlled 0.993 promised vs 0.933; beta 0.80 in the 0.90–0.95 bucket. | On-time % shown may be too high. |
| ❌ Little gain where Kakao is right | Beta: 2.7% | Little benefit so far |
| ❌ Learning applied late | 3.3 | Next morning may use older learning. |

### 3.5 Reliable enough to release?

**Yes, as guarded features; no claim of better accuracy yet.** The summary is always valid or replaced by the
template; learning starts from the user's own values and moves the alarm by minutes, never removes it. But AT-21
failed its declared test and the field has 7 trips, so release text should not say the alarm beats a fixed buffer
until N13–N15 are judged on 12+ real trips. The AI features are not a release condition; O1 is.

---

## 4. Defects, Regression Evidence, and Test Readiness

### 4.1 Defects by severity and status

Severity: UAT scale 1 (severe) – 4 (minor) for alpha; plan 5.3 S1–S4 for beta. Details:
[Testing 8.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#81-alpha-testing)

| Source | Severity | Items | Status |
| --- | --- | --- | --- |
| Alpha (11-30) | 2 | A-1 alarm not on lock screen; A-2 usual route missing; A-3 repeating alarm time; A-4 buttons cover content; A-5 no "when to leave". | 5 fixed (server 0.23.0, app 0.19.0) |
| Alpha | 3–4 | A-6, A-7, A-8, A-9, A-9b | 5 fixed |
| Alpha | 4 / unrated | A-11 "매일"; A-14 built-in alarm link; A-13 alarms without a route; A-10 Kakao login; A-12 morning traffic. | Won't fix; won't fix; out of scope; fixed 12-03; resolved by time-of-day learning. |
| UAT cycle 2 | 3–4 | Restore-recommendation landing; arrival before start missing from report. | Fixed (`0f8f2ef`, `4840430`), tests only |
| Beta | S1 if the app caused it. | Alarms with no ring record (T1 1 of 5; one account 4 of 4). | ⏳ Open (C1) |
| Beta | — | Crashes and ANRs | None (0 / 0) |
| Beta (tester feedback) | S3 | Route cards don't show where to board or transfer. | Fixed `839b2ac` |
| Beta (tester feedback) | S3–S4 | No current location for home; no way to add calendars later; long terms links; "변경" on a chosen place cleared it. | Fixed `09d2f47`, `d32ea2e` |
| Beta survey, problem reports | — | No further problems; 0 in-app reports; 0 GitHub issues. | — |
| Internal (12-09) | S3–S4 | 14 UI inconsistencies (4.4) | Triaged 12-13; open |

**Release blocker:** only the alarms with no ring record (C1).

### 4.2 Regression evidence for significant fixes

| Fix | Verified by |
| --- | --- |
| A-1 ring without full-screen permission | `AlarmRingDeviceTest` with the permission blocked and the screen off; PIN-locked phone (12-04); beta ring delay p95 1.19 s. |
| A-5 late alarm | `AlarmRingDeviceTest` 3 / 3; 55 JVM tests; Galaxy S23 with a real plan (12-04). |
| A-2 every transit route | Route order identical to `38b3a69` on 9,000 random inputs. |
| A-3 repeating alarm time | `test_recurrence_alarm_time.py`. |
| Account deletion (`09d2f47`) | `test_account_delete.py`, `DeleteAccountViewModelTest` in CI; endpoint live on 12-13; deletion passed on a phone with `team18-final.apk` (12-13). |
| Place picker ✓ (`d32ea2e`) | CI green; checked on a phone with `team18-final.apk` during the S1–S5 run (12-13). |
| CI breaks during the beta | `26efed3` (KST/UTC test bug) fixed by `d143bd1`; `acc2714` (stale UI test) fixed by `839b2ac` ([Testing 4.5](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#45-ci-on-main-after-the-12-04-docs)). |

The plan's S1–S5 re-run on the final build (5.4) was done on a phone with `team18-final.apk` on 12-13; all five passed.

### 4.3 Latest test status

| Suite | Status on `d32ea2e` (12-13) | Report |
| --- | --- | --- |
| Backend pytest | 3,095 passed (CI); coverage 96.1% | [Testing 4.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#41-summary) |
| App JVM tests | **1,961 passed, 0 failed** (run locally on `d32ea2e`, 12-13); JVM line coverage 33.5% (9,330 / 27,829 lines, whole app). | Testing 4.2 |
| App device tests | 134: 133 passed, 1 skipped (CI) | Testing 4.2 |
| App–server contract | Passed (CI) | Testing 4.5 |
| AI modules | 288 learning tests pass before every training run; AT-21 ❌, N13 / N14 ✅; summary v6 ✅. | [Testing 5](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#5-ai-module-testing) |

CI: [run 49084030516](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/49084030516) on
`d32ea2e`, all four jobs passed.

### 4.4 Internal UI findings (unplanned), triaged 12-13

Found by an AI agent on 12-09 on an emulator (`acc2714`, seeded data); no tester reported them.
[Full list](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#83-internal-findings-unplanned-untriaged)

| Severity | Items | Why |
| --- | --- | --- |
| S3 | Numbers that disagree between screens (3, 4, 5, 8, 9, 10); + button over the last event's switch (11). | A wrong or conflicting number undercuts trust in the alarm; item 11 hides a control. |
| S4 | Time format (1, 2, 13); layout (6, 7, 12); repeated text (14). | Cosmetic |

None is a release blocker. All are P1-7 work (5.2).

---

## 5. Final Readiness Assessment and Hypothetical Action Plan

### 5.1 Readiness by area

| Area | Risk | Why |
| --- | --- | --- |
| Core functionality | **High** | Alarms with no ring record unexplained; n ≤ 9 rings. |
| Deployment / operations | Medium | Release build tagged (`v0.19.2`) and deployed; server version still not raised per deploy; Render free plan; nightly job late. |
| Usability | Medium | Survey favourable and in-class SUS 88.75, but half of new testers set no alarm on day 1; 7 S3 UI items. |
| Performance | Medium | Route lookup p95 5.4 s (Kakao); four internal endpoints over 500 ms at p95. |
| AI quality | Medium | Guarded, but field gain unproven and probability over-promises. |
| Stability | Low | 0 crashes, 0 ANRs, 0 server errors; CI green. |
| Privacy / security | Low–Medium | No trip coordinates stored; request logs purged after 30 days; account deletion in app and on server. Open: home "현재 위치 사용" sends one position to the server for reverse geocoding, which the in-app privacy text does not mention. |

### 5.2 Prioritized plan (toward a public release)

| P | Action | Why | Done when |
| --- | --- | --- | --- |
| P0-1 | Triage the 5 alarms with no ring record (query per alarm + ask the two testers); fix any app cause with a failing-then-passing test. | The only possible S1 | Each alarm has a cause and evidence; any fix merged with its test and checked on a phone. |
| P0-2 | ✅ Done 12-13: release pinned (tag `v0.19.2` on `d32ea2e`, deploy confirmed, S1–S5 and deletion passed on a phone). Keep this check for every release. | Five beta commits shared one version. | Tag on GitHub; results recorded. |
| P0-3 | Make misses explainable: upload reboot / force-stop / battery-saver events with the alarm log. | The same question returns after every test. | `beta_summary` reports a cause per missed alarm. |
| P0-4 | Say in the privacy text that "현재 위치 사용" sends one position for address lookup, or do the lookup on the phone. | Text and behaviour must match before an open listing. | Text or code changed and checked. |
| P1-5 | Field run with the 8 testers on several phone makers until 12+ trips and 30 days. | O4 and N1 need it | O4 judged, 0 app-caused misses |
| P1-6 | Ask why new testers stop before their first alarm; fix the 7 S3 UI items. | O2 failed | O2 met in the next run. |
| P1-7 | Build `upstream_ms`; move plan refresh out of trip upload; speed up Home list; cache routes. | N8 / N9 unjudged; slow endpoints | Server-time p95 within N8 / N9 |
| P1-8 | Run nightly learning on a scheduler that keeps time, or alert when late. | 7.6–16.9 h late | Finished before the first alarm 7 nights in a row. |
| P2-9 | Measure the LLM summary on real weeks; rate v7 (from rater 2's points) with two raters; a new declared AT-21 set. | 0 beta calls; the two raters agreed on no case exactly; AT-21 failed. | Real-week acceptance ≥ 0.8; two raters ≥ 4.0. |
| P2-10 | Process: labels, an issue per defect, a PR per fix, required green CI, server version raised per deploy. | No beta issues; server builds indistinguishable. | Each fix links an issue and a PR. |

---

## Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 | 2026-12-11 | First draft from interim data (12-07 – 12-09). |
| 0.2 | 2026-12-13 | Final extract (12-06 – 12-12) |
| 1.0 | 2026-12-13 | Evaluated build `d32ea2e`; Conditional Go; Crashlytics 0 / 0. |
| 1.1 | 2026-12-13 | Summary moved to the top and the page shortened. Testers stated as 4 in-class + 4 out-of-class and the two data views explained (1.2). Open items filled: distribution (signed APK), beta build commit, survey and help requests, JVM tests and coverage on `d32ea2e`, UI-finding triage, accounts behind the missing ring records, the reason for 0 LLM calls. Items that cannot be filled are stated with the reason and the step that would close them. |
| 1.2 | 2026-12-13 | C3 met: tag `v0.19.2` on `d32ea2e`, deploy confirmed, S1–S5 and account deletion passed on a phone with the submitted APK. The only open condition is C1. LLM wording narrowed to what the extract shows. The weekly-summary rating stated as two human raters (team, 12-13). |
