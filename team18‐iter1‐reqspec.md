# JustInTime — Requirements & Specifications

## 1. Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-09-30 | Iteration 1. Based on the revised proposal (09/25) and the app as of 0.9.0 |
| 1.1 | 2026-10-07 | Updated to 0.10.0 (`main` `0682182`): sign-up checks, per-event alarm switch, per-mode route tabs, address search. Added US-26 and AT-27 |
| 1.2 | 2026-10-07 | Add details for Customer and Competitive Landscape section |
| 1.3 | 2026-10-08 | Reorganized along the course template. Each user story now carries its acceptance tests (AT-28 to AT-32 added for the five stories that had none). Non-functional requirements grouped by quality attribute, with availability and scalability items added. The UI section describes each screen's inputs, transitions and failure handling. Travel correction described as per route, not per user. Statuses re-checked against `main` `85ab870` |
| 2.0 | 2026-10-18 | Iteration 2 (app 0.11.0, `main` `8148108`). Route candidates grouped by mode with the fastest preselected and a guide sentence; walking and cycling routes open a map preview. Arrival is confirmed on entering 100 m instead of a 2-minute stay. Adding an event resets that day's manual alarm switches. Weekly report redesigned, with a day detail screen (⑨) and an LLM-written summary that falls back to a fixed sentence. Added US-27 to US-29, AT-33 to AT-39 and N46 to N49; statuses re-checked |
| 2.1 | 2026-10-23 | Statuses re-checked against `main` `e3698d7`. Weekly repeat built (US-29, AT-39). Calendar link screen ⑱ after sign-up and calendar switches in ⑯; import lists only linked calendars (US-12, AT-40). Every route mode opens a map preview. A failed route lookup during a recompute keeps the last alarm (N50). Departure also from coarse fixes far from home; trip progress no longer says "preparing" without evidence. Test counts updated |
| 3.0 (draft) | 2026-10-30 | Iteration 3, in progress (source 0.14.0, `main` `af9f8c7`). Stories from the 10/22 and 10/26 meetings and the server work so far: a safety buffer learned from lateness (US-30), prep time learned from GPS departures (US-31), manual arrival (US-32), marking an event as not attended (US-33), prep when leaving from somewhere other than home (US-34), more than one home (US-35). Social sign-in and event editing are ready on the server but not in the app (US-1, US-3). Up to five transit routes, and a default route from past choices (US-9). App logo (section 7). Added AT-41 to AT-51 and N51 to N53. Only the stories touched in Iteration 3 were re-checked |
| 3.0 | 2026-11-06 | Iteration 3 (server 0.20.0, `main` `5dc51ef`). The app now uses what the server prepared: event editing (US-3), social sign-in (US-1), manual arrival (US-32), "not attended" (US-33), prep from another origin (US-34), the default route (US-9), logout with token revocation and encrypted tokens (N23, N52). Password reset and change (AT-52). Reroute when late in transit and a route check before departure (US-17, AT-54, AT-55). More than one home (US-35), user-made event types (AT-56), safer event creation (AT-53). Learning adds walking speed and time-of-day factors; the buffer starts at 5 minutes (US-30). Up to seven transit routes (AT-42). App logo. Statuses re-checked |
| 4.0 (draft) | 2026-11-16 | Iteration 4, in progress ("hardening and UAT"; app on `main` `d296ce4`, server on `back-iter4` `86a1293` = 0.21.0, not deployed; the shared server is still 0.20.0). Group rooms (US-20, US-21) deferred: the iteration went to the heuristic-evaluation fixes and the UAT. New stories US-36 to US-48 and tests AT-57 to AT-76 for what Iteration 4 built or contracted: bottom tabs with a redrawn Home and new Trip and Report tabs, a Sunday report reminder, the first-run guide, help and contact, the alarm time sheet with the server's user-set alarm, confirmation and change proposals, repeating events edited "this / following", login lock, learning reset, managing own event types, saved-home names, the time wheels, plain wording and nickname errors, and the route history API. New N54 to N59. Statuses re-checked for the stories Iteration 4 touched, including the 3.0 items merged on 11-07 (retry-safe creation, saved homes sync, own event types, the pre-departure flag). Section 7 redrawn for the tab structure; ⑤ Risk choice is replaced by the alarm time sheet and ⑯ Settings by the Me tab |
| 4.0.1 (draft) | 2026-11-16 | Corrections after an independent check against the code: AT-74 is 🚧 (its device test fails); AT-73 and AT-74 name their device tests as such; AT-67 and N57 state when a change proposal is raised (an own time is checked on every recompute); N54 says when the failure count starts over; N59 lists everything an inquiry stores; the trip tab's failure card and [지도로 보기] (view on map) |
| 4.0.2 (draft) | 2026-11-16 | Server 0.21.0 deployed on 11-16 (`back-iter4` merged into `main` `a175b4d`): the Iteration 4 goal and the meaning of "server only" updated. Statuses are unchanged: no Iteration 4 story has been checked end to end against the deployed server yet |

Status: ✅ done · 🚧 partial · ❌ not started

---

## 2. Project Abstract

A normal alarm asks for a clock time, so the user has to add up preparation, travel and a
safety margin in their head, and people misjudge all three. JustInTime asks instead how
sure the user wants to be of arriving on time (τ, for example 0.90 for a class and 0.99 for
an exam) and works backwards from the event: the alarm is the event start minus a
safety buffer (5 minutes at first, then adjusted nightly from the user's own lateness)
minus the τ-quantile of preparation plus travel time. Travel comes from
Kakao routes, corrected by trips observed on the same route, the time of day and the user's
own walking speed, and preparation is learned from the time between dismissing the alarm and
leaving home, with one tap per finished routine block splitting it. The alarm rings on a locked screen and after a
reboot even when the server is down, and departure and arrival are recorded automatically
by GPS. The app shows how each alarm was derived, labels every figure as measured or
fixed, and lets the user pick the risk they accept from a few wake-up options with their
on-time probability. A weekly report says whether the promised on-time rate held and
sums up the week in a few sentences.

## 3. Customer

JustInTime is for people who must be somewhere at a set time and wake up by alarm for it:
university students, commuters and anyone with an early appointment. Routes come from
Kakao, so it works anywhere in Korea; in Seoul, real-time subway and bus arrivals are added
to the routes.

| | Customer type | Pain |
| --- | --- | --- |
| U1 | Students with irregular schedules | Class times change daily, so one fixed alarm is too early or too late |
| U2 | Chronically late commuters | Underestimate the time they need |
| U3 | Over-bufferers | Wake an hour early "just in case" and lose sleep every day |
| U4 | Friends meeting at one place | One late member breaks the plan (Iteration 4) |
| U5 | Anyone who wants to automate their morning alarms | Frustrated by calculating when to set an alarm every day |

Primary: U1 and U3.

## 4. Competitive Landscape

Competitors are arrival-based alarm apps such as Arrive, which turn a destination,
preparation time and buffer into a wake-up time; alarm apps such as Alarmy, which make
waking up hard to skip; and Google Calendar's "time to leave" reminder.

| Feature | Arrive-type apps (e.g., Arrive) | Alarmy | Google Calendar "time to leave" | **JustInTime** |
| --- | :---: | :---: | :---: | :---: |
| Works out the time from the event instead of asking for a clock time | O | X | O | O |
| Uses travel time from a route service | O | X | O | O |
| Includes preparation time | O | X | X | O |
| Learns the user's own preparation time | X | X | X | O |
| Sets the safety margin as a probability (τ), not minutes | X | X | X | O |
| Shows how the time was derived | △ | X | X | O |
| Checks its own predictions afterwards | X | X | X | O |

O = yes · X = no · △ = partly

Not claimed as new: backward calculation, live traffic, wake-up missions. Our claims are
that (1) the margin is a probability, not minutes, (2) personal preparation time is
learned, and (3) predictions are checked after the fact and shown to the user.

---

## 5. Functional Requirements

**Iteration 1 goal**: one flow end to end: sign in → add an event → the server computes
the alarm → the alarm fires → departure and arrival land in the server DB. Done on the
emulator as of 0.10.0, including an automated run through the real UI (`qa/demo/run.py`).

**Iteration 2 goal**: turn the single alarm into a choice the user can reason about, and
close the loop with a report: routes grouped by mode, risk options with their probability,
home as a destination, arrival that is detected reliably, and a weekly report with a
plain-language summary. Done on the emulator as of 0.11.0 against a local server, with
the same automated UI run (signing up, adding an event, alarm, routine, GPS departure and
arrival, report).

**Iteration 3 goal**: make the alarm learn from what is already recorded, and let the user
correct what the app gets wrong: a safety buffer and a prep time learned without extra taps,
editing an event after its alarm is set, a manual arrival when GPS misses it, marking a
morning as not attended, and more than one home. Built on `main` `5dc51ef` (server 0.20.0
deployed), together with social sign-in, password reset, encrypted tokens and a reroute
suggestion when the user is running late. Checked by unit and API tests, CI and emulator
runs of each new screen; social sign-in with real accounts and the notification buttons have
not been tried on a physical phone yet.

**Iteration 4 goal** (2026-11-07 – 2026-11-20, "hardening and UAT"): fix what the heuristic
evaluation of 11-04 found (a crowded Home, developer wording, an alarm the user can't change or
approve, no help) and get the main flows ready for the user acceptance test on 11-16 and 11-18.
The app side is on `main` `d296ce4`: bottom tabs, a redrawn Home, Trip, Report and Me tabs, the
first-run guide, help and contact, wheel pickers, the alarm time sheet and the scope sheet for
repeating events. The server side was built on `back-iter4` `86a1293` (0.21.0): the user-set alarm,
confirmation and change proposals, "this / following" for repeating events, login lock, learning
reset, inquiries, saved-home name checks, plain wording and the route history. It was merged
into `main` (`a175b4d`) and deployed on 11-16, so the shared server runs 0.21.0. Group
rooms, planned here, are deferred.

### 5.1 User Stories

Each story follows `As a <role>, I want <capability>, so that <benefit>` and carries at
least one acceptance test (AT) in Given–When–Then form. Stories are grouped by the
iteration they are planned for; the code is ahead of the plan in places. `[CORE]` tests
are the candidates for the user acceptance test and are frozen after Iteration 3. IDs are
never reused; new stories and tests take the next free number. AT-28 to AT-32 were added
in 1.3 from the task lists in the full specification so that every story has a test; they
will be refined when their iteration starts. Statuses were re-checked against `main`
`5dc51ef` on 2026-11-06 (version 3.0). In 4.0 (draft) the stories touched by Iteration 4 were
re-checked against `main` `d296ce4` (app) and `back-iter4` `86a1293` (server); "server only"
means built and tested on the server (0.21.0, deployed on 11-16) but not connected in the app,
or not yet checked together with the app. The `[CORE]`
tests are frozen: where Iteration 4 changed a screen they describe, the change is noted in the
story's status line and the test text is left as it was.

#### Iteration 1: Vertical slice

**US-1** As a user, I want to sign in with email and password, so that my alarm data stays mine.<br>
Status: ✅ email, with password reset and change since 3.0; the server checks the password rules and requires terms consent. 🚧 Kakao and Google sign-in are built but not yet tried with real accounts (the debug key still has to be registered in both consoles)

- **AT-1** ✅ *Given* an unused email · *When* signing up · *Then* 201 with a JWT pair and a profile, and the consent time is stored; a reused email, no terms consent, or a password that fails the rules (8+ characters, letters and digits) → 400. The 11th sign-up attempt from one IP within an hour, successful or not → 429 with a Korean message and `Retry-After`, and no account is created
- **AT-2** `[CORE]` ✅ *Given* user A's event · *When* user B requests it by id · *Then* **404, not 403**; 403 would reveal that the id exists
- **AT-41** 🚧 unit and API tests; not yet with real accounts · *Given* an ID token from the Kakao or Google SDK · *When* the app sends it to `POST auth/social/{provider}` · *Then* a linked account gets 200 with a JWT pair; a new one gets 201 with terms consent, or 400 `social_terms_required` and the app opens the terms screen; an email already used by another sign-in method gets 409, the accounts are not merged, and the app names the original sign-in method. Settings can link and unlink providers
- **AT-52** ✅ (added in 3.0) *Given* a forgotten password · *When* "비밀번호 찾기" (find password) sends the email · *Then* the server answers the same for any email and mails a 6-digit code valid for 10 minutes to accounts that have a password; a code allows 5 tries and a new request voids the old one; a correct code sets the new password. A signed-in user changes the password in settings with the current one. Email verification is optional and never blocks sign-in (server only in 3.0; the app has a code screen under settings since `1bc8617`, merged on 11-07)

**US-2** As a new user, I want to set my home and usual prep time once, so that I don't enter them per event.<br>
Status: ✅

- **AT-3** ✅ *Given* an account with no home · *When* opening Home · *Then* a banner asks for a home and plans stay `no_home`; saving a home recomputes them. A usual prep time outside 5–240 min is rejected by the server too (400 with a Korean reason on that field), and nothing else in the request is saved

**US-3** As a student, I want to add an event with time, category, destination and route, so that I get an alarm right away.<br>
Status: ✅ a saved event can be edited since 3.0 (the add screen, reused as "일정 수정"); since 4.0 (`6d6627b`, merged 11-07) the app uses the server's retry-safe creation and shows its field errors (AT-53). 🚧 the new "알람 추가" (add alarm) sheet with three required fields (Figma `545:192`, H2-8) isn't built; ⑫ is still the add screen

- **AT-4** ✅ *Given* a home is set · *When* creating an event with a place · *Then* the response carries its `alarm_plan`; without a place the status is `no_place` and no time is invented. An origin and destination less than 50 m apart → 400, shown under the destination field
- **AT-26** ✅ emulator (since 3.0) · *Given* a saved event · *When* changing its time, place or route from "일정 수정" (edit event) at the bottom of ④ · *Then* the server recomputes and the new alarm replaces the old one; a new place or origin asks for the route again, a change of time or τ recomputes without a route lookup, and moving an event to another day resets that day's manual switches
- **AT-53** ✅ emulator (added in 3.0; app side in 4.0, `6d6627b`) · *Given* an event being created · *When* the alarm computation fails unexpectedly, or the same request is sent again with its `client_request_id` · *Then* the event is still saved with `route_failed` (it used to be lost with a 500), a resend returns the first event with 200 instead of a second one, and every error is JSON with a Korean message. The app sends a `client_request_id` made when ⑫ opens (the same one on retry), shows "일정을 저장하지 못했어요. 입력한 내용은 그대로 있어요" (couldn't save the event; your input is kept) with [다시 시도] (retry), puts each field's reason under that field, and offers to continue an unsaved draft. The 200 resend is checked by unit tests only

**US-4** As an over-bufferer, I want the alarm broken into prep, travel and buffer, so that I can trust it and sleep longer.<br>
Status: ✅

- **AT-5** `[CORE]` ✅ *Given* prep 30 + travel 27 + buffer 10 for a 14:30 event · *When* opening the alarm screen · *Then* the alarm is 13:23, prep + travel + buffer = start − alarm exactly, and each item is labeled measured or fixed

**US-5** As a user, I want the alarm to fire on a locked screen and after a reboot, so that I can fall asleep trusting it.<br>
Status: ✅ emulator

- **AT-6** `[CORE]` ✅ emulator · *Given* a registered alarm and a locked screen · *When* the time comes, also after a reboot without opening the app · *Then* the full-screen alarm shows at the same absolute time

**US-6** As a user, I want departure and arrival recorded automatically, so that predictions improve without daily input.<br>
Status: ✅

- **AT-7** `[CORE]` ✅ emulator · *Given* tracking started at dismissal · *When* 2 fixes in a row are ≥ 150 m from home (or the user keeps moving, or 2 fixes in a row are more than 1 km from home even after subtracting their error, in which case no departure time is recorded), then the first valid fix (accuracy ≤ 50 m) lands within 100 m of the destination · *Then* arrival is confirmed at once with no waiting, departure and arrival are uploaded with the time the radius was entered, tracking stops, and the arrival stays on screen. Changed in 2.0 from "within 50 m for 2 min", which left users indoors stuck on "confirming arrival"
- **AT-8** ✅ *Given* an upload that was cut off · *When* it is resent with the same `client_uuid` · *Then* `{accepted: 0, duplicated: 1}`, no new row

**US-26** As a student with several events a day, I want only the first one to wake me unless I turn others on, so that later events don't wake me again.<br>
Status: ✅

- **AT-27** ✅ *Given* two events on the same day, both with computed alarms · *When* no switch has been touched, then the earlier one is switched off · *Then* only the earlier alarm is on and marked first; once it is off, the later one becomes first. The phone registers only alarms that are on
- **AT-33** ✅ *Given* events A and B on the same day, A switched off and B switched on by hand · *When* the user adds a later event C on that day · *Then* A, B and C go back to the automatic rule (A on as the first alarm, B and C off), switches on other days are kept, and a switch the user set on C itself is kept. Calendar import does not reset switches

#### Iteration 2: Distribution engine

**US-7** As a user, I want my preparation split into blocks with time ranges, so that I can pick only today's.<br>
Status: ✅

- **AT-9** ✅ *Given* prep is a single value · *When* declaring "shower 12–18 min" · *Then* prep sd = (18 − 12) / 4 = 1.5

**US-8** As a user, I want to uncheck "wash hair" and get a later alarm, so that I don't wake up for something I skip.<br>
Status: ✅

- **AT-10** `[CORE]` ✅ (N10 not met) · *Given* an event with shower, hair and clothes blocks · *When* unchecking hair · *Then* the alarm moves later by that block and its line disappears

**US-9** As a commuter, I want to choose among transit, walk, bicycle and car routes, so that I decide whether avoiding a transfer is worth 4 minutes.<br>
Status: ✅ grouped by mode (up to 4 car, 7 transit since 3.0, 1 walk, 1 bicycle), preselected from past choices (AT-43) or else the fastest; cycling routes show their share of bike roads (BE-14), and the walking route is always sent. 🚧 the server still asks Kakao for one car route (four car options planned), and times are not yet matched to the target arrival time or actual service hours

- **AT-11** ✅ *Given* route candidates for an event · *When* choosing "27 min, bus, 0 transfers" · *Then* the plan uses that route and 27 min; with no choice, the faster of transit and walking
- **AT-37** ✅ *Given* an origin and a destination · *When* opening ⑬ Route choice · *Then* candidates are listed per mode tab, the fastest one across all modes is already selected, each card shows a guide sentence built only from the route data (origin → destination, mode and distance, the roads taken by car or the lines taken by transit, minutes), transit cards carry "최단 시간 / 최소 비용 / 최소 환승" (fastest / cheapest / fewest transfers) badges, and every candidate opens its map preview: tapping a car, walking or cycling card, or "지도로 보기" (view on map) on a transit card
- **AT-42** ✅ (added in 3.0) *Given* a Kakao response with many transit routes · *When* opening ⑬'s transit tab · *Then* up to seven routes are listed: first the best on each axis (fastest, fewest transfers, least walking, subway only, bus only, mixed, cheapest), then routes whose first vehicle isn't shown yet, then routes with the most lines not shown yet. Routes 1.5× or 20 minutes slower than the fastest are left out, except the one with the fewest transfers. Routes that differ only by the bus taken are one card listing every bus ("34~36분" when their times differ), and a route the user chose keeps driving the alarm while Kakao still returns it
- **AT-43** ✅ (added in 3.0) *Given* events with routes the user chose · *When* opening ⑬ for a new event · *Then* the most recent choice to the same destination (within 100 m) is preselected with "지난번에 고른 경로" (the route chosen last time), or else the fastest route of the mode chosen most often in the last 10 choices with "자주 쓰는 수단" (the mode used most); with neither, the fastest route

**US-10** As a user, I want one tap per finished prep block, so that the app learns my pace.<br>
Status: ✅

- **AT-12** ✅ *Given* a morning session · *When* marking "shower" done · *Then* its duration and the slack at its start are uploaded

**US-11** As a user, I want tomorrow's alarm to fire even if the server or network is down, so that an outage can't make me late.<br>
Status: ✅

- **AT-13** `[CORE]` ✅ *Given* 3 registered alarms · *When* background sync can't reach the server · *Then* all 3 stay registered; only a retry is scheduled
- **AT-14** `[CORE]` ✅ *Given* an expired access token · *When* refresh fails with a 5xx or network error · *Then* the user stays signed in; only 400/401/403 sign out

**US-12** As a student, I want to import events from my device calendar, so that I don't type them twice.<br>
Status: ✅ from the calendars the user links on the phone (accounts synced to the phone, such as Google, included; Kakao's TalkCalendar never reaches the phone's calendar, and the screens say so); more sources and automatic re-sync are planned

- **AT-15** ✅ *Given* 5 device calendar events · *When* importing the same 2 twice · *Then* the second run reports `unchanged` and adds no rows
- **AT-40** ✅ *Given* a new user who has just set home and prep time · *When* ⑱ Calendar link opens · *Then* the phone's calendars are listed (calendars with sync turned off are left out), "N개 연동하고 시작하기" (link N and start) saves the choice, and "나중에" (later) skips; either way ⑱ isn't shown again. ⑯ switches change the same set, and calendar import lists only the linked calendars' events. Linking sends nothing to the server; only the events picked on import are sent (added in 2.1)

**US-27** As a user who doesn't want to read every chart, I want a few plain sentences about my week, so that I know at a glance whether I was on time and what to change.<br>
Status: 🚧 the server still writes it (an LLM when one is configured, otherwise a fixed template from the same numbers; added in 2.0), and on `back-iter4` it must be in polite 해요체 (AT-75). Since 4.0 the app no longer shows it: the Report tab was redrawn to Figma `546:1943`, which has no summary card (US-37), and ⑨ doesn't show it either

- **AT-35** 🚧 not shown in the app since 4.0 (server unchanged) · *Given* a week with arrivals · *When* opening ⑧ Weekly report · *Then* a "주간 요약" (weekly summary) card states the on-time rate against the target, the main cause of lateness, the change from last week and one suggestion, labeled "AI 요약 · 집계 수치만 사용함" (AI summary, aggregate numbers only) when an LLM wrote it. When the week is still running or has fewer than 3 arrivals, or the LLM has no key, times out, fails, uses a number that isn't in the week's figures, or the daily limit is reached, the same card shows the template sentence and the report still opens

**US-28** As a user who goes out and comes back, I want to set my home as an event's destination, so that the trip back home gets an alarm too.<br>
Status: ✅ (added in 2.0)

- **AT-36** ✅ *Given* an event whose origin is a searched place · *When* choosing "집" (home) as its destination and saving, then changing the home address in ⑯ · *Then* the event computes its travel to the current home, no copy of the home is stored as a place, and an origin within 50 m of home is rejected under that field

#### Iteration 3: Personalization and evaluation

**US-13** As a user, I want to see my probability of arriving on time, so that I judge the margin by a number.<br>
Status: 🚧 blank until travel variance is observed. Since 4.0 Home's next-alarm card and the Trip tab show a gray chip "정시 도착 확률 계산 전" (on-time probability not computed yet) instead of hiding the line; tapping it on Home opens help. Still no number is made up. An "i" next to a probability opens "정시 도착 확률이 뭐예요?" (what is the on-time probability?, AT-62)

- **AT-16** `[CORE]` ✅ *Given* an account with no observations · *When* opening the alarm screen · *Then* the probability is blank: Home hides the probability line, and ④ says "정시 도착 확률 · 아직 계산할 수 없음" (on-time probability can't be computed yet) with the reason and "이동 기록이 쌓이면 변동성이 생김" (variability appears as trip records accumulate); a 0–100 value appears only when prep and travel both have variance. Changed in 2.0: the screen no longer says "learning", which promised a number that waiting alone would not produce

**US-14** As a new user, I want a usable alarm on day one, so that I don't wait weeks for data.<br>
Status: ✅

- **AT-17** ✅ *Given* "shower 12–18" declared and 8 observations · *When* computing the alarm · *Then* observations weigh 8/(8+5) ≈ 0.62 and the declared range 0.38
- **AT-34** ✅ *Given* a route whose travel correction was built from 20 trips · *When* opening ④ · *Then* the travel line reads "카카오 추정 · 이동 기록 20회로 보정" (Kakao estimate, corrected by 20 trips), the count being the samples the estimator actually used; with no correction or a failed route lookup the count is 0 and the line reads "카카오 경로 추정" (Kakao route estimate)

**US-15** As a user deciding whether to trust the app, I want to see whether its promised on-time rate held, so that I know if I can sleep longer.<br>
Status: ✅ since 4.0 the Report tab (US-37) shows the week's verdict as "예상 · 실제" (expected · actual) bars, and the 90-day table per τ bucket of AT-18 is on ⑨; the weekday chart and plan-versus-actual tiles of AT-38 left the first screen

- **AT-18** `[CORE]` ✅ *Given* 90 days of events with arrivals · *When* opening the calibration report · *Then* each 0.05 τ bucket shows predicted vs. actual on-time rate, buckets under 3 samples are marked unreliable, and the verdict is calibrated / overconfident / conservative / insufficient
- **AT-38** 🚧 changed in 4.0: the Report tab keeps the on-time count, a dot per weekday and the late rows that open ⑨; arrivals above and below a line, the average plan-versus-actual gaps and the change from last week are no longer drawn (⑨ still has plan versus actual per morning) · *Given* a week with three arrivals, one of them late · *When* opening ⑧ · *Then* it shows the on-time count against the target, arrivals per weekday (early above the line, late below), the late days with their cause or "원인 측정 못 함" (cause not measured), the week's average plan-versus-actual gaps, and the change from last week; tapping a day or a late event opens ⑨ with that morning's plan against what was measured
- **AT-21** `[CORE]` ❌ no fixed-buffer baseline yet · *Given* the same events planned personally and with a fixed buffer · *When* both reach a comparable on-time rate · *Then* the personal plans leave significantly less total slack

**US-16** As a chronically late user, I want my lateness broken into causes (woke late, prep ran over, left late), so that I know what to change.<br>
Status: 🚧 since 3.0 the weekly report has a `wake` block from the alarm log (alarms rung, snoozes, median minutes to wake, per weekday). The app drew it on ⑧ and ⑨ from `2da5146` (11-06); since the Report tab redraw (4.0) only ⑨ shows that day's "기상" (wake) card. "Woke late" isn't a cause yet

- **AT-19** ✅ *Given* a late event with a departure but no block observations · *When* opening the weekly report · *Then* `depart_late` is filled, `prep_over` is null (not 0), and the cause is picked only among measured terms
- **AT-25** ✅ emulator (4.0) · *Given* a ringing alarm · *When* the user dismisses it · *Then* a `wake` observation with the dismissal time is queued and uploaded. Since 2.0 the phone queues and uploads ring, snooze, dismiss and auto-silence events with their times (`POST alarm-logs/batch`); since 3.0 the weekly report reads them into its `wake` block, and ⑨ shows them (rings, snoozes and dismissals seen on the emulator on 11-06)

**US-17** As a student, I want the fastest route from where I am and a warning when I fall behind, so that I still make the attendance call.<br>
Status: 🚧 since 3.0 a warning with a faster route when the user would be late, in transit and before leaving, plus the route's stops and the cause of lateness on ④; the morning prep warning (AT-20) isn't built

- **AT-20** ❌ *Given* a morning session in progress · *When* a block finishes later than planned · *Then* the on-time probability is recomputed from the remaining blocks and a warning appears past a threshold
- **AT-54** ✅ emulator (added in 3.0) · *Given* a trip in progress · *When* the current route would arrive after the event start and another route arrives earlier · *Then* one heads-up notification per route ("지금 경로로는 N분 늦어요", N minutes late on this route) with [바꾸기] (switch) and [무시] (ignore), and a banner under the trip card; switching changes only this trip (`POST events/{id}/reroute`), not the event's route or alarm. No alert when the user isn't late
- **AT-55** 🚧 unit tests only; not seen on a screen yet (added in 3.0) · *Given* an event whose alarm hasn't rung · *When* the server's alternative is at least 5 minutes faster · *Then* Home and ④ offer "…으로 가면 N분 빨라요" (N minutes faster via …) with [이 경로로 바꾸기]; after dismissal, the app checks once at dismissal and once 10 minutes before the planned departure whether leaving now is late, and warns with a faster route if there is one. Since `b067d14` (merged 11-07) both checks send the server's pre-departure flag (`context: pre_departure`); the check at dismissal was seen on the emulator on 11-07, the one 10 minutes before leaving only in unit tests

**US-18** As a student, I want a few wake-up options with their on-time probability (7:20 97% / 7:40 90%), so that I choose the trade-off instead of guessing.<br>
Status: ✅ since 2.0; the probability on each option still needs a spread in both prep and travel (US-13). Since 4.0 the three options live in the "알람 시각 바꾸기" (change alarm time) sheet that replaced ⑤ (AT-64): they are named "여유 있게 · 보통 · 빠듯하게" (relaxed · normal · tight) instead of "안전 · 보통 · 도박", the button reads "오전 7:50으로 맞추기" (set to 7:50 AM), and the distribution chart is gone (the distribution still feeds the wheel's probability)

- **AT-28** ✅ *Given* an event whose total duration has a spread (for example, prep blocks with a min–max range) · *When* opening ⑤ Risk choice · *Then* "안전 / 보통 / 도박" (safe τ 0.97 / normal 0.90 / gamble 0.65) each show a wake-up time, and an on-time probability when prep and travel both have a spread; a chart shows the modeled total duration with its median and 90th percentile. Choosing one and tapping "…로 계속하기" (continue with …) saves it as that event's τ, recomputes the alarm, re-registers it on the phone, and keeps it after reopening. A τ outside the three (an exam's 0.99) stays until the user picks one. Without a spread, ⑤ says why there are no options

**US-19** As a user who dislikes forms, I want to type "presentation at 9 tomorrow", so that one line creates the event.<br>
Status: ❌

- **AT-29** ❌ *Given* the line "presentation at 9 tomorrow" · *When* submitting it · *Then* a draft event titled "presentation" at 09:00 tomorrow with the presentation type is shown for confirmation before saving; when the parser is unsure (confidence < 0.7) the user confirms each field, and a place can only come from Kakao search results

**US-29** As a student with a weekly timetable, I want to add a class once and have it repeat, so that I don't add the same event every week.<br>
Status: ✅ weekly, chosen by weekday on ⑫ (added in 2.0, built in 2.1). 🚧 changing or ending the series from one occurrence on ("이후 일정 모두", all following) is US-41: the app's sheet is ready and the server has it since 0.21.0 (deployed 11-16); the two have not been checked together yet

- **AT-39** ✅ (in the app an occurrence can be deleted but not moved, AT-26) · *Given* a class repeating every Monday and Wednesday · *When* saving it · *Then* occurrences for the next 7 days are created, each with its own alarm and switch, and skipping or moving one occurrence leaves the others unchanged; a deleted occurrence doesn't come back when the list is reloaded

**US-30** As a user who is late more often than the app promised, I want the safety buffer to adjust itself, so that the margin fits how I actually travel.<br>
Status: ✅ in the nightly training; ④ labels a learned buffer "지각 기록으로 조정됨" (adjusted from lateness) and the weekly report gives the reason (added in 3.0)

- **AT-44** ✅ *Given* at least 3 mornings decided since the last adjustment (the latest 10 are used) · *When* the nightly training runs · *Then* the buffer grows by the median minutes late (1–5) when the user was late at least twice and at least once more than the plans promised (Σ(1 − on-time probability)), shrinks by 2 minutes when no morning was late and every arrival came before the planned arrival, and stays otherwise. It starts at 5 (10 before 11/02) and stays within 4–15 minutes, each change is stored with its reason, and the next 7 days of alarms are recomputed without a route lookup

**US-31** As a user who forgets to tap prep blocks, I want my prep time learned from when I dismiss the alarm and leave home, so that the alarm adapts without extra taps.<br>
Status: ✅ (added in 3.0)

- **AT-45** ✅ *Given* mornings at home where the alarm was dismissed and a GPS departure followed · *When* computing the next alarm · *Then* the estimate from blocks or the onboarding value is the prior, and dismissal-to-departure times pull it with weight n / (n + 3) (the latest 30 mornings), counting only mornings within 0.5–1.5× of the prep time the user set. Block taps below 0.5× the block's minimum or above 1.5× its maximum, or later than that event's departure, are left out; the app also closes the morning record once a departure is detected

**US-32** As a user whose arrival GPS missed (indoors, for example), I want to mark my arrival myself, so that the morning still counts.<br>
Status: ✅ "도착했어요" (I've arrived) on the trip card and the tracking notification (asked for on 10/22 and 10/26; added in 3.0); 🚧 no server job closes trips left open (AT-48)

- **AT-46** ✅ unit; the notification button not yet on a physical phone · *Given* a trip with no GPS arrival · *When* the user taps "도착했어요" · *Then* a `manual` arrival is uploaded, with the last location when there is one, and the arrival shows at once; the weekly report scores the morning with it, and travel learning doesn't use it. A GPS arrival for the same event wins, and a tap more than 1 hour after the event start or more than 5 minutes ahead of the server's clock is not used
- **AT-47** ✅ unit · *Given* a departure or an arrival already detected automatically · *When* the trip screen is shown · *Then* "도착했어요" disappears once there is an arrival, and the morning record (with its "기록 끝내기", finish recording) closes once there is a departure
- **AT-48** 🚧 *Given* a trip left open (the user never left, or GPS never confirmed the arrival) · *When* the app restarts or the tracking service is restarted · *Then* a saved arrival is restored and checked against the server, a saved trip state older than 6 hours or for another event is dropped, and an arrival older than 3 days is dropped. A daily server job that closes open records (N51) isn't built

**US-33** As a student whose class is cancelled, I want to mark the event as not attended, so that the morning doesn't count as late or skew learning.<br>
Status: ✅ (added in 3.0)

- **AT-49** ✅ unit; the button seen on the emulator · *Given* an event marked not attended ("오늘 안 가요" on the morning screen, "안 감으로 표시" on ④ and Home) · *When* its day comes · *Then* its alarm doesn't ring and the next event that day becomes the first alarm; the event is dimmed with "되돌리기" (undo) and left out of the weekly report (counted in `skipped_count`), calibration, buffer adjustment and learning. Undoing restores it with the same plan and no route lookup

**US-34** As a user who sleeps somewhere other than home, I want the prep time included when I leave from there, so that the alarm still leaves time to get ready.<br>
Status: ✅ (added in 3.0)

- **AT-50** ✅ unit · *Given* an event with an origin other than home · *When* "여기서 자고 출발해요 (준비 시간 포함)" (I'm sleeping here and leaving from here, include prep) is switched on · *Then* the alarm moves earlier by the prep time and the departure time stays, without a route lookup. Off keeps the rule from before (prep only when leaving from home)

**US-35** As a user who sometimes stays at another home (my parents', for example), I want to keep more than one home, so that alarms on those days start from the right place.<br>
Status: ✅ (added in 3.0) since `e024b4d` (merged 11-07) the app uploads the phone's list once (`saved-places/bulk`) and then adds, deletes and changes the default through the server, sending `origin_place_id` when an event leaves from a saved home. 🚧 the name checks of AT-72 are on `back-iter4` only

- **AT-51** ✅ emulator (4.0; an older build installed over, `bulk` 200 and `origin_place_id` seen) · *Given* other homes saved in settings ("+ 다른 집 추가", add another home) · *When* choosing one as an event's origin · *Then* it is offered at the top of the origin search and the prep time is included. On the server a saved home (up to 5, each more than 50 m from the others and the default home) counts as leaving from home for prep and its learning (`origin_place_id`); the app's list was only on the phone until it synced (it syncs since 4.0)

**User-made event types** (BE-21, from Iteration 2's backlog)

- **AT-56** ✅ emulator (added in 3.0; app side `bdc392e`, merged 11-07) · *Given* the type list on ⑫ · *When* the user adds "스터디" (study group) · *Then* the server keeps it for that user only (1–20 characters, up to 20 types, same name returns the existing one) and it can be chosen like the built-in six; without its own τ it uses the profile's default. In the app "+ 추가" (add) opens a name dialog and selects the new type; a type without its own τ shows "프로필 기본" (profile default). Renaming and deleting are AT-71

#### Iteration 4: Group rooms and hardening

Group rooms were planned for this iteration. Iteration 4 went to the heuristic-evaluation fixes
and the UAT instead (the 11-09 meeting started the iteration from the HE feedback), so US-20 and
US-21 are deferred to the backlog; they are kept here with their tests. The stories from US-36 on were added in 4.0 for
what Iteration 4 built or contracted. The HE item each one answers (H2-1 … H2-11, from Figma
section "피드백 적용" `535:9`) or the team request (A1 … A5, R1) is given in brackets.

**US-20** As a friend in a group, I want each member to get their own alarm from one appointment, so that people farther away wake earlier.<br>
Status: ❌ deferred in 4.0 (Iteration 4 went to hardening and the heuristic-evaluation fixes)

- **AT-22** ❌ *Given* a 4-member room with a 0.9 group target · *When* fetching the room · *Then* each member's τ becomes 0.9^(1/4) ≈ 0.974 and their alarm is recomputed from their own origin

**US-21** As a group member, I want to know who should wake earlier, so that we don't all lose sleep.<br>
Status: ❌ deferred in 4.0, with US-20

- **AT-23** ❌ *Given* members with different on-time probabilities · *When* the group target isn't met · *Then* τ rises for the one member that costs the group the least total sleep

**US-22** As a phone user, I want to know which settings could silence my alarm, so that power saving doesn't make me late.<br>
Status: 🚧 since 4.0 Me › "알림·권한" (notifications and permissions) checks three settings each time it is shown; the battery-optimization exemption isn't checked yet

- **AT-30** 🚧 4.0: notifications, "잠금 화면 알람" (lock-screen alarm, Android 14's full-screen permission) and precise location are listed with their state and a [켜기] (turn on) button that opens that setting, and the Me tab row turns orange naming what is off ("잠금 화면 알람이 꺼져 있어요", lock-screen alarm is off); the battery-optimization exemption is not listed · *Given* notifications, full-screen alarms or the battery-optimization exemption are not allowed · *When* opening ⑯ Settings · *Then* each setting that could silence the alarm is listed with its state and a shortcut to fix it

**US-23** As a user, I want the alarm to fire every day for a week on my own phone, so that one miss doesn't end my trust.<br>
Status: ❌ not run in Iteration 4 as of 11-16

- **AT-24** `[CORE]` ❌ *Given* the app on a physical Galaxy phone · *When* 7 mornings in a row, covering locked screen, power saving, reboot and network loss · *Then* it fires every morning within 5 s

**US-36** As a user opening the app, I want the next alarm and today's events at a glance, with the rest one tab away, so that I don't search one long screen. [H2-2, severity 3]<br>
Status: ✅ in the app (`main` `47ee685`, Figma `540:123`, `545:1080`); 🚧 the Trip tab doesn't draw the in-transit progress yet. On-device checks of the tabs are not recorded

- **AT-57** ✅ unit (`NavStateTest`, `HomeLabels` tests) · *Given* a signed-in account with events today and tomorrow · *When* the app opens · *Then* a bottom bar shows four tabs "홈 · 이동 · 리포트 · 내 정보" (Home · Trip · Report · Me), and each tab keeps its own back stack when switching. Home shows the date ("9월 17일 목요일"), one large next-alarm card ("다음 알람 · 오늘", the alarm time, "1시간 28분 뒤 · 9:00 일정" (in 1 h 28 min · 9:00 event), place · title, and an on-time chip or the gray "정시 도착 확률 계산 전"), then "오늘" and "내일" groups whose rows show start time, title, place and the alarm time with its switch ("꺼짐" off, "안 감" not going, "알람 없음" no alarm), and a floating "+ 일정 추가" (add event). Tapping the card or a row → ④. The weekly-report, calendar and routine cards left Home for the Report and Me tabs. The full-screen alarm and sign-in stay outside the tabs
- **AT-58** 🚧 before departure ✅ unit (`TripTabLogic` tests); in transit it links to ④ · *Given* the nearest upcoming event with a route · *When* opening "이동" · *Then* a card shows the departure time large, "1시간 56분 뒤 · 8:50 도착 예정" (arrives 8:50) and the probability chip, and "가는 길" (the way there) lists departure, each boarding and alighting with its line and minutes, and arrival, with [지도로 보기] (view on map) and [경로 바꾸기] (change route). With nothing left today: "오늘은 더 갈 곳이 없어요" (nowhere else to go today) with [내일 가는 길 보기]; with no routed event: "가는 길을 정한 일정이 없어요"; with no events: "다가오는 일정이 없어요" with [일정 추가]. While moving, an "이동 중" (on the way) card opens ④'s trip progress. Stop times are departure time plus leg minutes until the server sends timed stops (BE-11). Not on `main`: drawing the way there from a saved copy when offline

**US-37** As a user checking whether the app kept its word, I want this week's result first and in plain words, so that I see at once whether I can trust it. [H2-2]<br>
Status: ✅ in the app (Figma `546:1943`, `609:2119`); the old cards left the tab (AT-35, AT-38)

- **AT-59** ✅ unit (`ReportTabLogicTest`, `ReportTabMappingTest`) · *Given* a week (Monday–Sunday) with 5 arrivals, 4 on time · *When* opening "리포트" · *Then* the tab opens on the week that contains today (`week=<today>`), with ‹ for earlier weeks and › off on this week. The first card reads "이번 주 5번 중 4번 제시간에 도착했어요" (4 of 5 on time this week) with a dot per weekday (green on time, red late, gray unrecorded) and one row per late event ("화요일 6분 늦었어요", 6 min late on Tuesday) that opens ⑨. "정시 도착 확률" shows the expected (mean promised probability) and actual on-time rate as two bars with a verdict ("거의 맞았어요", about right; "조금 낙관적이었어요", a bit optimistic; "필요보다 일찍 깨웠어요", woke you earlier than needed); with too few samples it shows "기록이 아직 적어요" (too few records yet) and how many more trips are needed, and no bars. "준비 시간" compares planned and measured prep. Every number comes from the server's structured fields, never from the LLM sentence. Events without an arrival and events marked not attended are left out and said so under the card
- **AT-60** ✅ unit (`WeeklyReportReminderLogic` tests); not seen on a device · *Given* notifications allowed and Me › 알림·권한 › "주간 리포트 알림" (weekly report notification) on (the default) · *When* Sunday 12:00 device time comes · *Then* a heads-up notification "이번 주 리포트가 나왔어요" (this week's report is ready) says "5번 중 4번 제시간에 도착했어요 · 눌러서 자세히 보기", or that there is no arrival yet, and tapping it opens the Report tab on that week. Nothing is sent for a week with no past event or when signed out; if the phone couldn't post it by 18:00 the week is skipped; it is set again after a reboot or a time-zone change. No server push: the app schedules it

**US-38** As a new user, I want a short guide and a help page, so that I understand how the alarm is set without asking anyone. [H2-4]<br>
Status: ✅ in the app; 🚧 "seen" is kept on the account only with the `back-iter4` server

- **AT-61** 🚧 app ✅ unit (`FirstRunGuideTest`, `GuideSeenRulesTest`); the account field server only · *Given* a new account that has just gone through ⑭, ⑮ and ⑱ · *When* it reaches Home · *Then* three intro pages show once ("도착 시각만 알려 주세요" tell us only when you need to arrive, "알람 시각은 직접 바꿀 수 있어요" you can change the alarm time, "쓸수록 나에게 맞춰져요" it fits you better the more you use it), with [건너뛰기] (skip) on every page; then a coachmark dims Home except the next-alarm card, "+ 일정 추가" and the Trip tab, and closes on any tap or [알겠어요] (got it). Closing either is stored on the account (`PATCH profile` `intro_seen_at`, `coachmark_seen_at`), so another phone signed in to the same account doesn't show it again; a server without these fields (0.20.0) falls back to the phone's record. Me › "처음 안내 다시 보기" (see the intro again) replays both
- **AT-62** ✅ unit (`HelpFaqTest`) · *Given* Me › "도움말" (help) or the ? on Home, Trip or Report · *When* it opens · *Then* eight questions are listed, the first expanded ("알람 시각은 어떻게 정해지나요?", how is the alarm time set?), one open at a time, with a search over questions and answers. The "i" next to a probability (④, Home's chip) opens "정시 도착 확률이 뭐예요?": ten circles and "같은 아침이 10번 온다면 9번은 오전 9:00 전에 도착한다는 뜻이에요" (out of 10 such mornings, 9 arrive before 9:00), rounding down (97% → 9), with [알람 시각 바꾸기] → the alarm time sheet. With no probability the help answer opens instead

**US-39** As a user with a problem, I want to write to the team from inside the app, so that I get an answer by email. [H2-4]<br>
Status: 🚧 the app's sheet is built; the endpoint is server only (0.21.0)

- **AT-63** 🚧 app ✅ unit (`InquiryTest`); server only · *Given* help › [문의하기] (contact us), with the sign-in email filled in as the reply address · *When* the user writes 10–1000 characters and taps [보내기] (send) · *Then* the server stores it with the app version and device (`POST support/inquiries`, 201), mails the team inbox after the commit (a failed mail still answers 201), and the app says "문의를 보냈어요. 답은 이메일로 보내 드릴게요" (sent; we'll answer by email). Too short, too long or a malformed email shows the reason under that field and keeps [보내기] off; the 6th inquiry in an hour → 429 and "문의를 너무 자주 보냈어요…"; on a server without the endpoint (0.20.0) → "아직 앱에서 문의를 받을 수 없어요. 적은 내용은 그대로 두었어요" (not available yet; your text is kept). The server rejects reply emails over 254 characters, which the app doesn't check yet

**US-40** As a user who disagrees with the computed alarm, I want to change it or approve it myself, so that the app proposes and I decide. [H2-3, severity 3]<br>
Status: 🚧 the sheet's three choices work in the app; a time picked on the wheel, confirmation and change proposals are server only (0.21.0) and not connected in the app

- **AT-64** ✅ unit (`AlarmTimeChoiceTest`, `ProbabilityRuleTest`) for the three choices; 🚧 a free time · *Given* an event with a computed alarm · *When* the user taps [시각 바꾸기] (change time) on Home or "지각 위험 바꾸기" on ④ · *Then* the sheet "알람 시각 바꾸기" shows "빠르게 고르기" (quick pick): "여유 있게 · 보통 · 빠듯하게" with each wake-up time and probability and "· 추천" (recommended) on one, and below them a wheel in 5-minute steps. A result line gives the picked time's probability (read from the same distribution the server used) and its difference from the recommended alarm; under 70% it turns red with "지각할 수 있어요" (you may be late). Picking a choice's time and "오전 7:50으로 맞추기" saves its τ, recomputes and re-registers the alarm, and shows "오전 7:50 알람으로 바꿨어요". A wheel time that matches no choice can't be saved yet: "직접 정한 시각으로 맞추는 기능은 준비 중이에요. 위 세 칸 중 하나를 골라 주세요" (setting your own time is coming; pick one of the three)
- **AT-65** 🚧 server only · *Given* a computed alarm · *When* the user saves 8:10 (`PUT events/{id}/alarm/time`) · *Then* the event's `effective_alarm_at` is 8:10 with `alarm_source: user` and that time's probability, recomputes keep 8:10 and refresh only its probability, and the phone registers `effective_alarm_at` (the recommended `alarm_at` is shown as "추천"). A time in the past, later than 5 minutes before the start or earlier than 24 hours before it → 400 with the reason; picking the recommended minute stores nothing extra; "추천 시각으로 되돌리기" (back to the recommended time, `DELETE …/alarm/time`) returns to the recommended alarm. Changing the start time drops the picked time
- **AT-66** 🚧 server only · *Given* a new or recomputed alarm · *When* it is shown · *Then* it is "확인 전" (not confirmed) until the user taps [이 시각으로 알람 맞추기] (set the alarm to this time, `POST …/alarm/confirm`); any change of the time to ring, even by a minute, makes it unconfirmed again; an unconfirmed alarm still rings at `effective_alarm_at`; a confirm sent with a time that has meanwhile changed → 409 `alarm_changed` and the app reloads
- **AT-67** 🚧 server only · *Given* a confirmed alarm · *When* a route refresh or the nightly learning moves the recommended alarm by more than 5 minutes, or, on any recompute, the user's own time falls below a 70% on-time probability while the recommended time is more than 5 minutes earlier · *Then* the time to ring stays and the event carries a proposal ("이동 시간이 12분 늘었어요", travel grew by 12 min) with the probabilities of keeping and changing and `answer_by` = the earlier of the two times − 10 minutes; [앞당기기 · 바꾸기] (accept) or [그대로 두기] (keep) answers it, and the same proposal isn't asked again. Without an answer by `answer_by`, the earlier (safer) time wins. For a recommended alarm, recomputes the user caused (editing the event) change it at once instead of asking; the check on an own time runs on every recompute

**US-41** As a student whose timetable changes mid-term, I want to change or end a repeating event from one occurrence on, so that I don't edit every week. [A2]<br>
Status: 🚧 the app's sheet is built and turns itself on when `/api/health` reports 0.21.0 or later; the server is on `back-iter4`

- **AT-68** 🚧 app ✅ unit; server only · *Given* a class repeating Monday and Wednesday, and a server at 0.21.0 · *When* the user saves an edit of one occurrence · *Then* a sheet "반복 일정을 수정해요" (editing a repeating event) offers "이 일정만 저장" (save this event only) and "이후 일정 모두 저장" (save all following); changing the weekdays leaves only "이후 일정 모두" with the reason. "이후 일정 모두" ends the old rule the day before (`until`) and starts a new rule from this occurrence with the values on screen and the new weekdays, and later occurrences lose their picked alarm time and confirmation. Deleting offers "이 일정만 삭제 / 이후 일정 모두 삭제". On a server below 0.21.0 the sheet doesn't appear, the weekday chips are hidden on the edit screen, and its note reads "반복 일정의 이 회차만 바뀜. 요일은 고칠 수 없음" (only this occurrence changes; weekdays can't be changed)

**US-42** As an account owner, I want sign-in blocked after repeated wrong passwords, so that someone guessing my password can't get in. [A3]<br>
Status: 🚧 server only (0.21.0); the app shows the server's message but no countdown or remaining tries yet

- **AT-69** 🚧 server only · *Given* an email account · *When* a wrong password is sent 5 times in a row · *Then* each of the first four 401s carries `remaining_attempts` (4 → 1) and "이메일 또는 비밀번호가 맞지 않아요.", the 5th and every try for 15 minutes, even with the right password, get 423 `account_locked` with `locked_until` and `Retry-After`, and finishing a password reset lifts the lock. An unknown email is counted and answered the same, so the lock doesn't reveal which emails exist. More than 60 sign-in requests per hour from one IP → 429, separately from the lock

**US-43** As a user whose records no longer fit (after testing, or a move), I want to clear what the app has learned, so that my alarms start fresh. [R1]<br>
Status: 🚧 the app's dialog is built; the endpoint is server only (0.21.0)

- **AT-70** 🚧 app ✅ unit (`LearningResetTest`); server only · *Given* Me › 계정 › "기록 초기화" (reset records) · *When* the user confirms "모두 지우기" (erase all) in a dialog that says what goes ("출발 · 도착 기록, 아침 기록과 거기서 맞춰진 준비 · 이동 시간"), what stays (events, homes, prep time, routine, account) and "지운 기록은 되돌릴 수 없어요" · *Then* the server deletes that user's trips, alarm logs, reroutes, block records, buffer adjustments, weekly summaries, personal model rows and walking speed in one transaction, recomputes the upcoming alarms from the defaults, and ignores later uploads recorded before the reset; the app reloads Home and says "기록을 모두 지웠어요…". A failed recompute rolls the deletion back; more than 5 resets an hour → 429. On a server without the endpoint (0.20.0): "아직 서버에서 지원하지 않아요. 기록은 그대로예요" (not supported yet; nothing was erased)

**US-44** As a user with my own event types, I want to rename or delete them, so that the type list stays tidy. [A1]<br>
Status: ✅ in the app (`4ae1b27`), unit tests only

- **AT-71** ✅ unit (`EventRepositoryTest`, `TagOptionsTest`, `TagEditErrorTest`) · *Given* a type the user made · *When* the user edits it from the type list on ⑫ · *Then* a new name is saved (`PATCH events/tags/{key}`) and a name already used shows "같은 이름의 종류가 이미 있어요" (a type with this name exists); deleting asks first and then removes it (`DELETE`; a 404 counts as done); if the deleted type was picked on the form it falls back to "선택 안 함" (none), and Home is reloaded. The built-in six can't be edited. A separate management screen under the Me tab is not built

**US-45** As a user with more than one home, I want a home's name to be clearly its own, so that I don't confuse "집" with another place. [H2-9]<br>
Status: 🚧 server only (0.21.0); the app still shows the server's reason under the form instead of under the name field

- **AT-72** 🚧 server only · *Given* saved homes "본가" (parents' home) and the default home · *When* adding or renaming another home as "집", "본가" or " 본가 " (compared after NFKC, dropping invisible format characters, trimming, collapsing spaces and ignoring case) · *Then* 409 `saved_place_label_duplicate` with "같은 이름의 집이 이미 있어요. 다른 이름을 써 주세요." ("'집'은 기본 집 이름이라 쓸 수 없어요…" for "집"); an empty name → 400. The first upload of a phone's list (`bulk`) never fails on a name: it saves "본가 2" and reports it in `renamed`

**US-46** As a user setting a time, I want to scroll a wheel instead of dragging a clock dial, so that I don't set the wrong time by accident. [H2-5]<br>
Status: ✅ in the app (Figma `545:670`, `546:2098`, `547:1718`); the clock dials are removed

- **AT-73** ✅ unit (`DurationWheelTest`, `PrepValueRulesTest`) and device (`PrepTimeScreenTest`) · *Given* ⑫'s start time or ⑮'s prep time · *When* the user opens the picker · *Then* the start time is a wheel sheet with separate AM/PM, hour (1–12, wrapping) and minute columns in 1-minute steps, the picked value shown large on top; [취소] (cancel) or a tap outside changes nothing and only [확인] (OK) applies. ⑮ asks "일어나서 집을 나서기까지 얼마나 걸리나요?" (how long from waking to leaving?) with no value filled in ("—"), −/+ 5 minutes, quick chips and a tap on the value for an hours-and-minutes wheel limited to 5 min – 4 h; −/+ turn off at the ends and [저장하고 시작하기] needs a value. The alarm time sheet's wheel (AT-64) moves in 5-minute steps

**US-47** As a user who isn't a developer, I want the app to speak plainly and to say what to fix, so that I understand what it is doing. [H2-1, H2-11]<br>
Status: 🚧 the new screens of 4.0 are written in polite 해요체 and the server's texts are on `back-iter4`; older screens still have developer-style lines (see N56)

- **AT-74** 🚧 unit (`NicknameRuleTest`, `SignupContractTest`) pass; the device test `SignupScreenTest` fails its last case: after the nickname is edited, the server's reason stays under the field (Testing, Iteration 4, section 4.2) · *Given* ② Sign up · *When* the user types a nickname · *Then* the field shows "다른 사람에게 보이는 이름이에요 · 20자까지" (shown to others, up to 20 characters) and a counter that turns red over 20 at once; an empty nickname shows "닉네임을 입력해 주세요" once the field is left; "가입하고 시작하기" stays off until it is 1–20 characters (counted like the server, trimmed, an emoji as one). A nickname refused by the server shows its reason under the field and in a red card above the button, and editing the nickname clears it
- **AT-75** 🚧 server only · *Given* the server at 0.21.0 · *When* the app shows the weekly summary, a buffer change reason, an alarm plan's status label, the risk-option message or a generic error · *Then* the sentence is in 해요체 ("~요"), and an LLM summary that isn't is discarded for the template. The app shows these texts as sent, so they change without an app update

**US-48** As a user who goes to the same places, I want my recent and most-used routes, so that a new event takes a few taps. [team request, 11-09]<br>
Status: 🚧 server only (0.21.0); no screen yet (the button's place, the count and the 90-day window are open)

- **AT-76** 🚧 server only · *Given* trips over the last 90 days to the same destination from the same origin on the same route · *When* the app asks `GET routes/history?sort=recent|frequent&limit=5` · *Then* each origin–destination–route appears once with its route summary, minutes, trip count and last trip, sorted by the last trip or by count. A trip is an event whose start has passed and that isn't marked not attended (an arrival record isn't needed); its route is the one actually taken (the last switch while moving, if any). `route_key` can be sent as is to create an event, and Kakao is not called

#### Iteration 5: Release and beta

**US-24** As the team, we want on-time rate and sleep change from real use, so that our claim rests on data.<br>
Status: ❌

- **AT-31** ❌ *Given* a week of beta use · *When* the team runs the weekly aggregation · *Then* on-time rate, sleep-duration change and snooze count are reported per user and week, and the logs contain no coordinates, tokens or keys

**US-25** As a beta tester, I want to use this as my real alarm for a week, so that I can judge whether to trust it.<br>
Status: ❌

- **AT-32** ❌ *Given* the signed release APK and its install guide · *When* a tester installs it on their own phone without developer tools · *Then* they can sign up, set home and get their first alarm without help

---

## 6. Non-functional Requirements

Grouped by quality attribute. IDs come from the full specification, so some numbers are
skipped; new items take the next free number (N60 onward). N54 to N59 were added in 4.0. Some acceptance tests double as
checks: AT-24 (N1, N2), AT-13 (N3), AT-14 (N4), AT-8 (N7), AT-16 (N16), AT-35 (N49).

### 6.1 Performance

| ID | Requirement | Status |
| --- | --- | --- |
| N11 | Battery use ≤ 3% per day | not measured; fixes every 30 s before departure, every 10 s in transit |
| N40 | While moving, the route on the map is at most one minute old | ✅ refreshed every minute |

### 6.2 Response Latency

| ID | Requirement | Status |
| --- | --- | --- |
| N8 | Alarm computation p95 < 300 ms on a route cache hit | not measured; no route cache yet |
| N9 | Route lookup < 50 ms on a cache hit, < 2 s on a miss | not measured |
| N10 | Block toggle updates the alarm within 100 ms (perceived) | ❌ server round trip plus a Kakao call |

### 6.3 Scalability

| ID | Requirement | Status |
| --- | --- | --- |
| N12 | ≤ 900 Kakao calls per day per API (free quota 1,000) | 🚧 hard cap for static maps only; other calls are limited per user (N24) |
| N24 | Per-user request limits: routes 120/h, static maps 120/h, live route 80/h, observation uploads 600/h, LLM summaries 30/day; per IP: password check 600/min, sign-up 10/h (successful or not) | ✅ |
| N46 | At most 100 LLM summary calls per day across the server (configurable), counted in the database so a sleeping or redeployed server doesn't reset the count. Over the limit, the template is used and the report still opens | ✅ |
| N41 | Kakao calls per user stay bounded as users grow: listing events never triggers a computation, except the first plan of a weekly occurrence that has just entered the 7-day window; background route refresh covers at most 2 events per 15 min, only within 3 h of their alarm; the live route is fetched at most once a minute | ✅ |
| N42 | The static-map daily budget is counted exactly across server workers and survives redeploys | ❌ file counter per instance, reset on redeploy; needs a shared cache (e.g., Redis) or a paid plan |
| N55 | Limits added in 4.0: sign-in 60 requests per hour per IP (apart from the lock of N54), inquiries 5 per hour per user, learning resets 5 per hour per user; over the limit → 429 with a Korean message, and requests that fail validation count too | 🚧 server only (0.21.0) |

### 6.4 Reliability

| ID | Requirement | Status |
| --- | --- | --- |
| N1 | No missed alarms in 30 days | ❌ unverified, needs AT-24 |
| N2 | Fires within 5 s of the set time | ❌ unverified |
| N3 | Registered alarms survive a server outage | ✅ AT-13 |
| N4 | A network outage never signs the user out | ✅ AT-14 |
| N5 | Alarms re-register after reboot, app update and clock change | ✅ emulator |
| N6 | A failed upload loses nothing: records stay on disk and are retried (up to 5 times, then on the next run) | ✅ |
| N7 | Resent uploads add no rows | ✅ AT-8 |
| N50 | A failed route lookup during a recompute (the 15-minute refresh or "다시 계산") keeps the last good alarm instead of clearing it; only a change to the event's inputs clears a plan | ✅ (added in 2.1) |
| N51 | Trips left open (no departure, or no arrival after a GPS error) are closed by a daily job instead of staying open | 🚧 the app drops stale trip state (AT-48); no server job yet |

### 6.5 Security and Privacy

| ID | Requirement | Status |
| --- | --- | --- |
| N19 | No movement traces: only the fix that decided a departure or arrival is stored | ✅ |
| N20 | No API keys in the app; the server proxies Kakao and real-time APIs | ✅ |
| N21 | Another user's data returns 404, not 403 | ✅ AT-2 |
| N22 | Passwords never appear in logs (masked in the app's HTTP log); since 3.0 tokens are masked in the debug HTTP log too | ✅ |
| N43 | Passwords have 8+ characters with letters and digits and aren't a common password, checked on the server; terms consent is stored with its time | ✅ AT-1 |
| N44 | Sessions use short-lived access tokens (30 min) renewed by a refresh token (14 days) | ✅ |
| N23 | Tokens are stored encrypted on the phone | ✅ since 3.0: AES-256/GCM with a key in the Android Keystore; old plain tokens are moved on first read, and a failure asks the user to sign in again instead of crashing |
| N52 | Logging out revokes the refresh token on the server (`POST auth/logout`; `POST auth/me/logout-all` for every device). Refresh tokens rotate once the app saves the new one | ✅ (added in 3.0) the app calls both and saves a rotated refresh token; 🚧 rotation (`JWT_ROTATE_REFRESH_TOKENS`) stays off on the server until this app version is installed everywhere |
| N25 | Switching accounts never shows the previous user's local data | ✅ owner-stamped stores, audit tests |
| N26 | Test and QA data never mixes into learning | 🚧 emulator verification data is cleaned up, but shared-server QA accounts (`qa-ui-…`) stay and training doesn't exclude them yet |
| N47 | The LLM receives only the week's aggregate numbers from a fixed set of keys: no titles, places, addresses, coordinates, dates, emails or nicknames. Its key stays on the server | ✅ |
| N48 | Request logs drop passwords, tokens and coordinates (point lists keep only their count) and are kept 30 days; LLM call records 90 days. The server purges older rows once a day on its own, and `manage.py purge_logs` does it by hand | ✅ |
| N54 | Email sign-in locks for 15 minutes after 5 wrong passwords in a row, counted per normalized email in the database (not a cache, so a restart doesn't lift it) and the same way for unknown emails; a locked account is refused even with the right password, a finished password reset or a successful sign-in clears the count, and the count starts over when the last attempt is at least 15 minutes old (AT-69) | 🚧 server only (0.21.0); the app shows the server's message but no countdown |
| N58 | A learning reset deletes only the requesting user's learned records, in one transaction with the recompute: a failed recompute leaves everything as it was. Uploads recorded before the reset time are accepted but never learned from (AT-70) | 🚧 server only (0.21.0) |
| N59 | An inquiry stores the message, the reply email, the app version and the device, plus the sender's account, a status, a team note and when it was received and handled, and is deleted with the account. The reply email is at most 254 characters, without control or invisible characters or a quoted local part, because it goes into the mail's `Reply-To` (AT-63) | 🚧 server only (0.21.0); the app doesn't check the 254-character limit yet |

### 6.6 Usability and Accessibility

| ID | Requirement | Status |
| --- | --- | --- |
| N28 | Every figure is labeled measured or fixed | ✅ |
| N29 | An unknown value says why it is unknown and what would change that, never a made-up number. Changed in 2.0: no "learning" label, which promised a number that waiting alone would not produce | ✅ |
| N45 | Every failure tells the user what happened and what to do (7.3, 7.4) | 🚧 since 4.0 a failed event save keeps the input with [다시 시도] and per-field reasons (AT-53), and a permission that is off shows in orange on the Me tab (AT-30); there is still no banner on Home when notifications are denied. Since 3.0 a failed route lookup can be fixed from "일정 수정" instead of adding the event again |
| N31 | Touch targets ≥ 48 dp, TalkBack labels | not reviewed |
| N56 | The app speaks to the user in polite 해요체 and never shows internal terms or log-style lines (τ, "카카오와 연결 중", "표본 부족", raw server errors); errors say what to do next. The 28-line wording guide of Figma `554:1897` is the checklist (H2-1, severity 3 in the heuristic evaluation) | 🚧 the screens added in 4.0 (tabs, guide, help, sheets) follow it, and the server's texts do on `back-iter4` (AT-75); older lines remain, e.g. the sign-in fallback "이메일 또는 비밀번호가 올바르지 않다." and ⑫'s edit note "바꾼 항목만 저장함…" |
| N57 | Once the user has confirmed an alarm, a route refresh or the nightly learning never moves it by more than 5 minutes without asking (a recompute the user caused applies at once); an unanswered question resolves to the earlier (safer) time 10 minutes before it (AT-67) | 🚧 server only (0.21.0); the app doesn't show proposals or confirm yet |

### 6.7 Availability

| ID | Requirement | Status |
| --- | --- | --- |
| N38 | With the server or network down, registered alarms still ring and the event list and each alarm's reasoning still open from the last saved data, labeled with its age | ✅ offline cache |
| N39 | The shared server sleeps after 15 min idle (free plan). The first request wakes it within about a minute, and the app says it is waking the server | ✅ waking notice, retries |
| N30 | The running server version is visible (`/api/health`), and the app warns when the server is older than the app | ✅ |
| N53 | If Render's free plan cuts out, the server moves to Google Cloud on its free credits | ❌ fallback agreed at the 10/26 meeting; not needed yet |

### 6.8 AI Output Quality

| ID | Requirement | Status |
| --- | --- | --- |
| N13 | Prep prediction MAE ≤ 12 min global, ≤ 7 min personal after 2 weeks | not measured (Iteration 3) |
| N14 | Travel correction cuts MAE ≥ 20% vs. raw Kakao | not measured (Iteration 3) |
| N15 | Calibration gap ≤ 0.10 per τ bucket | 🚧 report built, data thin |
| N16 | No fabricated probability: null plus a reason when unknown | ✅ AT-16 |
| N18 | Same input → same alarm | ✅ fixed Monte Carlo seed |
| N49 | The weekly summary states only numbers that are in that week's figures; a sentence with any other number, the wrong length or no Korean is discarded for the template | ✅ AT-35 |

### 6.9 Maintainability and Testability

| ID | Requirement | Status |
| --- | --- | --- |
| N32 | Backend tests run without a server or external calls | ✅ 2,298 tests (1,302 unit, 996 integration) at `a52d9b2`, in-memory SQLite |
| N33 | App unit tests run without a device | ✅ 1,221 tests on the JVM at `d296ce4`, plus 56 device integration tests on an emulator (55 passing, see Testing, Iteration 4) |
| N34 | App–server field-name mismatches are caught in CI | ✅ contract check |
| N35 | Verification scripts never touch the team database | ✅ throwaway SQLite |
| N36 | CI passes without API keys (checks needing a key are skipped, not failed) | ✅ |
| N37 | New NOT NULL columns get a database default | ✅ `check_db_defaults.py` |

---

## 7. User Interface Requirements

The app's text is Korean. Button and message text is quoted as it appears, with an English
gloss in parentheses.

**App logo** (asked for on 10/22 and 10/26): ✅ since 3.0, a ring and a dot with a stopwatch
crown (accent `#FFB35C` on navy `#0E1320`), as an adaptive launcher icon, a themed (monochrome)
icon and the Android 12+ splash screen.

### 7.1 Wireframe

Iteration 3 drew every screen change in Figma before coding it: frames F-18 to F-45 (not
attended, manual arrival, event edit, include-prep switch, other homes, reroute card and
notification, route stops, password reset and change, social sign-in and the logo), listed in
[`docs/iter3/figma-changes.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/figma-changes.md).
The board image below is from Iteration 2.

Iteration 4 answered the heuristic evaluation in Figma first: the section "피드백 적용" (feedback
applied, node `535:9`, 2026-11-08) holds 35 redesign frames with an overview board (`560:1897`)
ordered by severity, a wording guide (`554:1897`) and shared line icons (`536:9`). The frames used
in 7.2 and 7.3: Home `540:123`, Trip tab `545:1080`, Report tab `546:1943`, Me tab `547:1244`,
intro 1–3 `545:1305` · `546:2214` · `547:2009`, Home coachmark `549:1845`, help `551:1820`,
on-time sheet `548:1798`, alarm time sheet `546:1595`, start-time wheel `545:670`, ⑮ prep time
`546:2098` with its wheel `547:1718`, and the sign-up nickname error `549:2029`. Drawn but not
built yet: ④ redrawn with icon tiles (`545:920`), the add-alarm sheet (`545:192`), the user-set and
confirmed alarm states (`546:2398`, `568:2079`), the change question (`547:2766`), ⑫ redrawn with
the home swap (`545:469`, `546:1822`), the other-home name error (`547:2329`), the route bar with
line names and legend (`546:1043`, `547:1415`) and the edge swipe back (`547:2427`). The
contact sheet, the scope sheet for repeating events and the reset dialog have no frame; they
reuse the look of the other sheets and dialogs.

![Figma board, 2026-10-13](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-18/main/docs/images/figma-board-iter2.png)

Figma board as of 2026-10-13 (version 2.0; the 2026-09-30 board is
[`docs/figma-board.png`](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-18/main/docs/figma-board.png)).
Columns are stages; frames below a screen are its children and state variants. Added or
redrawn for Iteration 2: ⑬-c walking and ⑬-d cycling with ⑬-e their route map,
⑬ error states, ⑤ risk choice and ⑤-a no options, ④ without a probability, ⑮ prep time
with ⑮-a the time dial, ③ and ⑯ variants, ⑧ weekly report with ⑧-a an empty week, and
⑨ day detail with ⑨-a an on-time day and ⑨-b a day without an arrival. The board shows
layouts; 7.2 shows how the screens connect and which input moves between them, and 7.3
describes what each screen does, which inputs it accepts and how it handles failures.
The board was drawn before the server sent risk options and before home could be a
destination, so ⑤-a still reads "선택지 준비 중" (options coming); 7.3 describes those
screens as built.

Screens in the app but not on the board yet are marked `*`: routine blocks, event blocks,
calendar import, morning progress and the full-screen alarm. ⑱ Calendar link and the
map preview for car and transit routes were added to the Figma board on 2026-10-18, after
this image. Not built yet: ⑥ replan before
departure and ⑩ ⑪ group room and member detail. ⑦ replan in transit exists only as the
trip progress inside ④.

### 7.2 Screen transitions

Arrows are labeled with the user input that triggers them. Changed in 4.0: the app opens on a
bottom tab bar, ⑤ Risk choice is replaced by the alarm time sheet, and ⑯ Settings is split into
the Me tab and its sub-screens. The full-screen alarm, sign-in and the input screens (⑫, ⑬, ⑰,
⑭, ⑮) are outside the tabs and hide the tab bar.

```mermaid
flowchart LR
  login["① Login"] -->|"tap Sign up"| signup["② Sign up"]
  signup -->|"tap Log in"| login
  login -->|"log in"| home
  signup -->|"sign up"| h14["⑭ Home address"]
  h14 -->|"save or later"| p15["⑮ Prep time"]
  p15 -->|"save or later"| link18["⑱ Calendar link"]
  link18 -->|"link and start, or later"| intro["Intro 1–3"]
  intro -->|"Start or Skip"| coach["Home coachmark"]
  coach -->|"tap anywhere"| home
  subgraph tabs["Bottom tabs"]
    home["③ Home"]
    trip["Trip tab"]
    report["⑧ Report tab"]
    me["Me tab"]
  end
  home -->|"tap + Add event"| add["⑫ Add event"]
  add -->|"tap the start time"| wheel["Time wheel sheet"]
  wheel -->|"OK or Cancel"| add
  add -->|"tap Choose route"| route["⑬ Route choice"]
  route -->|"tap Use this route"| add
  route -->|"tap a car, walking or cycling route, or View on map"| preview["⑬-e Route map"]
  preview -->|"tap Use this route"| add
  add -->|"tap Map"| mapPick["⑰ Map pick"]
  mapPick -->|"tap Choose this place"| add
  add -->|"tap Add (saved)"| home
  home -->|"tap the next-alarm card or an event"| decision["④ Alarm decision"]
  home -->|"tap Change time"| sheet["Alarm time sheet"]
  decision -->|"tap Change lateness risk"| sheet
  sheet -->|"pick a choice, tap Set to …"| decision
  decision -->|"tap i or the probability"| ontime["On-time sheet"]
  home -->|"tap the probability chip"| ontime
  ontime -->|"tap Change alarm time"| sheet
  decision -->|"tap Edit event"| edit["Event edit (⑫)"]
  edit -->|"save or delete a repeating event"| scope["Scope sheet"]
  decision -->|"tap Choose this morning's tasks"| blocks["Event blocks *"]
  trip -->|"tap the card, View on map or the on-the-way card"| decision
  trip -->|"tap Change route"| edit
  report -->|"tap a late row or a day"| day["⑨ Day detail"]
  me -->|"Home address"| homes["Homes"]
  me -->|"Prep time"| p15
  me -->|"Morning routine"| routine["Routine blocks *"]
  me -->|"Import from calendar"| cal["Calendar import *"]
  me -->|"Notifications and permissions"| perms["Notifications and permissions"]
  me -->|"Help"| help["Help"]
  home -->|"tap ?"| help
  help -->|"tap Contact us"| contact["Contact sheet"]
  me -->|"See the intro again"| intro
  me -->|"Settings"| settings["Settings"]
  me -->|"Reset records"| reset["Reset dialog"]
  settings -->|"tap Log out"| login
  home -->|"tap Morning record card"| morning["Morning progress *"]
  alarm["Full-screen alarm *"] -->|"tap I'm up / Dismiss"| morning
  alarm -->|"tap Snooze 5 min"| alarm
  sunday["Sunday 12:00 notification"] -->|"tap"| report
```

**Key flows**

- **First run**: sign up (live password check, nickname rule, terms consent) → ⑭ home → ⑮ prep
  time (−/+, chips or the wheel) → ⑱ calendars to link → intro 1–3 → Home coachmark → ③ →
  ⑫ add event → ⑬ pick a route (the default preselected) → ④ the alarm and its reasoning → the
  alarm time sheet to pick "여유 있게 · 보통 · 빠듯하게"
- **Morning**: full-screen alarm (only the day's first alarm unless others are switched
  on) → dismiss → one tap per prep block and GPS tracking → departure → fastest route for
  the chosen mode from the current position every minute → arrival (first fix within
  100 m) → the result stays on screen. The Trip tab shows the next trip before leaving and sends
  to ④ while moving
- **Trust check**: Report tab → this week's on-time count, weekday dots and late rows, expected
  versus actual on-time rate, prep time → ⑨ one morning in detail with the 90-day calibration
  table; a Sunday 12:00 notification opens the same tab

### 7.3 Screens: functions, inputs and failure handling

**Sign-in and onboarding**

| Screen | What it does | User input and actions | Failure handling |
| --- | --- | --- | --- |
| ① Login 🚧 | Signs in with email and password, or with Kakao or Google (since 3.0; not yet tried with real accounts). Shown at launch when no session is saved; the last email used is filled in | Email and password, with a show/hide toggle; Done on the keyboard signs in. "로그인" (log in) is enabled only when both are filled → ③. "회원가입" (sign up) → ②. "비밀번호 찾기" (find password) → a 6-digit code by email → a new password (3.0). Kakao or Google → ③, or a terms screen first for a new account | Wrong email or password: "이메일 또는 비밀번호가 올바르지 않다." (email or password is wrong). With the `back-iter4` server (4.0) the server's own text comes back instead, "이메일 또는 비밀번호가 맞지 않아요.", and after 5 wrong passwords "비밀번호를 5번 틀려서 로그인할 수 없어요. 15분 뒤에 다시 해 주세요…" (locked for 15 minutes; a reset lifts it, AT-69); the app shows that text but doesn't yet turn "로그인" off, count down or show the tries left. An email that isn't one: "이메일 형식이 아님" after leaving the field. Social email already used by another method: which method to use instead. Server asleep: after 2 s, "서버를 깨우는 중… 최대 1분 걸림" (waking the server, up to 1 min) |
| ② Sign up ✅ | Creates an account | Email, nickname (since 4.0 with "다른 사람에게 보이는 이름이에요 · 20자까지" and a counter, AT-74), password, password confirmation, terms consent. The rule card checks the password on the server while typing (8+ characters, letters and digits, not a common password), and the confirmation shows ✓ when it matches. "가입하고 시작하기" (sign up and start) is enabled only when every field is filled, the rules pass, the passwords match and the terms are agreed → ③, then ⑭, ⑮ and ⑱. "로그인" → ① | A failing rule is marked on the card and the button stays disabled; if the check can't reach the server, its error shows and the button stays disabled. Email already registered or invalid: the server's reason in a red card above the button (4.0). A nickname over 20 characters turns the counter red at once and an empty one shows "닉네임을 입력해 주세요" after leaving the field; the server's nickname reason goes under the field. More than 10 sign-up attempts from one IP within an hour: the server's Korean 429 message under the form, and no account is created |
| ⑭ Home address ✅ | Sets the origin used for every alarm. Opens on first run, from the ③ banner, from ⑫ and from ⑯ | Search by road-name or lot-number address, or by place name ("검색"), then pick a result; sort by accuracy or distance; "지도" (map) → ⑰. "이 주소로 저장" (save this address) is enabled once a result is picked; "나중에 입력" (later) skips | No results: "검색 결과가 없음. 상호나 지번을 넣어 볼 것" (no results; try a business name or lot number). A location outside Korea is rejected by the server. If skipped, ③ shows the home banner and alarms stay `no_home` |
| ⑮ Prep time ✅ | Asks how long the user usually takes from waking to leaving; the starting value of the alarm computation. Redrawn in 4.0 (Figma `546:2098`): "일어나서 집을 나서기까지 얼마나 걸리나요?" (how long from waking to leaving?) with a wake → leave strip | The value starts empty ("—", nothing prefilled). −/+ move it by 5 minutes, quick chips set a value, and tapping the value opens ⑮-a, a wheel of hours and minutes that can't leave 5 min – 4 h (`547:1718`; the 24-hour dial is gone). "저장하고 시작하기" (save and start) needs a value; "항목으로 나눠 적기" (split into items) → routine blocks; "나중에 입력" (later) skips. From the Me tab the same screen opens with "저장" (save) and no skip | −/+ turn off at 5 minutes and 4 hours, so no out-of-range value can be entered. The server rejects values outside 5–240 too, with the reason under the field. If skipped, the estimate uses 30 min and the question comes back at the next launch |
| ⑱ Calendar link ✅ | "어느 캘린더를 연동할까?" (which calendars to link?). Shown once after ⑭ and ⑮ on first run; the calendars picked here are the ones calendar import reads. Added in 2.1 | Check calendars (sync-off calendars aren't listed). "N개 연동하고 시작하기" (link N and start) → ③; "나중에" (later) or back skips. Either way it isn't asked again; ⑯ changes the choice | No permission: "캘린더 읽기 권한이 필요함" (calendar permission needed) with a button, and "권한 없이도 일정을 직접 입력해 쓸 수 있음" (events can be entered by hand). No calendars: "기기에 캘린더가 없음" with how to add an account. "캘린더가 안 보이면" (if a calendar is missing) explains Google sync settings and that Kakao's TalkCalendar can't be read |

**Events and alarms**

| Screen | What it does | User input and actions | Failure handling |
| --- | --- | --- | --- |
| ③ Home ✅ | Redrawn in 4.0 (Figma `540:123`, AT-57): the date, one large next-alarm card, then "오늘" (today) and "내일" (tomorrow) groups with every event. Events whose start has passed leave the list (they stay on the server for the report); the list reloads on returning to Home | The card (alarm time, "1시간 28분 뒤 · 9:00 일정", place · title, the probability chip) → ④; [시각 바꾸기] (change time) on the card → the alarm time sheet; the probability chip → the on-time sheet, or help when there is no probability. A row (start time, title, place, alarm time and switch) → ④; only the day's first alarm is on unless others are switched on. Floating "+ 일정 추가" (add event) → ⑫. ? → help. "아침 기록 N개 남음" (N morning blocks left) → morning progress while a morning is under way. The weekly report, calendar import and morning routine moved to the Report and Me tabs | No home: banner "집 위치를 설정해야 알람이 계산됨" (set home to compute alarms) → ⑭. Offline: "오프라인 · 12분 전 정보" (offline, saved 12 min ago) shows the last saved data, registered alarms still ring, alarm switches can't be changed; tap to retry. Nothing saved and the load failed: "불러오지 못했음 · 눌러서 다시 시도" (couldn't load, tap to retry). A row whose alarm couldn't be computed shows "알람 없음" (no alarm); ④ gives the reason. Probability unknown: the gray chip "정시 도착 확률 계산 전" (not computed yet) |
| ⑫ Add event ✅ | Creates an event; the server computes its alarm right away | Title (required). Date picker (past dates can't be picked) and start time on the time wheel sheet (AM/PM, hour, minute in 1-minute steps; since 4.0, replacing the dial). Type, which sets τ ("선택 안 함" uses the profile default). Repeat: weekday chips 월–일 ("선택한 날짜부터 매주 반복 / 앞으로 7일치 표시", weekly from the chosen date, the next 7 days shown); each occurrence becomes its own event with its own alarm and switch, and deleting one on ④ leaves the others. Origin: home by default, or search, map or "📍 현재 위치 사용" (use current location); since 3.0 the other homes head the origin search, and an origin other than home shows "여기서 자고 출발해요 (준비 시간 포함)" (include prep). Destination: search, map, or the "집" (home) button, which makes the current home the destination (for the trip back; a later home change applies to it). Route (optional): "경로 고르기" (choose route) needs an origin and a destination → ⑬; without a choice the server uses the faster of walking and transit. "일정 추가" (add) is enabled once the title is filled → ③ with "일정을 추가했습니다" (event added). "+ 추가" (add) in the type list makes the user's own type, and own types can be renamed or deleted there (AT-56, AT-71). The add-alarm sheet with three required fields (Figma `545:192`) that should replace this screen for new events isn't built | No destination: saved, but ④ says travel can't be computed. A start time already past today: saved, but its alarm isn't registered. Current location unavailable: "현재 위치를 확인할 수 없음. 위치 권한과 GPS 를 확인하거나 직접 검색할 것" (check permission and GPS, or search) and the origin stays as it was. Changing the origin or destination drops the chosen route. Origin and destination less than 50 m apart: the server's reason ("출발지와 도착지는 50m 이상 떨어져…", origin and destination must be at least 50 m apart) right under the place fields. Save failed (for example, a place outside Korea): the server's message under the field it concerns, and the form keeps its values |
| ⑬ Route choice 🚧 | Kakao route candidates grouped by mode: up to 7 transit (3 before 3.0), 1 walking, 1 cycling and (for now) 1 car route; four car options are planned. The default from past choices is selected on arrival, labeled "지난번에 고른 경로" or "자주 쓰는 수단", or else the fastest across all modes (3.0). Routes that differ only by the bus are one card with every bus as a chip ("+N" opens the rest) and a time range when they differ. Each card carries the server's guide sentence; transit cards show segment bars, lines with real-time arrivals, alternative buses and up to three of the "최단 시간 / 최소 비용 / 최소 환승 / 최소 도보" (fastest / cheapest / fewest transfers / least walking) badges; walking shows distance-based steps and kcal | Mode tabs; tap a candidate to select it. A car, walking or cycling card opens ⑬-e when tapped; a transit card is selected on tap and opens ⑬-e from "지도로 보기 ›" (view on map); "이 경로로 계산" (compute with this route) → back to ⑫ with the route set | Loading: "카카오에서 경로를 받아오는 중" (getting routes from Kakao). Failed: "경로를 불러오지 못했음 · 눌러서 다시 시도" (couldn't load, tap to retry). No route at all, or origin and destination too close: the server's reason with "출발지·도착지 다시 고르기" (choose the places again). A mode without a route says so; for short distances only walking is fetched: "가까운 거리라 도보 경로만 받아왔음" (close enough that only walking was fetched) |
| ⑬-e Route map ✅ | One route candidate of any mode on a map, with "origin → destination" and its summary line (for walking, "1.2km · 1,600걸음 · 60kcal (거리 기반 추정)", distance-based estimate). Car and transit since 2.1 | Map gestures; "이 경로로 계산" → back to ⑫ with this route; back → ⑬ | No path coordinates: the ⑬ card says "지도 미리보기를 받지 못했음" (couldn't get the map preview) and doesn't open the map, but the route can still be chosen. A map image that fails to load doesn't block "이 경로로 계산" |
| ⑰ Map pick ✅ | Picks a place on a map rendered by the server from Kakao static maps | Drag and pinch the map; "이 지역 재검색" (search this area); tap a numbered marker; "이 장소로 선택" (choose this place) → back to ⑫ or ⑭; current-location button; "카카오맵에서 평점·사진 보기" opens Kakao Map | Map image failed: the previous map stays with "탭하여 재시도" (tap to retry). No results in the area: "이 영역에는 결과가 없음. 지도를 옮기고 재검색할 것" (nothing here; move the map and search again) |
| ④ Alarm decision ✅ | The alarm time and how it was computed: prep, travel and buffer, each labeled measured or fixed, the τ used and where it came from ("수업 일정 기본값", the class type's default), the on-time probability, the route map (④-a) and, while moving, trip progress (④-b). The travel line names its source: "카카오 경로 추정" (Kakao route estimate) or "카카오 추정 · 이동 기록 N회로 보정" (corrected by N trips) | Once the alarm is computed: "확인" (OK) → ③, "지각 위험 바꾸기" (change lateness risk) → the alarm time sheet (⑤ until 4.0). The i at the top right and the probability line open the on-time sheet (4.0). Since 3.0 the "다시 계산" (recompute) button is gone, the "적용 알람" (applied alarm) card shows only the alarm time and the on-time probability, a learned buffer reads "지각 기록으로 조정됨" (adjusted from lateness), and a faster route before the alarm offers [이 경로로 바꾸기] (AT-55). Always: "이 아침 할 일 고르기" (choose this morning's tasks) → event blocks, "일정 수정" (edit event) → event edit (a repeating event asks "this / following" when the server allows it), "안 감으로 표시" (mark not attended), and "일정 삭제" (delete event) → ③, with no confirmation step yet except the scope sheet of a repeating event. The redraw with icon tiles and the "확인 전" (not confirmed) state (Figma `545:920`, `568:2079`) isn't built. In transit: the route's stops with expected times, and the cause when late. Map: drag, pinch, recenter | When the alarm can't be computed, a card gives the reason. No home: "이동 시간을 구하려면 출발지가 필요함…" (an origin is needed); setting home on ③ computes it right away. No place: "일정에 장소가 없어서 이동 시간을 구할 수 없음…" (no place, so no travel time); add one from "일정 수정". Route lookup failed: "경로 조회가 실패했음…" (maybe no stops nearby or a temporary error); pick another mode or place from "일정 수정". A recompute whose route lookup fails keeps the previous alarm. Chosen route gone: "고른 경로가 없어져 다른 경로로 계산함…" (computed with another route; picking again is more accurate). Probability unknown: "정시 도착 확률 · 아직 계산할 수 없음" (can't be computed yet) with the reason, e.g. "이동 시간은 경로 조회값 하나뿐임" (travel is a single route lookup), and "이동 기록이 쌓이면 변동성이 생김" (variability appears as trip records accumulate). Offline: opens from the last saved data |
| Alarm time sheet 🚧 (replaces ⑤ Risk choice in 4.0) | "알람 시각 바꾸기" (change alarm time, Figma `546:1595`, AT-64). "빠르게 고르기" (quick pick): the server's three options as "여유 있게 · 보통 · 빠듯하게" (relaxed τ 0.97 · normal 0.90 · tight 0.65), each with its wake-up time and probability, "· 추천" (recommended) on one; below, "직접 정하기" (set it yourself) with a wheel in 5-minute steps and a result line: the picked time's probability, its difference from the recommended alarm, and red "지각할 수 있어요" (you may be late) under 70% | Tap a choice or roll the wheel; "오전 7:50으로 맞추기" (set to 7:50 AM) works when the picked time is one of the three: it saves that τ, recomputes and re-registers the alarm, closes the sheet and shows "오전 7:50 알람으로 바꿨어요". [취소] (cancel), a tap outside or a swipe down closes without changes. The i next to the title opens help on the three levels. Opened from Home's [시각 바꾸기] or ④'s "지각 위험 바꾸기" | Loading: "고를 시각을 계산하고 있어요" (computing the times). Failed: "지금은 고를 시각을 계산하지 못했어요" with [다시 시도]. A wheel time that is none of the three: "직접 정한 시각으로 맞추는 기능은 준비 중이에요. 위 세 칸 중 하나를 골라 주세요" (setting your own time is coming; pick one of the three), until the app uses the server's user-set alarm (AT-65). No spread yet: the probability shows "—" instead of a guess |
| Event edit ✅ | Changes a saved event after its alarm is set (AT-26). ⑫ reused with the title "일정 수정" (edit event) and filled from the event. Added in 3.0 | The same fields as ⑫ except repeat. Changing the place or the origin asks for the route again (→ ⑬). An origin other than home shows "여기서 자고 출발해요 (준비 시간 포함)" (include prep), also on ⑫. Saving → ④ with the recomputed alarm; Home and the phone's alarms are refreshed. A repeating occurrence on a 0.21.0 server opens the scope sheet on save (AT-68) and its weekdays can be changed (then only "이후 일정 모두" is offered); on an older server the weekdays are hidden and the note says only this occurrence changes | The same as ⑫: the server's reason under the field it concerns, and the form keeps its values. A route lookup that fails after a change of place leaves the plan `route_failed` with the reason on ④ |
| Event blocks * ✅ | Which routine blocks this event's morning needs | Check or uncheck blocks. "저장하고 알람 다시 계산" (save and recompute) is enabled once something changed ("바뀐 항목 없음", nothing changed, otherwise) and recomputes only this event | Save failed: the server's message, and the checks stay as edited |
| Routine blocks * ✅ | The morning routine as blocks with a min–max range. Since 3.0 adding, editing or deleting a block recomputes the user's upcoming alarms at once without a route lookup (alarms that already rang are left alone), and Home and the phone's alarms are refreshed | "항목 추가" (add item), or tap a block to edit: name (required, ≤ 40 characters, unique), min and max minutes (0–480, max ≥ min), drop cost ("없음 / 작음 / 보통 / 큼 / 불가", none to impossible), "병렬로 진행 가능" (can overlap other blocks), "새 일정에 기본 포함" (included in new events). "저장" (save); "항목 삭제" (delete; the block's observations go too) | An invalid field shows its reason under the field, e.g. "이름을 입력해야 한다." (name required) or "최대가 최소보다 작을 수 없다." (max can't be below min); a duplicate name shows the server's reason. Blocks whose measured time falls outside their range are flagged: "실측이 신고 범위를 벗어난 항목 N개" (N blocks outside their range) |
| Calendar import * ✅ | Imports timed events of the linked calendars (⑱, ⑯) for the next 2 weeks | "권한 허용하기" (allow) for the calendar permission; with no calendar linked, "연동한 캘린더가 없음" (no calendar linked) and switches to link one here, which ⑯ shares; pick events (already imported ones start unchecked); "N건 가져오기" (import N) is enabled once one is picked → ③ with the result | No permission: a card explains that the app only reads the calendar and that events can be added by hand. Nothing to import: "가져올 일정이 없음" (all-day events are excluded). Load failed: "불러오지 못했음 · 눌러서 다시 시도". Events whose place isn't found are imported without an alarm |

**Morning**

| Screen | What it does | User input and actions | Failure handling |
| --- | --- | --- | --- |
| Full-screen alarm * ✅ emulator | Rings at the alarm time over the lock screen | "일어났음 · 이동 기록 시작" (I'm up, start trip recording) starts tracking; it reads "알람 해제" (dismiss) when tracking can't start (no location permission, or neither home nor destination is known). Either way → morning progress if routine blocks exist. "5분 뒤 다시" (snooze 5 min), noting "미루면 도착 확률이 그만큼 떨어진다" (snoozing lowers the on-time chance) | No response: the sound stops after 5 min. Notifications or full-screen alarms not allowed: the alarm may not open full screen, and there is no in-app warning yet. Location not allowed: tracking doesn't start |
| Morning progress * ✅ | One tap per finished prep block records its duration and the slack at its start | Tap a block when it is done; "마지막 기록 되돌리기" (undo the last record; on screen only, uploaded records stay); "기록 끝내기" (finish; blocks not done aren't recorded); "오늘 안 가요" (not going today, 3.0) marks the event not attended and closes the record. Since 3.0 the record closes by itself once a departure is detected | No network: records stay queued and upload when online. Departure time unknown: "출발 시각을 계산하지 못했음" (slack can't be shown, but records are kept) |
| Trip progress (in ④) 🚧 | While moving: progress along the route, ETA and a lateness color, with the fastest route for the chosen mode from the current position, refreshed every minute. Since 3.0 the arrival and the trip state survive an app or service restart | Map gestures. "도착했어요" (I've arrived), also on the tracking notification, until an arrival exists (3.0). When the current route would be late: a heads-up notification and a banner with [이 경로로 바꾸기] (switch to this route; this trip only) (3.0) | The first valid fix (accuracy ≤ 50 m) within 100 m of the destination marks "도착 완료" (arrived) at once, and a notification says how early or late the user arrived; there is no stay timer since 2.0. Fixes less accurate than 50 m are ignored. Off the planned route: no lateness outlook is shown. Without evidence the card no longer says "준비 중" (preparing): an event whose alarm is off shows "알람 꺼짐" (alarm off), and one past its departure time with no location shows "출발 확인 안 됨" (departure not confirmed), both in gray (2.1) |

**Report and Me** (⑯ Settings became the Me tab in 4.0)

| Screen | What it does | User input and actions | Failure handling |
| --- | --- | --- | --- |
| ⑧ Report tab ✅ | Redrawn as a tab in 4.0 (Figma `546:1943`, AT-59): "리포트" with ‹ "9월 14일 ~ 20일" ›, opening on the week that contains today. A first card "이번 주 5번 중 4번 제시간에 도착했어요" with a dot per weekday and the late events ("화요일 6분 늦었어요"); "정시 도착 확률" with expected and actual bars and a verdict; "준비 시간" with planned and measured prep and "다음 알람부터 내 기록으로 맞춰요" (the next alarms use your records). The summary sentence, tiles, weekday chart, plan-versus-actual card and 90-day check of 2.0 are no longer on this tab | ‹ › previous and next week (› off on this week); tap a late row or a weekday dot → ⑨; ? → help. A Sunday 12:00 notification opens this tab on that week (AT-60) | A week still running counts only events whose start has passed, so today's dot stays an outline. No arrivals: "이번 주 도착 기록이 아직 없어요"; no events: "이번 주는 아직 다녀온 일정이 없어요". Events without an arrival record or marked not attended are left out and said so under the card. Too few samples for a verdict: "기록이 아직 적어요" and how many more trips are needed, without bars. Load failed: tap to retry |
| ⑨ Day detail ✅ | One morning from ⑧: the result ("10분 늦게 도착", 10 min late), plan versus actual for prep, departure, travel and arrival ("계획 8:08 → 실제 8:15"), the cause when late, and the 90-day calibration table with this event's τ bucket highlighted. Added in 2.0 | With two or more events that day, chips pick the event; back → ⑧ | Nothing recorded: "이 날의 기록을 찾지 못했음" (no records for this day). A stage not measured: "실제 측정 안 됨" (actual not measured). No alarm plan that day: "그날은 알람 계획이 없어 계획과 비교하지 못했음" (no plan to compare with) |
| Me tab ✅ (replaces ⑯ Settings in 4.0) | Figma `547:1244`: profile (nickname and email), then four groups of rows, each with an icon, a title, its current value and ›: "내 아침" (집 주소 home address, 준비 시간 prep time, 아침 루틴 morning routine), "일정" (캘린더에서 가져오기 calendar import, 알림·권한 notifications and permissions), "도움" (도움말 help, 처음 안내 다시 보기 see the intro again) and "계정" (설정 settings, 기록 초기화 reset records) | Each row opens its screen: "집 주소" → the default home and other homes ("+ 다른 집 추가", "기본으로"); changing home also moves events whose destination is home. "준비 시간" → ⑮ with "저장". "알림·권한" → the three permissions with [켜기] (turn on), the "주간 리포트 알림" (weekly report notification) switch and the device status. "설정" → email verification, "비밀번호" (change password), Kakao and Google link and unlink, "로그아웃" (log out) → ①, which clears this account's data on the device and revokes the session, and "모든 기기에서 로그아웃" (log out on every device). "기록 초기화" → the reset dialog. Linking calendars moved to calendar import | A row whose setting is missing or off reads in orange ("아직 정하지 않았어요", not set yet; "위치 권한이 꺼져 있어요", location is off). Status lines under 알림·권한: events, registered alarms and the next one, alarms not computed and "올리지 못한 이동 기록 N건" (N trip records not uploaded) |

**Tabs, guide, help and sheets** (added in 4.0)

| Screen | What it does | User input and actions | Failure handling |
| --- | --- | --- | --- |
| Trip tab 🚧 | "이동" (Figma `545:1080`, AT-58): the nearest upcoming event with a route, as a card (departure time large, "1시간 56분 뒤 · 8:50 도착 예정", place and title, probability chip) and "가는 길" (the way there): departure, each boarding and alighting with line, stops or minutes, and arrival | Card → ④. [지도로 보기] (view on map) → ④, the same as tapping the card; [경로 바꾸기] (change route) → event edit, until the redrawn route choice (`546:1043`) is built. ? → help. While moving, an "이동 중" card → ④'s trip progress (not yet drawn inside the tab) | Empty: "오늘은 더 갈 곳이 없어요" with [내일 가는 길 보기], "가는 길을 정한 일정이 없어요" or "다가오는 일정이 없어요" with [일정 추가]. The event's plan couldn't be loaded: "가는 길을 불러오지 못했어요 · 눌러서 다시 시도" (couldn't load the way there, tap to retry). When the stops can't be loaded, or the route isn't transit, the card quietly shows only departure and arrival. Stop times are departure time plus leg minutes, not timetable times |
| Intro 1–3 ✅ | Three pages after ⑱ on first run (AT-61): "도착 시각만 알려 주세요", "알람 시각은 직접 바꿀 수 있어요", "쓸수록 나에게 맞춰져요", each with a drawing, page dots and [다음] (next) / [시작하기] (start) | [건너뛰기] (skip) on every page; back goes to the previous page and skips on the first. Me › "처음 안내 다시 보기" replays it | Seen is stored on the account with the `back-iter4` server and on the phone otherwise, so a server without the field doesn't show it twice on that phone |
| Home coachmark ✅ | Once, the first time Home opens after the intro (`549:1845`): Home dimmed except the next-alarm card, "+ 일정 추가" and the Trip tab, each with a bubble | Any tap, back or [알겠어요] (got it) closes it; "내 정보 → 도움말에서 다시 볼 수 있어요" (see it again from Me → Help) | With no next alarm the empty card is lit with "일정을 추가하면 여기에 다음 알람이 떠요"; if the app is closed during it, it comes back next time |
| Help ✅ | "도움말" (`551:1820`, AT-62): eight questions in an accordion, the first open, with answers taken from how the app works | Search box (all words must appear, spacing ignored); tap a question to open it; [처음 안내 다시 보기]; [문의하기] (contact us) → contact sheet. Opened from Me, from ? on Home, Trip and Report, and from i buttons with the matching question open | When the open question drops out of the search results, the first result opens |
| On-time sheet ✅ | "정시 도착 확률이 뭐예요?" (`548:1798`): "오전 7:40에 일어나면 정시 도착 확률 90%", ten circles and "같은 아침이 10번 온다면 9번은 오전 9:00 전에 도착한다는 뜻이에요" (rounded down), how it is set and how to raise it | [알람 시각 바꾸기] → alarm time sheet; [알겠어요], a tap outside or a swipe down closes | No probability: help opens on "정시 도착 확률은 뭐예요?" instead |
| Contact sheet 🚧 | "문의하기" (AT-63): "불편한 점이나 궁금한 점을 적어 주세요. 답은 이메일로 보내 드려요." No Figma frame | Message (10–1000 characters, with a counter) and reply email (the sign-in email filled in); [보내기] (send); "앱 버전과 기기 종류가 함께 전달돼요" (app version and device are sent too) | A field's reason under it and [보내기] off; while sending, input and closing are locked; failure keeps the text with the reason; 429 → "문의를 너무 자주 보냈어요…"; no endpoint (0.20.0) → "아직 앱에서 문의를 받을 수 없어요…". Emails over 254 characters aren't stopped by the app yet |
| Scope sheet 🚧 | "반복 일정을 수정해요" / "반복 일정을 삭제해요" (AT-68), only for a repeating occurrence on a server at 0.21.0 or later. No Figma frame | "이 일정만 저장" / "이후 일정 모두 저장" (or 삭제, delete), [취소]; after a weekday change only "이후 일정 모두", with the reason | A tap outside or a swipe down cancels. On an older server the sheet isn't shown and only the one occurrence changes |
| Reset dialog 🚧 | "쌓인 기록을 모두 지울까요?" (AT-70): what is erased, what stays, "지운 기록은 되돌릴 수 없어요". No Figma frame | Red [모두 지우기] (erase all) or [취소]; while erasing the dialog stays open; success → Home reloads and "기록을 모두 지웠어요. 알람은 처음 기준으로 다시 맞춰요" | No endpoint (0.20.0): "아직 서버에서 지원하지 않아요. 기록은 그대로예요". Offline, a failure or an expired session each say so and nothing is erased |
| Time wheel sheet ✅ | Shared wheel picker (`545:670`, AT-73) for ⑫'s start time (1-minute steps), the alarm time sheet (5-minute steps, inline) and ⑮'s duration (5 min – 4 h) | Each column scrolls and snaps on its own; hours wrap 1–12; tapping a faded row scrolls to it; [확인] (OK) applies | [취소], a tap outside, a swipe down or back change nothing |

### 7.4 Failures on any screen

| Situation | What the app shows | What the user does |
| --- | --- | --- |
| Server asleep (idle 15+ min) | Login says it is waking the server; read requests retry for up to about a minute | Wait, then try again if it still fails |
| No network | Home and ④ open from the last saved data with its age; registered alarms still ring. Saving needs the server: "서버에 연결할 수 없다. 네트워크와 서버 상태를 확인한다." (can't reach the server) | Reconnect, then redo the change |
| Session expired (refresh token rejected) | Back to the login screen | Sign in again |
| Too many requests | The server's message; routine screens say "요청이 너무 잦다. 잠시 후 다시 시도한다." (too many requests, try again shortly). Sign-up past 10 attempts per hour from one IP shows the server's Korean 429 message | Wait a moment; for sign-up, up to an hour |
| LLM summary unavailable (no key, timeout, error, daily limit) | ⑧ shows the fixed template sentence built from the same numbers, without the "AI 요약" label | Nothing; the rest of the report is unaffected |
| Server older than the app | Home's error adds a note that the server is behind | The team redeploys the server |
| Notifications denied | The alarm may not open full screen. Since 4.0 Me › "알림·권한" names what is off in orange with [켜기]; Home has no banner yet | Allow notifications, and full-screen alarms on Android 14+ |
| Location denied | Me › "알림·권한" shows it (⑯ before 4.0); tracking doesn't start, so trips aren't recorded | Allow precise location |
| Uploads pending | Me › "알림·권한" (⑯ before 4.0): "올리지 못한 이동 기록 N건"; they retry when online | Nothing to redo |
