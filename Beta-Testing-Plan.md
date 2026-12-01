# JustInTime — Beta Testing Plan

Team 18 · SWPP 2026 · Iteration 5

## Revision History

This is a prospective plan. Objectives and thresholds below are fixed as of version 1.0. If any of
them changes during or after the beta, the change and its reason are added to
[section 8](#8-changes-to-this-plan) instead of editing the original line.

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-11-26 | First version: objectives, participants, telemetry, AI quality evaluation, feedback and bug handling |
| 1.1 | 2026-11-26 | Before the beta, following the course's telemetry requirements: crash and ANR rate limits (crash ≤ 1%, ANR ≤ 0.5%), the required metric groups in section 3.0, and response time per feature. The crash-free threshold of 1.0 (≥ 95%) is replaced, see section 8 |
| 1.2 | 2026-12-01 | Before the beta, after the course clarified its requirements: crashes are reported as counts with their details, not as a rate; the ANR target is below 1%. See section 8 |
| 1.3 | 2026-12-01 | Before the beta: response time is split into our server's own time (judged against N8 / N9), external API call time (Kakao, Seoul bus / subway; reported only) and the total time the user waited (reported only). Needs one server addition, requested from the backend. See section 8 |

---

## 0. What is being tested

**JustInTime** is an Android alarm app that computes when to wake up from an event's arrival time:
*alarm = start − (prep time + travel time + safety buffer)*. After the alarm is dismissed it records
the departure and arrival on the device, and a nightly training job uses those records to
personalize the prep estimate, the travel correction and the safety buffer. A weekly report
summarizes the week, with a one-paragraph summary written by an LLM from the week's figures only.

The core loop the beta exercises, on the testers' own phones and without help from the team:

1. Install, sign up, set home (first-run guide).
2. Add an event (destination, arrival time, route) → the alarm is computed and set.
3. The alarm rings (locked, silent, after a reboot, offline).
4. "일어났어요 · 이동 기록 시작" → departure and arrival are recorded automatically.
5. The next alarms are recomputed from what was learned; the weekly report shows the result.

| Item | Beta build |
| --- | --- |
| App | Signed release build, version `0.22.0` (each fix raises `versionCode`, so an update installs over the previous build with the same release key) |
| Server | Shared server on Render, version read from `/api/health` at the start and end of the beta and recorded here |
| Device requirement | Android 14 or later (`minSdk = 34`) |
| Language | Korean UI |

Related pages: [Requirements & Specifications](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter1%E2%80%90reqspec)
(US-24, US-25, AT-31, AT-32 and the non-functional requirements N1, N2, N8, N9, N11, N13–N15, N19, N26) ·
[Testing, Iteration 4](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter4%E2%80%90testing)
(AI module testing in section 5, UAT in section 6) ·
[Testing, Iteration 5](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing) ·
[Privacy Policy](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Privacy-Policy).

---

## 1. Beta Objectives

The in-class alpha and both UAT cycles ran in a classroom, where some things can't be tested: a
real morning commute, movement and arrival detection outdoors, a week of learning, and a phone the
team never touched. The four objectives below cover exactly those gaps.

### O1. Does the alarm ring reliably on real phones, in real mornings?

**Why it matters.** An alarm app that misses one morning loses the user's trust for good. N1 ("no
missed alarms in 30 days") and N2 ("fires within 5 s of the set time") are still unverified: the
classroom sessions only covered alarms set a few minutes ahead. Phone makers' battery savers
(Doze, app standby, vendor "sleeping apps" lists) are the main real-world risk and differ per device.

**Evidence.** `AlarmLog` rows uploaded by the app (`scheduled`, `fired`, `snoozed`, `dismissed`,
`silenced`) compared with the alarm time the app had registered (`alarm_at`); Crashlytics crash and
ANR reports; problem reports that mention a missed alarm.

**Success criteria.**

| Metric | Threshold |
| --- | --- |
| Missed alarms: alarms that were switched on, not changed or cancelled before their time, and have no `fired` row within 60 s | **0** caused by the app (a missed alarm caused by a force-stop or the phone being off is counted but reported separately) |
| Ring delay: `fired.occurred_at − alarm_at` | p95 ≤ 5 s (N2) |
| ANR rate: beta users with at least one user-perceived ANR (App Not Responding) ÷ daily active beta users, over the beta (Crashlytics); the number of ANRs is reported with it | < 1% |
| Crashes: number of crashes and of testers who had one, per app version, each with its stack trace, screen and device (Crashlytics) | reported as counts, no rate claimed; every crash is triaged (section 5.3) and a crash on the alarm screen is S1 |

With a handful of testers, one crash would move a crash rate by many points, so a rate would say
nothing; crashes are therefore reported as counts with their details, and each one is triaged.

N1 asks for 30 days, which the schedule doesn't allow. As decided on 11-23, the evidence for N1 is
the seven-morning device test (AT-24) plus the five-day beta, and it is reported as such, not as a
30-day result.

### O2. Can a new user get from install to a first alarm alone?

**Why it matters.** US-25 / AT-32: a tester installs the signed build without developer tools, then
signs up, sets home and gets a first alarm without help. In UAT cycle 2 (11-23) testers took a long
time to find how to continue after picking a home, and the back button skipped steps; these were
fixed for the beta and need checking with people who have never seen the app.

**Evidence.** Server timestamps per tester: `User.date_joined`, the first saved home, the first
`POST events` that returns a plan, the first `AlarmLog` `scheduled` row; the number of help
requests to the team during setup (counted by the team, from the problem-report inbox and the
tester channel); one setup question in the final survey.

**Success criteria.**

| Metric | Threshold |
| --- | --- |
| Testers who have a scheduled alarm within 24 h of signing up, with no help from the team | ≥ 80% of testers |
| Median time from sign-up to first scheduled alarm | ≤ 10 min |
| Testers who answer "agree" or "strongly agree" to "I could set it up without help" | ≥ 80% |

### O3. Do testers actually use it as their real alarm during the beta?

**Why it matters.** The whole value of the app (personalization) depends on daily use: no alarms
and no trip records mean nothing to learn. This is the "are people really using it" question of
US-25.

**Evidence.** Per tester and day: authenticated requests (`ApiRequestLog`), events added, alarms
rung and how they were ended (`AlarmLog`), departures and arrivals recorded (`TripObservation`),
alarm time changes, weekly report views.

**Success criteria.**

| Metric | Definition | Threshold |
| --- | --- | --- |
| Active days | Days with at least one authenticated request, per tester | median ≥ 4 of 5 |
| Mornings with a JustInTime alarm | Days with at least one `fired` row, per tester | median ≥ 3 of 5 |
| Trip completion | Rung-and-dismissed alarms that are followed by both a departure and an arrival record before the event start + 2 h | ≥ 70% |
| Retention to the end | Testers active on at least one of the last two days | ≥ 60% |

### O4. Does the learning make the alarm more accurate than a fixed plan?

**Why it matters.** This is the claim of the project (US-24, AT-21, AT-31): the personalized alarm
is closer to reality than raw Kakao travel time plus a declared prep time and a fixed buffer. The
MAE targets N13 and N14 have never been measured because real trips were too few.

**Evidence.** For each completed trip: predicted vs observed prep time (alarm dismissal → departure)
and travel time (departure → arrival); the raw Kakao minutes at decision time; the on-time result
against the promised on-time probability τ. Computed by the S-6 beta summary command (section 3.3).

**Success criteria.**

| Metric | Threshold |
| --- | --- |
| Prep time MAE (N13) | ≤ 12 min with the global model; ≤ 7 min personal is reported but not expected after one week |
| Travel time MAE of the corrected estimate vs raw Kakao (N14) | MAE at least 20% lower than raw Kakao (e.g. raw Kakao off by 10 min on average → corrected off by ≤ 8 min) |
| Calibration gap per τ bucket (N15) | ≤ 0.10, only for buckets with ≥ 3 arrivals (`MIN_BUCKET_SAMPLES`) |
| On-time rate per tester and week (AT-31) | reported, with the promised τ next to it; no fixed threshold |

**Minimum sample.** A metric is judged only if it has at least 12 completed trips across testers
(and at least 3 per bucket for calibration). Below that, the result is written as "insufficient
data, n = …", not as passed or failed. The offline comparison on a frozen set of constructed
mornings (AT-21, section 4.2) gives a second, controlled answer to the same question.

---

## 2. Participants and Distribution

### 2.1 Who

| Group | Number | How they are found | Notes |
| --- | --- | --- | --- |
| In-class testers (assigned by the course) | about 3 | Assigned in class | Use the same build and the same instructions; their data is tagged as `in-class` and reported separately |
| Out-of-class testers (the external beta) | about 4 | Personal invitations to team members' college-student friends who are not taking SWPP | Invited one by one; they form the measured cohort with the in-class testers (2.3) |

**Intended tester characteristics.**

- Has their own Android phone with Android 14 or later, and will use it as their main alarm for
  the beta period. Testers with different phone models are preferred, since background limits and
  battery-saving behavior differ between models.
- Has at least three mornings during the beta (12-07 – 12-11) with a fixed arrival time (class, work, appointment)
  at a place more than 1 km from home, reached by public transit, walking or bicycle in Seoul or
  nearby (Kakao routing and the Seoul transit data cover this area).
- Reads Korean (the UI is Korean only).
- Not taking SWPP 2026 and has not used the app before. Team members' and QA accounts are
  excluded from every number (N26).

### 2.2 When

| Step | Date |
| --- | --- |
| Invitations and consent | 12-06 – 12-07 |
| Install and setup (O2 is measured from here) | 12-07 (day 0) |
| Beta use | 5 days, 12-07 – 12-11 |
| Final survey and optional interviews | 12-11 – 12-12 |
| Aggregation (S-6) and write-up in the Testing Documentation | 12-12 – 12-13 (in any case before the request log purge after 30 days) |

### 2.3 How testers get the app

The beta is **open (unrestricted)**: the app is published on the ONE store listing, and anyone
can install it during the beta. The objectives O1–O4, however, are measured only on a
**measured cohort**: the in-class testers and the invited out-of-class testers who agreed to the
consent text (section 3.4). Users who install from the store on their own have not given that
consent, so their data is left out of every beta number; their crash reports (Crashlytics) and
problem reports are still triaged as bugs (section 5).

Known limit of an open listing: the shared server and Kakao routing run on free tiers with a
daily call budget (N12). The daily counts (S-4) include the total number of users, and if the
budget comes close to its limit, the listing is narrowed to invited testers and the change is
recorded in section 8.

- **Install.** From the ONE store listing. The release uses the team's release key, so later
  fixes install over the beta build as store updates. Testers who can't use ONE store get the
  same signed APK by link, with the install guide (AT-32: allow installs from this source,
  install, open).
- **Account.** Each tester signs up in the app with their own email (or Kakao / Google). The team
  keeps a private list that maps tester number → server user id, so numbers can be reported per
  tester without names or emails.
- **Instructions.** A one-page guide: what the app does, the permissions it asks for and why
  (notifications, exact alarms, precise and background location only while a trip is recorded),
  how to report a problem, and how to leave the beta.
- **No help during use.** The team doesn't sit with testers. Questions go through the channels
  in section 5.2 and every help request is logged (it counts against O2).

---

## 3. Telemetry and Instrumentation Plan

### 3.0 Metrics required by the course

| Required | Where in this plan |
| --- | --- |
| ANR (App Not Responding) rate below 1% | O1 threshold; "ANR rate" row of 3.2 |
| Crash reports: whether the app crashed, and the details | Firebase Crashlytics (each crash with stack trace, app version and device); "Crashes" row of 3.2, triage in 5.2–5.3. Counted, no crash rate is claimed |
| Usage count per feature | "Feature usage" rows of 3.2: events added, alarm time changes, alarms rung / snoozed / dismissed, trips recorded, weekly report views, route lookups, problem reports |
| Response time | "Response time" rows of 3.2: p50 / p95 per API endpoint, split into our server's own time (judged), external API call time and total time (both reported) |
| Team-specific metrics | Missed alarms and ring delay (O1), time to first alarm (O2), trip completion (O3), prep / travel MAE, calibration and on-time rate (O4), LLM summary acceptance (section 4) |

### 3.1 Principle

The app does not send separate analytics events. Almost every core event is already stored by the
server as a side effect of normal use, so the beta metrics are **computed from server records**
(decision S-4, Iteration 4), plus **Firebase Crashlytics** for crashes. One addition is made for the beta, requested from the
backend: each request log row also records the time spent waiting on external APIs (Kakao, Seoul
bus / subway) and the number of those calls, so that response time can be split (3.2).

### 3.2 Metrics

| Metric | Definition and calculation | Source | Objective |
| --- | --- | --- | --- |
| Daily active testers | Distinct `user` per day among beta accounts with ≥ 1 authenticated request | `ApiRequestLog` | O3 |
| Sign-ups | Beta accounts with `date_joined` in the period | `User` | O2 |
| Time to first alarm | First `AlarmLog` `scheduled` row − `date_joined` | `User`, `AlarmLog` | O2 |
| Events added | `Event.created_at` per tester and day | `Event` | O3 |
| Alarms rung / snoozed / dismissed / silenced | Count of `AlarmLog.kind` per tester and day | `AlarmLog` | O1, O3 |
| Missed alarm | An enabled alarm whose `alarm_at` passed with no `fired` row within 60 s and no later `scheduled` row that moved it | `AlarmLog`, `PlanRevision` | O1 |
| Ring delay | `fired.occurred_at − alarm_at`, p50 / p95 | `AlarmLog` | O1 |
| Departures and arrivals detected | `TripObservation` by kind; share recorded automatically vs by the "도착했어요" button | `TripObservation` | O3, O4 |
| Trip completion | Dismissed alarms followed by departure and arrival before start + 2 h, ÷ dismissed alarms | `AlarmLog`, `TripObservation` | O3 |
| Alarm time changes | `PUT events/{id}/alarm/time` and proposal accept / reject requests | `ApiRequestLog` | O3 |
| Weekly report views | `GET reports/weekly` requests per tester | `ApiRequestLog` | O3 |
| Server error rate | 5xx ÷ all requests, per day and app version | `ApiRequestLog` (`status_code`, `app_version`) | O1, O3 |
| Response time: server's own time | `duration_ms − upstream_ms` (time minus the wait on external APIs), p50 and p95 per endpoint (`route`) and app version. Pass / fail applies here: `POST events` and recompute p95 ≤ 300 ms (N8), `routes/candidates` p95 ≤ 2 s (N9) | `ApiRequestLog` (`duration_ms`, `upstream_ms`) | quality |
| Response time: external API calls | Time spent waiting on Kakao and Seoul bus / subway APIs (`upstream_ms`), p50 and p95 per endpoint, number of calls (`upstream_calls`), failed and timed-out calls. Reported only, no pass / fail: outside the team's control | `ApiRequestLog` (`upstream_ms`, `upstream_calls`) | quality |
| Response time: total | `duration_ms`, the whole time the user waited, p50 and p95 per endpoint. Reported only | `ApiRequestLog` (`duration_ms`) | quality |
| Feature usage | Requests per feature, per tester and day: events added (`POST events`), event edits, alarm time changes, route candidates and history, weekly report views, calendar import, learning reset, problem reports (`POST support/inquiries`) | `ApiRequestLog` (`route`, `method`) | O3 |
| Crashes | Number of crashes and number of testers with ≥ 1 crash, per app version and day; for each crash the screen, stack trace, device and the issue it was filed as. Counts only, no rate | Firebase Crashlytics | O1 |
| ANR rate | Beta users with ≥ 1 user-perceived ANR ÷ daily active beta users | Firebase Crashlytics (ANR reports), `ApiRequestLog` for active users | O1 |
| Prep / travel MAE, calibration, on-time rate | Section 1, O4 | `TripObservation`, `PlanRevision`, learned values | O4 |
| LLM summary acceptance | LLM answers accepted by `check_text` on the first call ÷ calls | `LlmCall` | section 4 |
| Battery (N11) | Optional: testers send a screenshot of Settings › Battery for JustInTime on one day with a trip | Tester, final survey | quality |

Everything can be split by `app_version` (sent as `X-App-Version`), so a fix released mid-beta can
be compared before and after.

### 3.3 Tools to have ready before day 0

| Tool | Status | Owner |
| --- | --- | --- |
| Crashlytics enabled in the release build (A-6), test crash seen in the console | ✅ in the build (`crashlyticsEnabled = true` for release, off for the QA build); console check ⏳ before day 0 | App |
| **S-4** management command: the daily counts of 3.2 per day and app version | ⏳ to be built | Server |
| **S-6** management command: the end-of-beta summary (AT-31, O4) | ⏳ to be built | Server |
| External API call time on each request log (`upstream_ms`, `upstream_calls`) and the split response-time output of `telemetry_daily`. Rows recorded before it is deployed (including the 11-30 alpha) can't be split; if it isn't deployed by day 0, N8 / N9 are judged on total time and the report says so | ⏳ requested 2026-12-01 | Server |
| Beta cohort list (user ids) and the exclusion of team and QA accounts (`qa-ui-…`, `depcheck_…`) from learning and from every count (N26) | ⏳ | Server |
| Problem reports delivered to all three team members (`SUPPORT_INBOX_EMAILS`) | ✅ since server 0.21.0 | Server |

If S-4 is not ready on day 0, the counts are taken from the admin lists of `ApiRequestLog` and
`AlarmLog`, which already filter by date and kind; S-6 must exist before the request logs are
purged after 30 days.

### 3.4 Privacy and consent

- **Consent.** Consent is collected through a short online form before installing. It says what
  is collected, why, for how long and how to leave, and links the
  [Privacy Policy](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Privacy-Policy).
  Only testers who submitted the form are in the measured cohort. The in-app sign-up also records
  the terms agreement.
- **No new data.** The beta uses only what the app already stores for its features, listed in the
  Privacy Policy section 1.
- **Location.** Location is used only from alarm dismissal until arrival. No movement trace is
  stored: only the fix that decided a departure or an arrival (N19); coordinates sent during a trip
  for route lookups are removed from the request log. If the on-device location change (remove
  coordinates from observation uploads) ships before the beta, no measured coordinate reaches the
  server at all; either way **no coordinate appears in any beta output**.
- **Request logs** store only allow-listed fields with passwords, tokens and keys removed, and are
  deleted after 30 days.
- **Crashlytics** gets no email, place name, coordinate or token; the user id, if set, is the
  numeric server id only.
- **LLM.** The weekly summary prompt contains only the week's aggregate figures, never event titles,
  dates, places or account data.
- **Reporting.** Results are reported per tester number and in aggregate; emails, nicknames, event
  titles and place names never appear in the wiki, slides or the team's notes. The id mapping is
  kept privately by the PM and deleted after the course.
- **Leaving.** A tester can stop at any time, reset their learning data (내 정보 › 계정 ›
  기록 초기화) or ask for account deletion through 문의하기; their data is then removed from the
  analysis. After the course, beta accounts are deleted on request.

---

## 4. App-specific AI Quality Evaluation

### 4.1 AI features in scope

| Feature | What it does | Quality dimensions |
| --- | --- | --- |
| M1 Prep time estimate | Learns the time from waking to leaving, from morning blocks and GPS departures | Accuracy (MAE), calibration of the upper quantile used for the alarm |
| M2 Travel correction | Corrects Kakao's travel minutes by route, time of day and walking speed | Accuracy gain over raw Kakao |
| Safety buffer and on-time probability | Turns the prep and travel distributions into an alarm time for the promised τ and shows P(on time) for any alarm time | Calibration: promised vs observed on-time rate; no "100%" shown |
| LLM weekly summary | One Korean paragraph (해요체) from the week's figures, with a template sentence whenever the LLM is not allowed, fails or is rejected | Faithfulness (no invented numbers), rule compliance, usefulness |

Out of scope: one-line natural-language event input (M3, US-19) is not built; the build-or-drop
decision is pending, and it is not in the beta build.

### 4.2 Offline evaluation (frozen sets, before the beta numbers)

These are the existing AI Module Testing plans; the beta does not replace them.

- **Weekly summary set (S-3).** Plan and thresholds were declared on 2026-11-16 in
  [Testing, Iteration 4, section 5.3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter4%E2%80%90testing):
  ≥ 35 constructed weeks in `backend/apps/reports/eval/weekly_summary_cases.json`, run by
  `eval_weekly_summary`, committed together with the thresholds before the first run. Thresholds:
  first-call acceptance by `check_text` ≥ 80% · shown summaries that pass the checks or are the
  template = 100% · invented numbers = 0 · template without an LLM call for not-allowed weeks =
  100% · mean human rating ≥ 4.0 (10 cases, two raters who didn't build the set). The note of
  11-20 for server 0.22.0 (thin-week cases, `PROMPT_VERSION` 5) applies.
- **Learning vs baseline (AT-21).** A frozen set of constructed mornings with known prep and
  travel, run through the real training and alarm code with and without learning (raw Kakao,
  the declared prep, a fixed buffer), reporting MAE, the on-time rate and the slack left.
  Committed before the run, in the same way as S-3.

Results of both go to Testing, Iteration 5, section 5, with the model name, `PROMPT_VERSION` and
the commit.

### 4.3 How beta usage informs the evaluation

Beta data is the first real test of M1, M2 and the buffer, and an out-of-set check of the summary.

| Feature | Method on beta data | Threshold |
| --- | --- | --- |
| M1 | For each completed morning: predicted prep vs observed (dismissal → departure); MAE over all, and per tester | ≤ 12 min (N13), judged only with ≥ 12 mornings |
| M2 | For each completed trip: abs(corrected − observed) vs abs(raw Kakao − observed); relative MAE reduction | ≥ 20% (N14), judged only with ≥ 12 trips |
| Buffer / probability | Group arrivals by the τ of the alarm that rang; observed on-time rate per bucket vs the bucket's τ | gap ≤ 0.10 per bucket with ≥ 3 arrivals (N15) |
| LLM summary | Every summary generated in the beta is checked by `check_text` when it is made; the team reviews the shown summaries (figures and text only, no user content) for invented or wrong numbers; testers rate the summary they saw (survey, 1–5) | first-call acceptance ≥ 80%, invented numbers in shown summaries = 0, tester mean ≥ 4.0 |

Beta mornings are **not** added to the frozen sets: the sets stay constructed data, so no real
user input is copied into the repository. Only aggregate errors are kept.

### 4.4 Failure analysis

Every trip with a large error (an absolute error above 10 min for prep or travel) and every late
arrival is classified by the team from the records alone (no contact with the tester needed):

| Cause | How it is recognized |
| --- | --- |
| Woke up late / snoozed | Snooze rows, dismissal long after the first ring |
| Detection error | Departure or arrival far from the expected time, poor accuracy (> 50 m), or arrival recorded by the button |
| Route switched or a different mode | The route actually taken differs from the planned one |
| Kakao estimate off (transit delay, transfer) | Observed travel far above raw Kakao on an otherwise normal trip |
| Not a commute morning | Left from somewhere other than home, or the event was skipped |
| Learning lag | Too few observations for the tester (the global model was used) |

Counts per cause go into the results. A cause that comes up more than twice becomes an issue
(section 5.3), and mornings that are not valid samples (not from home, skipped) are excluded from
MAE with the exclusion rule written down before the S-6 run.

---

## 5. Feedback, Interviews, and Bug Handling

### 5.1 Surveys and interviews

| When | What | Analysis |
| --- | --- | --- |
| Day 0 (with consent) | Phone model and Android version, usual commute mode and length, current alarm habit | Describes the group; explains per-device results |
| Day 5 (12-11) | Final survey: SUS (10 items, same as the UAT), "I could set it up without help" (O2), "I trusted it as my only alarm" (1–5), usefulness of the weekly summary (1–5), the most confusing screen, optional battery screenshot | SUS score per tester and mean, compared with the UAT cycles; Likert means; free text grouped into themes and linked to issues |
| 12-11 – 12-12 (optional) | 15-minute interview with 1–2 testers, chosen to include one with many missed or late mornings | Notes in the team folder, findings summarized in Testing, Iteration 5 |

Free-text answers are not copied verbatim into the wiki if they mention places or schedules.

### 5.2 Reporting channels

1. **In-app "문제 신고"** (내 정보 › 도움, and 문의하기 in the help screen): the report carries the
   app version and device info and is emailed to all three team members. This is the main channel.
2. **Tester chat** (a KakaoTalk open chat) for quick questions
   and screenshots.
3. **Crashlytics** for crashes and ANRs, without any action by the tester.

The PM triages all three **once a day** during the beta (the course's "the team triages daily"),
and replies to the tester within a day.

### 5.3 Severity, priority and tracking

Every report that is a defect becomes a **GitHub issue** in this repository with the labels `bug`
and `beta`, one severity label (`S1-critical`, `S2-major`, `S3-minor`, `S4-cosmetic`) and one
component label (`app`, `server`). The issue holds the app version, device, steps and the triage
date, never the tester's email or places.

| Severity | Meaning | Examples | Response |
| --- | --- | --- | --- |
| S1 Critical | The alarm fails, or data or privacy is at risk | Alarm didn't ring or rang at the wrong time; crash on the alarm screen; data of one user visible to another; coordinates or tokens in a log | Fix immediately; hotfix build or server deploy within 24 h; affected testers told |
| S2 Major | A core task can't be finished, with no workaround | Can't sign up or set home; event can't be saved; arrival never recorded outdoors with good GPS; a crash elsewhere | Fix during the beta, target 48 h |
| S3 Minor | A core task works but is wrong or confusing, or there is a workaround | Wrong number on a screen; a misleading message; layout broken on one phone | Scheduled for the final build (12-04) |
| S4 Cosmetic | Wording, spacing, color | Developer-style text, alignment | Backlog; fixed if time allows |

Priority follows severity first, then the number of testers affected. A duplicate is linked to the
first issue and raises its count.

### 5.4 Fixing and verifying

- A fix comes with a test that fails before it and passes after it (JVM unit or device test for
  the app, pytest for the server), in the same commit, as in the team's testing policy.
- All four CI jobs pass on the pull request before merging (backend pytest, app–server contract,
  app unit tests with lint and build, device integration tests).
- **App fixes**: a new signed build with a higher `versionCode`, installed over the previous build
  on a team phone first; testers are asked to update, and `app_version` in the request log shows
  who did.
- **Server fixes**: deployed to Render; `/api/health` version and the nightly training run are
  checked the same day. Changes to the learning or alarm logic during the beta are avoided because
  they change what O4 measures; if one is needed (S1/S2), its date is recorded and O4 is reported
  before and after it.
- The issue is closed only when the fix is confirmed on a phone (by the reporter where possible,
  otherwise by the team, with the steps from the report), and the in-class alpha scenarios S1–S5
  are re-run once on the final build as a regression check.

---

## 6. Roles

| Role | Person | Beta responsibilities |
| --- | --- | --- |
| PM | Sooyeon Kim | Recruiting and consent, tester guide, daily triage, survey and interviews, results write-up |
| App | Jinho Kim | Signed builds and the install guide, Crashlytics, app fixes |
| Server | Junha Park | S-4 and S-6 commands, cohort and QA exclusion, server fixes and deploys, AI evaluation runs |

---

## 7. Reporting the results

At the end of the beta the results are written to
[Testing, Iteration 5, section 8](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter5%E2%80%90testing):
for each objective O1–O4 the measured value next to its threshold (✅ met · ⚠️ below target ·
❌ failed · "insufficient data"), the number of testers and trips behind it, the server and app
versions, the issues found with their severity and status, and the follow-up actions.

---

## 8. Changes to this plan

Changes made after version 1.0 are recorded here with their date and reason. The original
objectives and thresholds above are left as they were.

| Date | Section | Change | Reason |
| --- | --- | --- | --- |
| 2026-11-26 | 1 (O1), 3.0, 3.2 | "Crash-free users ≥ 95%" replaced by crash rate ≤ 1% and ANR rate ≤ 0.5%; response time per endpoint and usage per feature listed as their own metrics; section 3.0 added | The course set these telemetry requirements after version 1.0. Changed before the beta started, so no result was seen |
| 2026-12-01 | 1 (O1), 3.0, 3.2 | Crash rate ≤ 1% removed: crashes are reported as counts with their details. ANR threshold changed from ≤ 0.5% to < 1% | The course clarified that crashes are to be counted, not claimed as a rate, and set the ANR target at below 1%. Changed before the beta started, so no result was seen |
| 2026-12-01 | 3.0, 3.1, 3.2, 3.3 | Response time split in three: our server's own time (`duration_ms − upstream_ms`) is judged against N8 / N9; external API call time (Kakao, Seoul bus / subway) and total time are reported without pass / fail. 3.1 now names the one added field | To tell our server's performance apart from Kakao's latency, which the 11-30 alpha mixed together (`POST events` p95 8,862 ms, `routes/candidates` p95 5,269 ms in total time). Changed before the beta started |
