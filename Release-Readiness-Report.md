# JustInTime — Release Readiness Report

Team 18 · SWPP 2026 · Final

## Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 (draft) | 2026-12-11 | First draft from interim beta data (12-07–12-09) |
| 0.2 (draft) | 2026-12-13 | Final beta figures (12-06 – 12-12) from the PM's read-only extract replace the interim ones; `main` checked at `09d2f47` (12-12), whose account deletion needs a server endpoint that is not deployed; nightly training times through 12-11 |
| 1.0 | 2026-12-13 | Evaluated build `d32ea2e` (app 0.19.2, versionCode 22), the commit of the submitted APK (full hash in 1.1); the account-deletion endpoint is now on the shared server. Release decision: Conditional Go with three conditions (1.3). Crashlytics read by the team: 0 crashes and 0 ANRs in the beta period, so C2 is met; C1 and C3 remain |

This report evaluates the JustInTime beta (app 0.19.0, shared server 0.23.0) against the
[Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan)
(v1.3) and the earlier test evidence, and states a release decision.

**Evaluated build: `main` `d32ea2e` (app 0.19.2, versionCode 22) — final commit hash `d32ea2e0a6f940f45f5c91ca34f2c39abe93d61d`** (12-13).

> The beta figures are the final extract for KST 12-06 00:00 – 12-12 afternoon, taken read-only from the shared
> server's database with `telemetry_daily` (S-4), `beta_summary` (S-6) and read-only queries, and delivered by the
> PM on 12-12. Crash and ANR counts come from the Firebase Crashlytics console, read by the team on 12-13.
> Information still missing at submission is marked `⏳ TBD`: the survey and tester comments, the consented cohort list and the triage of the alarms with no ring record.

Status: ✅ met · ⚠️ partly met · ❌ not met · ⏳ pending · "insufficient data" = below the plan's minimum sample

---

## 1. Executive Summary and Release Decision

### 1.1 What was evaluated

| Item | Value |
| --- | --- |
| Evaluated build | **`d32ea2e`** (`d32ea2e0a6f940f45f5c91ca34f2c39abe93d61d`), the latest `main` on 12-13: app **0.19.2 / versionCode 22**, server code unchanged from `09d2f47` (reports 0.23.0). CI passed all four jobs on it (4.6) |
| Submitted APK | `team18-final.apk`: release build, versionName 0.19.2, versionCode 22, signed with the team's release key (certificate SHA-256 `09cdd39643f2e1d5c28ab6c2440863e024591bb524bbb735d59b32651f6097fe`); file SHA-256 `5e589e082298f08c525a3705bfcb9acdadd19934038cdbb4c1f270076b455de4`. Built by Kim Sooyeon on 12-13 after `d32ea2e`, the only commit with versionCode 22 (`aapt2 dump badging`, `apksigner verify`) |
| Beta app | Signed release build, versionName **0.19.0**, versionCode **20** (version set in [`19bd1ba`](https://github.com/snuhcs-course/swpp-2026-project-team-18/commit/19bd1ba), 12-02). ⏳ TBD: commit the distributed beta APK was built from (Kim Jinho). Requests over the period by app version: 0.19.0 (20) 1,226, 0.18.0 (19) 42, so at least one account stayed on the older build |
| Server | Shared server on Render, **0.23.0** ([`c96f481`](https://github.com/snuhcs-course/swpp-2026-project-team-18/commit/c96f481), 12-01), seen on `/api/health` on 12-04 and again on 12-13. No server code changed on `main` from 12-03 to 12-12 (`d143bd1` changed one backend test file), so the beta ran on 0.23.0. The server part of `09d2f47` (account deletion) was missing earlier on 12-13 (`POST auth/me/delete` 404, while `POST auth/me/logout-all` returned 401); later on 12-13 it returned 401 while an unknown path returned 404, so the shared server was redeployed with it. `/api/health` still reads 0.23.0 because the server version was not raised. `d32ea2e` changes no server code |
| Latest `main` | **`d32ea2e`** (12-13). Six app commits after the 12-04 docs; only the last raises the version: `26efed3` (12-06, new add button; the Trip tab composable removed, `TripTabScreen.kt` now keeps only the alarm screen's "가는 길" card), `d143bd1` (12-06, test fixes), `acc2714` (12-09, alarm detail and event form layout), `839b2ac` (12-10, boarding and transfer stops on route cards, from beta feedback) and `09d2f47` (12-12, beta feedback: "현재 위치 사용" on the home-address step, a link to add calendars after the first import, shorter terms links on sign-up and the social sign-up screen, and in-app account deletion with a new server endpoint `POST auth/me/delete` and its tests). `09d2f47` also adds a stray `cleanup-helper-copy.patch` at the repository root. `d32ea2e` (12-13) shows a place chosen outside the search list (current location, map) with a ✓ instead of a "변경" link that cleared it, keeps the 집 button while another place is chosen, and raises the app to 0.19.2 (versionCode 22). The server still reports 0.23.0 |
| Plan | [Beta Testing Plan](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan) v1.3 (12-01) |
| Beta period | Planned 5 days, Mon 12-07 – Fri 12-11; final survey 12-11 – 12-12 ([plan 2.2](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan#22-when)). Measured: KST 12-06 00:00 – 12-12 afternoon (7 days, the last one partial) |
| Testers | Planned: about 3 in-class (assigned by the course) and about 4 out-of-class (invited) ([plan 2.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan#21-who)). Measured cohort: the **4 non-QA accounts that signed up in the period** (T1–T4, the PM's numbering). Server-wide usage and response times cover every non-QA account, team accounts included. A second view covers all **10 active non-QA accounts** (6 existing, 4 new). ⏳ TBD: T1–T4 checked against the PM's consented tester list; if they differ, `beta_summary --users` is run again before the request logs are purged on 2027-01-05 (Kim Sooyeon, PM) |
| Distribution | Planned: open ONE store listing, signed APK by link as fallback ([plan 2.3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan#23-how-testers-get-the-app)). ⏳ TBD: channel actually used (Kim Jinho) |

### 1.2 Key findings

Planned measurements against the plan's objectives (12-06 – 12-12; full table in
[Testing, Iteration 5, 8.2.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#821-beta-results)):

| Objective | Result | Status |
| --- | --- | --- |
| O1 Alarm rings reliably | Ring delay p95 1.19 s (n = 4) ✅; **1 of 5 alarms in force has no ring record** (5 of 14 across all 10 active accounts), untriaged; 0 crashes and 0 ANRs (Crashlytics) ✅ | ⏳ review |
| O2 First alarm without help | 2 of 4 new testers scheduled an alarm within 24 h (target ≥ 80%); median time to first alarm 972.8 min (target ≤ 10) | ❌ |
| O3 Real use | Retention 4 of 4 ✅; active days median 4.5 of 7 ❌; alarm mornings median 0.5 ❌; trip completion 2 of 3 ❌ (7 of 8 across all accounts) | ❌ |
| O4 Learning beats a fixed plan | 2 completed trips in the cohort, 7 across all accounts (12 needed). Travel error 12.9% (cohort) and 2.7% (all accounts) below raw Kakao | insufficient data |
| Course telemetry | Usage per feature reported; 0 server errors in 1,647 requests; response time median 29 ms, 89.3% under 500 ms, p95 1,104 ms; route lookup p95 5.4 s; 0 crashes and 0 ANRs (Crashlytics) | ⚠️ |
| AI, controlled | N13 and N14 met; AT-21 sign test failed (p = 0.791); weekly summary `PROMPT_VERSION` 6 meets every threshold, one of two raters AI-assisted. In the beta: 0 LLM calls | ⚠️ |

1. **When the alarm rang, it rang on time**, on testers' own phones: cohort p50 0.25 s, p95 1.19 s (n = 4); all
   accounts p95 1.53 s (n = 9), against ≤ 5 s.
2. **Some alarms left no ring record.** 1 of 5 in the cohort (T1). Across all 10 active accounts 5 of 14, four of
   them every alarm of one account. The server records can't tell an app fault from a force-stop, a phone that was
   off or logs never uploaded.
3. **Getting to the first alarm is the weak point.** Two new testers scheduled one in 4.9 and 6.1 min; one took
   about 32 h and one never did.
4. **Little alarm use.** Median alarm mornings: 0.5 in the cohort, 0 across all accounts; only 4 of the 10 active
   accounts had an alarm ring.
5. **After the alarm, the chain works.** Across all accounts 7 of 8 dismissed alarms were followed by a departure
   and an arrival, every arrival detected by GPS (cohort: 2 of 3).
6. **The server and the app were stable.** 0 server errors in 1,647 requests; Crashlytics shows 0 crashes and 0
   ANRs over the beta period. The slow tail is Kakao routing and the writes that
   recompute a route; our server's own time can't be separated because `upstream_ms` was never built.
7. **The field shows no clear learning gain yet.** Across 7 trips the corrected travel estimate was 2.7% better than
   raw Kakao (48.7% on the controlled set). Too few trips to judge.
8. **No LLM summary was generated in the beta.** 0 LLM calls; all 24 weekly report views showed the template text.

Unplanned findings:

- **App version.** The plan (section 0) names the beta app 0.22.0; the request logs show 0.19.0 (1,226 requests) and
  0.18.0 (42). Five later commits on `main` share 0.19.0 with the beta build; `d32ea2e` (12-13) is the first to raise
  it (0.19.2, versionCode 22).
- **Account deletion reached the server late.** `09d2f47` (12-12) adds deletion to the app and the endpoint to the
  server code. Earlier on 12-13 the shared server returned 404, and a build from `main` answered "아직 지원하지 않는
  기능이에요" (not supported yet) and deleted nothing; later on 12-13 the endpoint was there (401 without sign-in). No
  deletion has been run against it yet.
- **No GitHub issue was filed** during the beta; the plan's `beta` and severity labels don't exist (section 4.2).
- **0 in-app problem reports** (`support/inquiries`) in the period.
- **14 UI inconsistencies** found internally on 12-09, untriaged
  ([Testing, Iteration 5, 8.3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#83-internal-findings-unplanned-untriaged)).
- **The nightly learning job ran 7.6–16.9 h late** on every night of the period (section 3.3).
- **Tester feedback reached `main` after the beta build:** boarding and transfer stops on the route cards
  (`839b2ac`, 12-10), the setup and settings changes of `09d2f47` (12-12) and the place-picker change of `d32ea2e`
  (12-13). None was in the testers' build.
- `main` CI was red on 12-06 and 12-09 (tests behind UI changes) and is green on `839b2ac`, `09d2f47` and `d32ea2e` (section 4.5).

### 1.3 Release decision

**Conditional Go** for a public release of `d32ea2e` (app 0.19.2, the submitted APK), once the conditions below are met. C2 is met (0 crashes and
0 ANRs); C1 and C3 are open. If C1 or C3 fails, the decision is No-Go.

Why Go:

- **When the alarm rang, it rang on time** on testers' phones: p95 1.19 s in the cohort and 1.53 s across all
  accounts, against ≤ 5 s, in line with UAT cycle 2 (16 of 16 ringing steps) and the five-morning device run (AT-24).
- **The app, the server and the build are stable:** 0 crashes and 0 ANRs on testers' phones over the beta period
  (Crashlytics); 0 server errors in 1,647 requests; CI green on `d32ea2e` (backend 3,095
  tests, coverage 96.1%; 134 device tests, 0 failed).
- **The chain after the alarm works:** across all accounts 7 of 8 dismissed alarms were followed by a departure and
  an arrival, every arrival by GPS; retention 4 of 4 in the cohort (90% across all accounts).
- **The AI features are guarded:** a weekly summary that fails the checks is never shown; learning stays within its
  bounds and a failed recompute keeps the last good alarm; N13 and N14 are met in the controlled evaluation (3.5).

Why conditional:

- **O1 is not yet shown.** 1 of 5 alarms in the cohort and 5 of 14 across all accounts have no ring record, and the
  plan allows 0 missed alarms caused by the app
  ([plan O1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan#o1-does-the-alarm-ring-reliably-on-real-phones-in-real-mornings)).
  With 0 crashes in Crashlytics an app crash is an unlikely cause, but the records can't separate a force-stop, a
  phone that was off, a battery saver or a scheduling fault.
- **The build is not fully pinned.** `d32ea2e` raises the app to 0.19.2, but it has no git tag, the shared server's
  commit is not confirmed (`/api/health` reads 0.23.0 for several server builds), and S1–S5 and account deletion have
  not been re-run on a phone with the submitted APK.
- O2 and O3 were not met (2 of 4 testers had a first alarm within 24 h; median alarm mornings 0.5), and O4 is below
  the minimum sample. These limit how useful the app is, not whether it is safe to rely on, so they are P1 work
  after release (5.2), not conditions.

Conditions, all required before release:

| # | Condition | Verified by | Status (12-13) |
| --- | --- | --- | --- |
| C1 | Each alarm with no ring record is traced to a cause outside the app (phone off, force-stop, battery saver, late upload), or the app cause is fixed with a test that fails before and passes after, and checked on a phone | Triage of each alarm in the testing page; the fix's test in CI; the phone check | Open |
| C2 | Crashlytics for 12-06 – 12-12 shows no crash on the alarm path and 0 ANRs | Crash and ANR counts in section 2.3 | ✅ Met: 0 crashes, 0 ANRs |
| C3 | The release build is pinned: a new app version (0.19.2 in `d32ea2e`), a git tag on that commit, the shared server confirmed to run that commit's server code (the same as `09d2f47`'s), and the alpha scenarios S1–S5 and account deletion re-run on a phone with the submitted APK | The tag; the commit named in the Render deploy log; S1–S5 and deletion results | Open: app version raised and deletion endpoint deployed (12-13); tag, deploy-log check and phone runs pending |

If C1 finds a miss caused by the app that is not fixed, the decision is No-Go.

### 1.4 Plan vs actual

| Plan item | Plan | Actual (12-13) | Effect on this report |
| --- | --- | --- | --- |
| Beta app version ([section 0](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan#0-what-is-being-tested)) | 0.22.0; each fix raises `versionCode` | 0.19.0 (20) and 0.18.0 in the logs; five later commits without a version bump, then 0.19.2 (22) in `d32ea2e` (12-13) | `app_version` can't tell the beta's builds apart; evaluated build fixed by commit (`d32ea2e`) |
| Beta period ([2.2](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan#22-when)) | 5 days, 12-07 – 12-11 | Extract covers 12-06 00:00 – 12-12 afternoon, 7 days | Counts include one day before and one after the planned window; O3 statuses are `beta_summary`'s for the 7-day window |
| Response-time split (v1.3; [3.2](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan#32-metrics)) | `upstream_ms`, `upstream_calls` on each request log; N8 / N9 judged on server's own time | Not implemented (in no branch, 12-13) | N8 / N9 not judged; total time reported (2.4) |
| Measured cohort (2.3, 3.3) | Consented in-class and invited testers; team and QA accounts excluded | The 4 accounts that signed up in the period, not yet matched to the consented list; server-wide counts include team accounts | All beta figures provisional |
| Bug tracking ([5.3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan#53-severity-priority-and-tracking)) | Each defect a GitHub issue with `bug`, `beta`, severity and component labels | 0 issues in the repository; only GitHub's default labels exist (`gh`, 12-13) | Beta defects not traceable on GitHub |
| Crashlytics (3.3) | Console checked before day 0; crash counts and ANR rate | Read by the team on 12-13: 0 crashes, 0 ANRs over the beta period; a check before day 0 is not recorded | C2 met (1.3); counts in 2.3 |
| Tester chat (5.2) | KakaoTalk open chat | Slack channel `testing-team18` | Comments not collected yet ⏳ |
| LLM summary in the beta ([4.3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan#43-how-beta-usage-informs-the-evaluation)) | First-call acceptance on real weeks ≥ 80% | 0 LLM calls; every weekly report view showed the template | Not measurable |

---

## 2. Quantitative Telemetry Analysis

### 2.1 Data sources

| Source | What it gives | Notes |
| --- | --- | --- |
| Final extract (PM, 12-12): `telemetry_daily` (S-4), `beta_summary` (S-6) and read-only aggregate queries | Per day: active users, records per feature, requests per route, p50 / p95 per route. Per tester: O1–O4 with thresholds and status. A second view over all 10 active non-QA accounts | KST 12-06 00:00 – 12-12 afternoon, shared server database, read-only. No names, emails, places or coordinates. Definitions: [`telemetry-daily.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/09d2f47/docs/iter5/telemetry-daily.md), [`beta-summary.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/09d2f47/docs/iter5/beta-summary.md) |
| Interim extract (12-09) | The same commands for 12-07 – 12-09 | Superseded. The poster's beta figures come from it and are labelled "data as of 2026-12-09" |
| GitHub Actions | Nightly training start times; CI results | `gh run list`, 12-13 |
| Firebase Crashlytics | Crashes and ANRs | Firebase Crashlytics console, read by the team on 12-13 for the beta period: 0 crashes, 0 ANRs. Collection is on in the release and debug builds and off only in the QA (`e2e`) build (`crashlyticsEnabled`, [`APP/app/build.gradle.kts`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/09d2f47/APP/app/build.gradle.kts)) |
| Final survey, tester channel | O2 setup question, ratings, comments | ⏳ TBD: final survey results (Kim Sooyeon, PM) |

The extract is kept in the team's project files, not in the repository.

### 2.2 Usage per feature

Core events per day (server records, every non-QA account):

| Date | Active users | Sign-ups | Events created | Alarm rang | Dismissed | Snoozed | Departures | Arrivals | Weekly report views | Requests |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 12-06 | 3 | 1 | 4 | 0 | 0 | 0 | 0 | 0 | 6 | 159 |
| 12-07 | 6 | 1 | 7 | 1 | 1 | 0 | 1 | 2 | 4 | 252 |
| 12-08 | 6 | 0 | 5 | 3 | 2 | 1 | 2 | 2 | 4 | 234 |
| 12-09 | 5 | 0 | 2 | 3 | 2 | 1 | 2 | 1 | 2 | 209 |
| 12-10 | 6 | 1 | 3 | 2 | 2 | 0 | 2 | 2 | 3 | 336 |
| 12-11 | 6 | 0 | 1 | 2 | 2 | 0 | 1 | 1 | 4 | 219 |
| 12-12 | 8 | 1 | 6 | 0 | 0 | 0 | 0 | 0 | 1 | 238 |
| **Total** | – | **4** | **28** | **11** | **9** | **2** | **8** | **8** | **24** | **1,647** |

"Alarm rang" counts `fired` records, rings after a snooze included. 0 alarms auto-silenced. Alarm time changed by
hand once (12-06); one alarm proposal rejected (12-10), none accepted. Of the 28 events, 19 carry no app version (they
look server-created, for example repeats; not verified); the app's own `POST events` requests were 10.

Requests per feature (period total, 1,268 signed-in requests):

| Feature | API | Requests |
| --- | --- | --- |
| Event list (Home) | `GET events` | 318 |
| Event detail | `GET events/{id}` | 54 |
| Add event | `POST events` | 10 |
| Edit / delete / skip event | `PATCH` · `DELETE` · `skip` | 17 / 2 / 3 |
| Confirm alarm | `POST alarm/confirm` | 12 |
| Change alarm time / reject a proposal | `PUT alarm/time` · `proposal/reject` | 1 / 1 |
| Recompute | `POST recompute` | 7 |
| Alarm-time options (quick picks) | `GET risk-options` | 17 |
| Route choice | `GET routes/candidates` | 44 |
| Route history | `GET routes/history` | 26 |
| Place search | `GET places/search` | 24 |
| Saved places | `GET saved-places` | 81 |
| Tags | `GET events/tags` | 37 |
| Routine blocks: read / add | `GET` · `POST routines/blocks` | 85 / 4 |
| Per-event blocks: read / save | `GET` · `PUT events/{id}/blocks` | 3 / 2 |
| Alarm log upload | `POST alarm-logs/batch` | 79 |
| Trip records: upload / read | `POST observations/batch` · `GET observations` | 13 / 24 |
| Prep-time records upload | `POST routines/observations/batch` | 9 |
| Weekly report | `GET reports/weekly` | 24 |
| Calibration view | `GET reports/calibration` | 21 |
| Profile: read / edit | `GET` · `PATCH profile` | 306 / 15 |
| Sign-in (social / email / link an account) | `auth` | 13 / 3 / 2 |
| In-app problem report | `POST support/inquiries` | 0 |

**Reading.** Most traffic is Home's event list (318) and profile reads (306). The core loop was used, but thinly:
44 route lookups, 12 alarm confirmations, 9 alarms rang (11 rings), 8 trips. Alarm control was almost unused (one
time change, one rejected proposal), no problem report came through the app, and the weekly report was opened 24 times.

### 2.3 Reliability (O1)

| Metric | Definition | Source | Threshold | Result | Status |
| --- | --- | --- | --- | --- | --- |
| Missed alarms | Alarm in force with no `fired` within 60 s of `alarm_at`; moved, cancelled or superseded alarms are not missed | `AlarmLog`, `PlanRevision` | 0 caused by the app | Cohort: 1 of 5 (T1, no ring record); 5 alarms moved and 1 cancelled before their time are not counted. All 10 active accounts: 5 of 14, one account 4 of 4 and another 1 of 4 | ⏳ review, untriaged |
| Ring delay | first `fired` − `alarm_at`, p50 / p95 | `AlarmLog` | p95 ≤ 5 s (N2) | Cohort p50 0.25 s, p95 1.19 s (n = 4); all accounts p50 0.11 s, p95 1.53 s (n = 9) | ✅ |
| Auto-silenced | alarms that stopped by themselves | `AlarmLog` | reported | 0 | — |
| Server error rate | 5xx ÷ requests | `ApiRequestLog` | reported | 0 of 1,647 | — |
| Crashes | count and testers affected per version, each with screen, stack trace, device | Crashlytics | counted and triaged; alarm-screen crash = S1 | 0 crashes in the beta period, so nothing to triage | ✅ |
| ANR rate | testers with ≥ 1 ANR ÷ daily active testers | Crashlytics, `ApiRequestLog` | < 1% | Denominator: 3, 6, 6, 5, 6, 6, 8 daily active users (12-06 – 12-12), so one tester with an ANR on any day exceeds 1%. 0 ANRs, so 0% on every day | ✅ |

**Reading.** The ring delay agrees with the classroom results (UAT cycle 2: 16 of 16 ringing steps) and with the
team's five-morning device run (AT-24), whose per-alarm log
([`alarms.csv`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/09d2f47/docs/iter5/evidence/alarms.csv))
still has only its header. `beta_summary` counts an alarm with no signal as missed, on purpose. It can't separate an
app fault, a force-stop, a phone that was off, a battery saver or logs uploaded late
([`beta-summary.md`, section 8](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/09d2f47/docs/iter5/beta-summary.md)).
One account holds four of the five; a single cause on that phone could explain all four, but the records don't show
which. Crashlytics shows no crash and no ANR, so an app crash is an unlikely cause; the other causes remain. Until
each is triaged, O1 is not met. ⏳ TBD: triage of the alarms with no ring record (T1's one and the
4-of-4 account), from the alarm logs and by asking the testers (Kim Sooyeon, PM, with Junha Park).

### 2.4 Performance (response time)

**Definitions.** `duration_ms` is the server's processing time, measured by the request-log middleware; it does
not include the network between phone and server. The plan judges our server's own time
(`duration_ms − upstream_ms`) against N8 and N9; `upstream_ms` was never built, so only total time exists. The
course asks for response time under 500 ms without naming a statistic, so the median, the p95 and the share under
500 ms are all given.

| Scope (signed-in) | n | p50 | p95 | Under 500 ms | vs 500 ms |
| --- | --- | --- | --- | --- | --- |
| All requests | 1,268 | 29 ms | 1,104 ms | 89.3% | ⚠️ median met, p95 not |

Per endpoint ("ext." = waits on Kakao, Seoul transit or a sign-in provider):

| Kind | Endpoint | n | p50 (ms) | p95 (ms) | p95 ≤ 500 ms |
| --- | --- | --- | --- | --- | --- |
| Read | `GET profile` | 306 | 9 | 74 | ✅ |
| Read | `GET routines/blocks` | 85 | 10 | 26 | ✅ |
| Read | `GET saved-places` | 81 | 12 | 84 | ✅ |
| Read | `GET events/{id}` | 54 | 24 | 196 | ✅ |
| Read | `GET events/tags` | 37 | 11 | 46 | ✅ |
| Read | `GET routes/history` | 26 | 18 | 241 | ✅ |
| Read | `GET reports/weekly` | 24 | 105 | 238 | ✅ |
| Read | `GET observations` | 24 | 12 | 86 | ✅ |
| Read | `GET reports/calibration` | 21 | 17 | 129 | ✅ |
| Alarm | `POST alarm/confirm` | 12 | 54 | 108 | ✅ |
| Alarm | `POST skip` | 3 | 24 | 29 | ✅ |
| Read | `GET events` (Home list) | 318 | 128 | 609 | ❌ (median met) |
| Upload | `POST alarm-logs/batch` | 79 | 40 | 596 | ❌ (median met) |
| Read | `GET risk-options` | 17 | 288 | 635 | ❌ |
| Upload | `POST observations/batch` | 13 | 527 | 1,150 | ❌ |
| Write (ext.) | `PATCH events/{id}` | 17 | 166 | 929 | ❌ |
| Write (ext.) | `POST events` | 10 | 1,081 | 2,188 | ❌ |
| Write (ext.) | `POST recompute` | 7 | 898 | 1,678 | ❌ |
| Ext. | `GET places/search` (Kakao) | 24 | 510 | 593 | ❌ |
| Ext. | `GET routes/candidates` (Kakao, Seoul transit) | 44 | 3,516 | 5,445 | ❌ |
| Sign-in | `POST auth/token` | 3 | 1,326 | 2,312 | ❌ |
| Sign-in (ext.) | `POST auth/social` | 13 | 398 | 914 | ❌ |

The plan's own limits apply to server time, which can't be measured. In total time:

| Endpoint | Plan limit (server's own time) | Total time, p95 (n) | Status |
| --- | --- | --- | --- |
| `POST events` (N8) | 300 ms | 2,188 ms (10) | not judged |
| `POST events/{id}/recompute` (N8) | 300 ms | 1,678 ms (7) | not judged |
| `GET routes/candidates` (N9) | 2,000 ms | 5,445 ms (44) | not judged |

**Reading.** The screens that read data are fast: most have a p95 under 500 ms. Kakao and transit lookups make the
slow tail (route choice median 3.5 s), and the writes that recompute a plan wait on the same lookup. Four endpoints
that call no external API still exceed 500 ms at p95, and that is our server's own time: trip upload (p95 1,150 ms;
it recomputes the user's upcoming plans when new prep evidence arrives,
[`observations/views.py:104-109`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/09d2f47/backend/apps/observations/views.py#L104-L109)),
alarm-time options (635 ms), Home's event list (609 ms) and alarm log upload (596 ms). Home's list is what the user
waits for; the uploads run in the background. Email sign-in (`auth/token`, n = 3) is slow from password hashing. The
shared server is on Render's free plan, which sleeps after 15 minutes idle, so part of the tail may be cold starts
(estimate).

### 2.5 Workflow (O2, O3)

| Metric | Definition | Source | Threshold | Result | Status |
| --- | --- | --- | --- | --- | --- |
| Trip completion (dismiss → trip) | Dismissed alarms followed by a departure and an arrival before start + 2 h | `AlarmLog`, `TripObservation` | ≥ 70% | Cohort 2 of 3 (66.7%); all accounts 7 of 8 (87.5%) | ❌ cohort (n = 3); ✅ all accounts |
| Arrival detection | GPS vs the "도착했어요" button | `TripObservation` | reported | Cohort 3 GPS, 0 button; all accounts 8 GPS, 0 button | — |
| Active days | Days with ≥ 1 signed-in request, median per tester | `ApiRequestLog` | ≥ 4 of 5, scaled by `beta_summary` to the 7-day window | 4.5 of 7 (cohort); 4 of 7 (all accounts) | ❌ |
| Alarm mornings | Days with ≥ 1 `fired`, median per tester | `AlarmLog` | ≥ 3 of 5, scaled likewise | 0.5 (cohort); 0 (all accounts; 4 of 10 had an alarm ring) | ❌ |
| Retention to the end | Active on one of the last two days | `ApiRequestLog` | ≥ 60% | 4 of 4 (100%); all accounts 90% | ✅ |
| Time to first alarm (O2) | first `scheduled` − `date_joined`, median | `User`, `AlarmLog` | ≤ 10 min | 972.8 min: T1 4.9 min, T3 6.1 min, T2 about 32 h, T4 no alarm | ❌ |
| First alarm within 24 h (O2) | share of testers | `User`, `AlarmLog` | ≥ 80% | 2 of 4 (50%) | ❌ |
| "I could set it up without help" (O2) | survey, agree or better | final survey | ≥ 80% | ⏳ TBD: final survey results (Kim Sooyeon, PM) | ⏳ |
| Help requests during setup (O2) | counted by the team | inbox, tester channel | counted against O2 | ⏳ TBD: help-request count and tester comments from the Slack testing-team18 channel (Kim Sooyeon, PM) | ⏳ |

**Reading.** After the alarm, the chain mostly works: dismissal → departure → arrival, detected by GPS without the
button. The gap is before it. Half the new testers had no alarm within a day, and the cohort opened the app on 4–5
of 7 days but rarely woke up with it (alarm mornings median 0.5). The two testers who finished setup reached a first
alarm in 5–6 min, within the 10-min target, so setup itself can be fast; why the other two stopped is unknown until
the survey. `09d2f47` (12-12) answers setup feedback with "현재 위치 사용" on the home-address step; it is not in the
beta build.

### 2.6 App-specific metrics (O4, AT-31)

| Metric | Definition | Threshold | Result | Status |
| --- | --- | --- | --- | --- |
| Completed trips | dismissal → departure → arrival | ≥ 12 to judge O4 | Cohort 2; all accounts 7 | — |
| Prep MAE (N13) | mean abs(predicted − observed prep), dismissal → departure | ≤ 12 min | Cohort 4.54 min (n = 2); all accounts 11.91 min (n = 7) | insufficient data |
| Travel error vs raw Kakao (N14) | 1 − corrected MAE ÷ raw Kakao MAE | ≥ 20% lower | Cohort 6.76 vs 7.76 min, 12.9% lower (n = 2); all accounts 10.14 vs 10.42 min, 2.7% lower (n = 7) | insufficient data |
| Calibration (N15) | observed on-time rate − τ per bucket with ≥ 3 arrivals | gap ≤ 0.10 | All accounts, τ 0.90–0.95: on time 0.80 (n = 5), gap −0.10 | insufficient data |
| On-time rate (AT-31) | on-time arrivals ÷ arrivals, with the promised τ | reported | Cohort 1 of 2 (τ 0.9); all accounts 6 of 7 (85.7%) vs promised τ 0.864 on average | — |
| Snoozes | snooze records on rung alarms | reported | Cohort 2 on 4 rings; 2 in all | — |

**Reading.** The interim figures (4 trips: travel error 24.3% below Kakao, prep MAE 3.9 min) did not hold. With 7
trips the correction is 2.7% better than raw Kakao, and prep error is 11.91 min, close to the 12-min limit. Both are
below the minimum sample, so neither passes nor fails, but the field gives no support yet for the controlled gain
(48.7%). The on-time rate (6 of 7) is close to what was promised (0.864 on average); in the τ 0.90–0.95 bucket the app
promised more than it delivered (0.80, n = 5), as in the controlled run. The plan classifies every late arrival by
cause ([4.4](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan#44-failure-analysis)).
⏳ TBD: cause of the late arrivals by the plan's failure classes (Junha Park)

### 2.7 Limitations

- **Period.** 7 days (12-06 – 12-12 afternoon) instead of the plan's 5; uploads after the extract can still add records.
- **Tiny samples.** Cohort: 4 testers, 4 alarms rang, 2 completed trips. All accounts: 10, 9 and 7. Every O4 metric
  is below the minimum of 12 trips.
- **Cohort not final.** T1–T4 are the period's new sign-ups, not yet matched to consent forms. Server-wide counts
  and the all-accounts view may include team accounts.
- **No `upstream_ms`.** Server time and Kakao time are mixed; N8 and N9 are not judged. `duration_ms` also leaves out the network.
- **Build identity.** Several builds report 0.19.0, and one account used 0.18.0.
- **Cause of missed alarms** can't be read from server records.
- **Events without a version.** 19 of 28 events carry no app version; not checked.
- **Survey** data are missing.
- **Crash and ANR counts** are totals read in the console, not an export. Crashlytics sends a crash or ANR when the
  app next starts, so one on a phone where the app was never opened again would be missing.

---

## 3. App-Specific AI Quality Evaluation

### 3.1 Features and criteria

From [plan 4.1 and 4.3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan#43-how-beta-usage-informs-the-evaluation):

| Feature | What it does | Criteria |
| --- | --- | --- |
| M1 Prep estimate | Learns the time from dismissal to leaving, starting from the declared prep | N13: prep MAE ≤ 12 min (global) |
| M2 Travel correction | Corrects Kakao minutes per route, time of day and walking speed | N14: MAE ≥ 20% lower than raw Kakao |
| Buffer and on-time probability | τ quantile of prep + travel plus a learned buffer (4–15 min, start 5; [`buffers.py:65-69`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/839b2ac/backend/apps/planning/buffers.py#L65-L69)) | N15: gap ≤ 0.10 per bucket; AT-21: significantly less slack than a fixed buffer at a matched on-time rate |
| LLM weekly summary | One 해요체 paragraph from the week's figures; a template when the LLM is not allowed, fails or is rejected | First-call acceptance ≥ 80%; shown text passes the checks or is the template (100%); invented numbers 0; template for not-allowed weeks 100%; human rating ≥ 4.0 |

### 3.2 Controlled evaluations

**Learning vs a fixed-buffer baseline (AT-21, N13, N14).** 126 constructed mornings of 7 users, replayed through
the production training and alarm code with and without learning. Set and thresholds were committed before the one
run (11-29). Evidence: [`learning-baseline-eval.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/839b2ac/docs/iter5/learning-baseline-eval.md),
[`run.txt`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/839b2ac/docs/iter5/evidence/learning-baseline/run.txt),
[Testing, Iteration 5, 5.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#51-learning-against-a-fixed-buffer-baseline-at-21-n13-n14).
The run commit `a529dfa` is not on GitHub; the results were committed in `815f340`.

| Metric | Result | Threshold | Status |
| --- | --- | --- | --- |
| Prep MAE, all mornings (N13) | 4.31 min (declared prep 6.76) | ≤ 12 | ✅ |
| Prep MAE, personal plans (N13) | 4.01 min (declared prep 6.95) | ≤ 7 | ✅ |
| Travel MAE reduction (N14) | 48.7% (1.93 vs 3.77 min) | ≥ 20% | ✅ |
| Slack reduction at the matched on-time rate | 30.8% less slack (543.6 vs 786.1 min) | ≥ 20% | ✅ |
| Sign test on per-morning slack | p = 0.791 (baseline left more slack on 25 mornings, learning on 30, 5 ties) | ≤ 0.05 | ❌ |

On the 60 personal plans, learning was on time on 0.933 of mornings against 0.717 for a fixed 10-min buffer; the
baseline needs 16 min for everyone to match it. **AT-21 is ❌ by its declared criterion**, while N13 and N14 are met.

**Weekly summary (`PROMPT_VERSION` 6).** 42 frozen constructed weeks
([`weekly_summary_cases.json`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/839b2ac/backend/apps/reports/eval/weekly_summary_cases.json)),
`eval_weekly_summary`, model `openai/gpt-4.1-mini`, 37 allowed weeks; thresholds declared on 11-16. Prompt:
[`summary.py:74`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/839b2ac/backend/apps/reports/summary.py#L74)
(`PROMPT_VERSION = 6`, `fc9021e`). Evidence:
[Testing, Iteration 5, 5.2 and 5.2.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#521-prompt_version-6-2026-12-03);
v5 ratings in [`weekly-summary-human-ratings.csv`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/839b2ac/docs/iter5/evidence/weekly-summary-human-ratings.csv);
the v6 ratings (`weekly-summary-rating-v6.csv`) are in the team's project files, not the repository.

| Metric | v5 (12-02) | v6 (12-03) | Threshold | v6 |
| --- | --- | --- | --- | --- |
| First-call acceptance (`check_text`) | 0.676 (25 / 37) | **0.892 (33 / 37)** | ≥ 0.8 | ✅ |
| Shown text passes the checks or is the template | 1.000 | 1.000 | 1.0 | ✅ |
| Invented numbers | 0 | 0 | 0 | ✅ |
| Template without an LLM call for not-allowed weeks | 1.000 | 1.000 | 1.0 | ✅ |
| Mean rating, 10 cases, two raters | 4.1 | **4.1** (rater 1: 4.8; rater 2: 3.4) | ≥ 4.0 | ✅ with a caveat |

Caveat: the rater-2 scores were produced in a Claude Code session run by a team member
([AI Collaboration Report, Iteration 5, section 1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-5)).
The plan asked for two human raters who didn't build the set, so the mean rests on one human rater.

The learning tests run before every nightly training: 288 passed in the training run on `839b2ac`
([Testing, Iteration 5, section 5](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#5-ai-module-testing)).
The two offline evaluations were not re-run for this report.

### 3.3 Beta-use evidence

| Feature | Beta evidence (12-06 – 12-12) | Status |
| --- | --- | --- |
| M1 Prep | MAE 4.54 min (cohort, n = 2); 11.91 min (all accounts, n = 7) | insufficient data |
| M2 Travel | 12.9% (cohort, n = 2) and 2.7% (all accounts, n = 7) below raw Kakao | insufficient data |
| Buffer and probability | On time 6 of 7 vs promised 0.864 on average; τ 0.90–0.95 bucket 0.80 (n = 5) | insufficient data |
| LLM summary | 24 weekly report views and **0 LLM calls** (`LlmCall`), so every view showed the template text. The PM's extract attributes this to the rule that weeks with little data don't call the LLM; not verified. First-call acceptance on real weeks and the review for invented numbers have nothing to measure | not measured |

**Unplanned: the nightly learning job ran late.** `train-models.yml` is scheduled for 23:17 KST
([`train-models.yml`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/09d2f47/.github/workflows/train-models.yml)).
During the beta, GitHub started it hours later every night (`gh run list`, workflow "Daily model training", 12-13);
every run passed.

| Night | Started (KST) | Late by |
| --- | --- | --- |
| 12-06 | 12-07 06:54 | about 7.6 h |
| 12-07 | 12-08 12:33 | about 13.3 h |
| 12-08 | 12-09 09:43 | about 10.4 h |
| 12-09 | 12-10 14:04 | about 14.8 h |
| 12-10 | 12-11 16:08 | about 16.9 h |
| 12-11 | 12-12 16:05 | about 16.8 h |

Five of the six runs started after 09:00 KST, so a morning alarm couldn't use the previous day's route,
walking-speed, time-of-day and buffer learning. Prep evidence is not delayed: an uploaded departure triggers a
recompute of the upcoming plans ([`observations/views.py:104-109`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/09d2f47/backend/apps/observations/views.py#L104-L109)).

### 3.4 Successes, failure modes and user impact

**Representative successes.**

- Wrong declarations are corrected. Controlled: the slow-prep user's prep MAE fell from 9.66 to 1.99 min, and the
  user 25% slower than Kakao went from 10.34 to 1.79 min of travel error.
- Beta: 6 of 7 completed trips arrived on time, against a promised 0.864 on average.
- Weekly summary v6 removed most rejections of v5 (12 → 4) with 0 invented numbers; a rejected text is never shown.

**Failure modes.**

| Failure mode | Evidence | User impact |
| --- | --- | --- |
| Cold start: new user or new route | Controlled: the new user (u7) was late on the first three mornings (−0.5, −2.7, −3.9 min) until the buffer rose from 5 to 8 min | The first mornings can be late by a few minutes |
| Little gain where Kakao is already close | Controlled: where Kakao was right, corrected travel was equal or slightly worse (1.83 vs 1.75 min; 1.33 vs 1.28 min). Beta: over 7 trips the correction cut travel error by 2.7% | Little benefit in the field so far |
| The shown probability promises too much | Controlled: promised 0.993 on average, delivered 0.933. Beta: τ 0.90–0.95 bucket on time 0.80 (n = 5) | The on-time % on screen may be too high |
| Falling back asleep | Controlled: u6 was late by 24.2 and 15.1 min on two re-sleep mornings | Learning can't prevent it; the "지금 나가도 늦어요" alarm is the safety net |
| Learning applied late (unplanned) | Section 3.3 | The next morning may use older route and buffer learning |
| Summary text the checks miss | v6: a median written as a mean (bound-02, edge-01), a raw field name (ord-10), a verdict on a week with 3 of 6 recorded (miss-01) | A misleading sentence; the figures themselves stay correct |

### 3.5 Are the AI features reliable enough for release?

- **Weekly summary: yes, as guarded.** Every text passes `check_text` or is replaced by the template, and v6 meets
  every declared threshold on the frozen set. But no tester saw an LLM-written summary (0 calls in the beta), so
  acceptance on real weeks and a second human rater are still open.
- **Learning: safe to ship, benefit not proven.** It starts from the user's declared values, the buffer stays
  within 4–15 min, and a failed route recompute keeps the last good alarm
  ([PR #4](https://github.com/snuhcs-course/swpp-2026-project-team-18/pull/4)). A prediction error moves the alarm by
  minutes; it doesn't remove it. But AT-21 failed its declared test, and the beta's 7 trips show 2.7% lower travel
  error than raw Kakao. Release text should not claim that the alarm is more accurate than a fixed buffer until
  N13–N15 are judged on at least 12 real trips.
- **The AI features are not a condition of the release; O1 is (1.3).**

---

## 4. Defects, Regression Evidence, and Test Readiness

### 4.1 Alpha and UAT defects

Severity uses the UAT scale (1 severe … 4 minor). Details, commits and checks:
[Testing, Iteration 5, 8.1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#81-alpha-testing)
and [6.5](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#65-what-changed-after-cycle-2).

| Source | Severity | Items | Status |
| --- | --- | --- | --- |
| Alpha (11-30) | 2 | A-1 alarm not on the lock screen; A-2 usual route missing; A-3 repeating alarm time; A-4 bottom buttons cover content; A-5 no "when to leave" | 5 fixed (server 0.23.0, app 0.19.0) |
| Alpha | 3 | A-6 routine weekdays; A-7 ring time on the ringing screen | 2 fixed |
| Alpha | 4 | A-8 check mark; A-9 box size; A-9b AM/PM on the hour wheel (found while fixing) | 3 fixed |
| Alpha | 4 | A-11 "매일" for repeat | Won't fix (team, 12-03) |
| Alpha | unrated | A-10 Kakao login · A-12 morning traffic · A-13 alarms without a route · A-14 built-in alarm link, alarm sound | Fixed 12-03 · treated as resolved by the learned time-of-day factor (beta to confirm) · out of scope · won't fix |
| UAT cycle 2 (11-23) | 4 | "Restore the recommendation" returned to the last quick pick | Fixed (`0f8f2ef`, `4840430`); tests only, no phone check |
| UAT cycle 2 | 3 / 1 | An arrival before the start missing from the report | Fixed (`0f8f2ef` and server commits); tests only, no phone check |
| End-to-end (11-22) | — | Two DRF default messages not in 해요체 | Fixed (`f81ed81`) |
| End-to-end (11-22) | — | No `Retry-After` header on the 423 of a locked sign-in on the shared server | Not re-checked since 11-22; the app reads the body |

**Links.** The alpha fixes were committed directly; a check on 12-04 found no related issues or pull requests
(Testing 8.1). The repository's only pull requests are #1–#4 (September–October). Commit IDs are the trace.

### 4.2 Beta defects

| Item | Severity by [plan 5.3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Beta-Testing-Plan#53-severity-priority-and-tracking) | Status |
| --- | --- | --- |
| Alarms in force with no ring record: 1 of 5 in the cohort, 5 of 14 across all accounts | S1 if caused by the app ("alarm didn't ring") | Untriaged |
| Crashes and ANRs | S1 on the alarm screen, S2 elsewhere | None: 0 crashes and 0 ANRs in Crashlytics (12-13) |
| Route cards don't show where to board or transfer (tester feedback) | S3, provisional (a core task works, but is confusing) | Built in `839b2ac` (12-10), not in the beta build |
| Setup and settings feedback: no "use current location" for the home address, no way to add calendars after the first import, long terms links on sign-up | S3–S4, provisional | Built in `09d2f47` (12-12), not in the beta build |
| In-app problem reports | — | 0 received through `support/inquiries` (12-06 – 12-12) |
| Tester channel, survey | — | ⏳ TBD: beta defects by severity and status, with their issues (Kim Sooyeon, PM) |

**GitHub.** `gh issue list --state all` returns 0 issues (12-13). The labels of plan 5.3 (`beta`, `S1-critical` …
`S4-cosmetic`, `app`, `server`) were never created; only GitHub's default labels exist.

### 4.3 Release blockers

These are the conditions of the release decision (1.3): blocker 1 is C1, blocker 2 was C2 (now resolved), blockers
3 and 4 are C3.

1. **The alarms with no ring record (O1):** 1 of 5 in the cohort, 5 of 14 across all accounts. Blocks until each is
   triaged, and fixed if the app caused it.
2. **Crash and ANR data (resolved 12-13).** Crashlytics shows 0 crashes and 0 ANRs over the beta period, so no
   crash on the alarm path; no longer blocks.
3. **The release build is not fully pinned.** `d32ea2e` raises the app to 0.19.2 (versionCode 22), but the commit
   has no tag and the alpha scenarios S1–S5 have not been re-run on the submitted APK (plan 5.4). Blocks until both
   are done.
4. **Account deletion is unchecked against the server.** The endpoint `POST auth/me/delete` is on the shared server
   since later on 12-13 (401 without sign-in), but which commit the server runs is not confirmed and no deletion has
   been run against it. Blocks until the Render deploy log shows the server code of `d32ea2e` and deletion is checked
   on a phone with the submitted APK, or the deletion screen is held back.

Not blockers: the Kakao latency tail, the AT-21 sign test, the open heuristic-evaluation themes and the internal UI
findings (section 4.4), unless triage rates one of them S1 or S2.

### 4.4 Unplanned internal findings (untriaged)

An AI agent found 14 UI inconsistencies on 12-09 while taking poster screenshots on an emulator (debug build of
`acc2714`, local server with seeded QA data). They were not part of any plan, no tester reported them, and none is
triaged. Items 4 and 14 are not fixed by `839b2ac`; the others were not re-checked. Full list:
[Testing, Iteration 5, 8.3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#83-internal-findings-unplanned-untriaged).

| Group | Items | Likely class by the plan's 5.3 examples (provisional) |
| --- | --- | --- |
| Numbers that disagree between screens | travel 25 vs 23 min (4); arrival 5:15 vs 4:04 during a trip (5); "5분 전" on an 8-min gap (3); 99% shown while the text says no probability yet (8); prep 30 min vs a 47–56 min plan (9); "지난주" for two different weeks (10) | S3: wrong number or misleading message |
| Time format | English "9:00AM" (1); no 오전/오후 on event rows (2); decimal minutes (13) | S3–S4 |
| Layout | dark status-bar icons on the ringing screen (6); weekday chips past the margins (7); + button over the last event's switch (11); empty gap in the time sheet (12) | S4; item 11 may be S3, since it hides a control |
| Repeated text | name twice and "출발 / 출발" on the 내 이동 card (14) | S4 |

⏳ TBD: severity triage of the internal UI findings (Kim Sooyeon, PM).

### 4.5 How fixes were verified (regression evidence)

| Fix | Verification |
| --- | --- |
| A-1 ring without the full-screen permission | Emulator `AlarmRingDeviceTest`: a real `AlarmManager` alarm with the permission blocked and the screen off. PIN-locked phone (12-04): the notification buttons work. Beta: ring delay p95 1.19 s in the cohort (n = 4), 1.53 s across all accounts (n = 9) |
| A-5 late alarm | `AlarmRingDeviceTest` 3 of 3; 55 JVM tests; a Galaxy S23 with a real 0.23.0 plan (12-04) |
| A-2 every transit route listed | Main-route order identical to `38b3a69` on 9,000 random inputs |
| A-3 repeating alarm time | `test_recurrence_alarm_time.py` |
| UAT cycle-2 fixes, onboarding back path | Automated tests only; the phone check is still pending |
| Account deletion (`09d2f47`) | `test_account_delete.py` (pytest) and `DeleteAccountViewModelTest` (JVM) pass in CI. The endpoint is on the shared server since later on 12-13; no deletion run against it and no phone check recorded |
| Place picker ✓ (`d32ea2e`) | No test added (two test tags only); CI passed all four jobs on it; no phone check recorded |
| CI breaks on `main` during the beta ([Testing 4.5](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#45-ci-on-main-after-the-12-04-docs)) | `26efed3` (12-06): a backend test with a KST/UTC date bug failed (`assert 2 == 3`); fixed in `d143bd1`, which passed all four jobs. `acc2714` (12-09): `AlarmDecisionScreenTest` still expected a removed line; `839b2ac` passed all four jobs. Both failures were in tests, not in app or server code. `09d2f47` (12-12) and `d32ea2e` (12-13) passed all four jobs |

The plan also asks that S1–S5 be re-run once on the final build (5.4). ⏳ TBD: S1–S5 regression run on the final build (team).

### 4.6 Latest test status

| Suite | Latest status | Report |
| --- | --- | --- |
| Backend pytest | 3,095 passed in CI on `d32ea2e` (12-13); coverage 96.1%. (3,086 on `839b2ac` in the Testing page) | [Testing 4.1–4.3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#41-summary) |
| App JVM tests, lint, debug build | Passed in CI on `d32ea2e`. ⏳ TBD: JVM test count and app coverage at the final build (Kim Jinho) | Testing 4.2 |
| App device integration tests (emulator) | 134 in CI on `d32ea2e`: 133 passed, 1 skipped, 0 failed | Testing 4.2, 4.5 |
| App–server contract check | Passed in CI on `d32ea2e` | Testing 4.5 |
| AI modules | 288 learning tests passed (training run on `839b2ac`); AT-21 ❌ by the sign test, N13 / N14 ✅; weekly summary v6 ✅ | [Testing 5](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#5-ai-module-testing) |
| End-to-end on the shared server | Last run 11-22, before 0.23.0 | [Testing 4.4](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#44-end-to-end-check-against-the-shared-server-2026-11-22) |
| Physical phone | Five-morning run team-confirmed (AT-24), per-alarm log empty; alpha fixes checked 12-04 | [Testing 9.3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing#93-evidence-so-far) |

Latest CI: [run 49084030516](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/49084030516)
on `d32ea2e`, all four jobs passed (also [run 48983821869](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/48983821869)
on `09d2f47`). No phone check is recorded for the six commits after 12-04.

---

## 5. Final Readiness Assessment and Hypothetical Action Plan

### 5.1 Readiness risks

| Area | Risk | Evidence |
| --- | --- | --- |
| Core functionality | **High** | Alarms with no ring record: 1 of 5 in the cohort, 5 of 14 across all accounts, untriaged; the AT-24 per-alarm log is empty. Ring delay and trip completion are good, but n ≤ 9 |
| Usability | **Medium–High** | Alpha in class: SUS 88.75, 20 of 20 tasks done. In the field 2 of 4 new testers had no alarm within a day and alarm mornings were rare; 14 untriaged UI inconsistencies, several about numbers; 4 heuristic themes still open; onboarding back path not checked on a phone; survey ⏳ |
| Stability | Low–Medium | 0 crashes and 0 ANRs in Crashlytics over the beta period; 0 server errors in 1,647 requests; CI green on `839b2ac`, `09d2f47` and `d32ea2e` after two red runs. The base is small (3–8 daily active users) |
| Performance | Medium | Route lookup p95 5.4 s (Kakao, total time); four internal endpoints over 500 ms at p95; no server / external split |
| AI quality | Medium | N13 / N14 met on constructed data, AT-21 ❌; in the field 7 trips and only 2.7% lower travel error; probability over-promises (0.993 vs 0.933 offline; 0.80 in the τ 0.90–0.95 beta bucket); learning applied 7.6–16.9 h late; no LLM summary generated in the beta; summary rating rests on one human rater |
| Privacy / security | Low–Medium | No coordinates are stored with trip records since 0.17.0, and since `3ad4929` (11-28) the app sends no position during a trip and no longer calls `routes/live` (the endpoint still exists on the server). Request logs are allow-listed and purged after 30 days; sign-in lock and rate limits (N54, N55) are live on 0.23.0; [Privacy Policy](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Privacy-Policy) published. Open: the accounts are not yet matched to consent forms; in-app account deletion is in the release build and its endpoint on the shared server since 12-13, not yet checked on a phone |
| Deployment / operations | **High** | Release build `d32ea2e` (0.19.2, versionCode 22) has no git tag; the server runs `main`'s code under the old version 0.23.0, so `/api/health` can't tell server builds apart; the beta APK's source commit unknown; an account still on 0.18.0; Render free plan; nightly learning on a GitHub cron that ran 7.6–16.9 h late; Kakao daily cap enforced only for static maps (N12) |

### 5.2 Prioritized action plan (hypothetical, toward a public release)

| Priority | Action | Why | Done when |
| --- | --- | --- | --- |
| P0-1 | Triage the alarms with no ring record (cohort T1's one; the account with 4 of 4) from the records and with the testers. If the app caused one, fix it with a test that fails before and passes after (plan 5.4) | The only possible S1; an alarm app that misses a morning loses the user | Each alarm has a cause and its evidence in the testing page; any fix is merged with its test, CI is green, and the case passes on a phone |
| P0-2 | Make misses explainable: upload alarm cancellations and device events (reboot, force-stop, battery saver) with the alarm log | `beta_summary` can't separate causes, so the same question comes back after every test | Constructed cases give distinct causes in pytest and device tests, and `beta_summary` reports them |
| P0-3 | Keep the Crashlytics check on every build: the beta showed 0 crashes and 0 ANRs (12-13); repeat it on the pinned release build and in the longer field run (P1-5), filing each crash as an issue | Required by the course and the plan; a crash on the alarm screen is S1, and with 3–8 daily active users one ANR already exceeds 1% | Crash and ANR counts reported per build; 0 open S1; ANR rate < 1% |
| P0-4 | Pin the release build and its server: a git tag on `d32ea2e` (app 0.19.2 / 22, APK SHA-256 and signature recorded in 1.1), the shared server's commit confirmed from the Render deploy log, S1–S5 and account deletion re-run on a phone with that APK | Five beta-period commits share 0.19.0 and the logs can't tell them apart; the server reports 0.23.0 for several builds | Tag on GitHub with green CI; the deploy log names the commit; S1–S5 and deletion results recorded |
| P1-5 | Longer field test with the consented cohort on several phone makers, until at least 12 completed trips and N1's 30 days | O4 needs 12 trips; N1 asks for 30 days; battery savers differ by maker | `beta_summary`: 0 app-caused misses, O4 judged rather than "insufficient"; per-alarm log filled |
| P1-6 | Build `upstream_ms` / `upstream_calls`; take the plan refresh out of the trip-upload request; speed up Home's event list and the alarm-time options; cache route candidates | N8 / N9 can't be judged; four internal endpoints exceed 500 ms at p95 | `telemetry_daily` shows server time: N8 p95 ≤ 300 ms, N9 p95 ≤ 2 s, internal endpoints p95 < 500 ms |
| P1-7 | Find where new testers stop before their first alarm (survey, setup steps), and triage and fix the 14 UI findings and the survey themes; one source for each shown number (travel, arrival, prep); 오전/오후 everywhere | O2 failed (2 of 4 within 24 h); conflicting numbers undercut the trust the app depends on | O2 met in the next field run; each item is an issue closed with a test or a before/after screenshot |
| P1-8 | Run the nightly learning on a scheduler that keeps time, or alert when it is late | 7.6–16.9 h late on every beta night | The job log shows the run finished before the first morning alarm on 7 nights in a row |
| P2-9 | AI: summary prompt v7 from rater 2's points, rated by two human raters; summary acceptance on real weeks (none in the beta: 0 LLM calls); a new, declared AT-21 set version (a test of size, or per-user buffers) | The rating rests on one human; no real-week summary was generated; AT-21's sign test failed; changing v1's criteria after the result is not allowed | v7 ≥ 0.8 acceptance and ≥ 4.0 from two humans; real-week acceptance ≥ 0.8; the new AT-21 run against thresholds committed first |
| P2-10 | Process: create the plan's labels; every defect an issue, every fix a pull request that closes it; require green CI on `main`; no stray files on `main` (`cleanup-helper-copy.patch`) | No beta issue was filed; alpha fixes have no issue or PR links | Labels exist; each later fix links an issue and a PR; branch protection on |
| P2-11 | Operations: a hosting plan without sleep, the Kakao daily cap on every call, the consent list final, beta accounts deleted on request | An open listing on free tiers can exhaust the call budget (plan 2.3, N12) | A load check within the budget; deletion requests processed and recorded |
| P2-12 | Raise the server version (`APP_VERSION`) with every deployed server change, starting with the next server release | `/api/health` reported 0.23.0 for `c96f481`, `fc9021e` and the account-deletion code, so a running server can't be identified without the deploy log | Each deploy changes the version on `/api/health`, and the request log shows it |
