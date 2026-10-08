# JustInTime — Requirements & Specifications

## 1. Document Revision History

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-09-30 | Iteration 1. Based on the revised proposal (09/25) and the app as of 0.9.0 |
| 1.1 | 2026-10-07 | Updated to 0.10.0 (`main` `0682182`): sign-up checks, per-event alarm switch, per-mode route tabs, address search. Added US-26 and AT-27 |
| 1.2 | 2026-10-07 | Add details for Customer and Competitive Landscape section |
| 1.3 | 2026-10-08 | Reorganized along the course template. Each user story now carries its acceptance tests (AT-28 to AT-32 added for the five stories that had none). Non-functional requirements grouped by quality attribute, with availability and scalability items added. The UI section describes each screen's inputs, transitions and failure handling. Travel correction described as per route, not per user. Statuses re-checked against `main` `85ab870` |

Status: ✅ done · 🚧 partial · ❌ not started

---

## 2. Project Abstract

A normal alarm asks for a clock time, so the user has to add up preparation, travel and a
safety margin in their head, and people misjudge all three. JustInTime asks instead how
sure the user wants to be of arriving on time (τ, for example 0.90 for a class and 0.99 for
an exam) and works backwards from the event: the alarm is the event start minus a
10-minute buffer minus the τ-quantile of preparation plus travel time. Travel comes from
Kakao routes, corrected by trips observed on the same route, and preparation is learned
from one tap per finished routine block. The alarm rings on a locked screen and after a
reboot even when the server is down, and departure and arrival are recorded automatically
by GPS. The app shows how each alarm was derived, labels every figure as measured or
fixed, and later reports whether the promised on-time rate held. Without evidence it
leaves a value blank instead of filling in a plausible number.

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

### 5.1 User Stories

Each story follows `As a <role>, I want <capability>, so that <benefit>` and carries at
least one acceptance test (AT) in Given–When–Then form. Stories are grouped by the
iteration they are planned for; the code is ahead of the plan in places. `[CORE]` tests
are the candidates for the user acceptance test and are frozen after Iteration 3. IDs are
never reused; new stories and tests take the next free number. AT-28 to AT-32 were added
in 1.3 from the task lists in the full specification so that every story has a test; they
will be refined when their iteration starts. Statuses were re-checked against `main`
`85ab870` on 2026-10-08.

#### Iteration 1: Vertical slice

**US-1** As a user, I want to sign in with email and password, so that my alarm data stays mine.<br>
Status: 🚧 email only; the server checks the password rules and requires terms consent

- **AT-1** ✅ *Given* an unused email · *When* signing up · *Then* 201 with a JWT pair and a profile, and the consent time is stored; a reused email, no terms consent, or a password that fails the rules (8+ characters, letters and digits) → 400
- **AT-2** `[CORE]` ✅ *Given* user A's event · *When* user B requests it by id · *Then* **404, not 403**; 403 would reveal that the id exists

**US-2** As a new user, I want to set my home and usual prep time once, so that I don't enter them per event.<br>
Status: ✅

- **AT-3** ✅ *Given* an account with no home · *When* opening Home · *Then* a banner asks for a home and plans stay `no_home`; saving a home recomputes them

**US-3** As a student, I want to add an event with time, category, destination and route, so that I get an alarm right away.<br>
Status: 🚧 a saved event can't be edited

- **AT-4** ✅ *Given* a home is set · *When* creating an event with a place · *Then* the response carries its `alarm_plan`; without a place the status is `no_place` and no time is invented
- **AT-26** ❌ server `PATCH` ready · *Given* a saved event · *When* changing its time, place or route in the app · *Then* the server recomputes and the new alarm replaces the old one

**US-4** As an over-bufferer, I want the alarm broken into prep, travel and buffer, so that I can trust it and sleep longer.<br>
Status: ✅

- **AT-5** `[CORE]` ✅ *Given* prep 30 + travel 27 + buffer 10 for a 14:30 event · *When* opening the alarm screen · *Then* the alarm is 13:23, prep + travel + buffer = start − alarm exactly, and each item is labeled measured or fixed

**US-5** As a user, I want the alarm to fire on a locked screen and after a reboot, so that I can fall asleep trusting it.<br>
Status: ✅ emulator

- **AT-6** `[CORE]` ✅ emulator · *Given* a registered alarm and a locked screen · *When* the time comes, also after a reboot without opening the app · *Then* the full-screen alarm shows at the same absolute time

**US-6** As a user, I want departure and arrival recorded automatically, so that predictions improve without daily input.<br>
Status: ✅

- **AT-7** `[CORE]` ✅ emulator · *Given* tracking started at dismissal · *When* 2 fixes in a row are ≥ 150 m from home (or the user keeps moving), then the user stays within 50 m of the destination for 2 min · *Then* departure and arrival are uploaded, tracking stops, and the arrival stays on screen
- **AT-8** ✅ *Given* an upload that was cut off · *When* it is resent with the same `client_uuid` · *Then* `{accepted: 0, duplicated: 1}`, no new row

**US-26** As a student with several events a day, I want only the first one to wake me unless I turn others on, so that later events don't wake me again.<br>
Status: ✅

- **AT-27** ✅ *Given* two events on the same day, both with computed alarms · *When* no switch has been touched, then the earlier one is switched off · *Then* only the earlier alarm is on and marked first; once it is off, the later one becomes first. The phone registers only alarms that are on

#### Iteration 2: Distribution engine

**US-7** As a user, I want my preparation split into blocks with time ranges, so that I can pick only today's.<br>
Status: ✅

- **AT-9** ✅ *Given* prep is a single value · *When* declaring "shower 12–18 min" · *Then* prep sd = (18 − 12) / 4 = 1.5

**US-8** As a user, I want to uncheck "wash hair" and get a later alarm, so that I don't wake up for something I skip.<br>
Status: ✅

- **AT-10** `[CORE]` ✅ (N10 not met) · *Given* an event with shower, hair and clothes blocks · *When* unchecking hair · *Then* the alarm moves later by that block and its line disappears

**US-9** As a commuter, I want to choose among transit, walk, bicycle and car routes, so that I decide whether avoiding a transfer is worth 4 minutes.<br>
Status: ✅ per-mode tabs; one car route for now

- **AT-11** ✅ *Given* route candidates for an event · *When* choosing "27 min, bus, 0 transfers" · *Then* the plan uses that route and 27 min; with no choice, the faster of transit and walking

**US-10** As a user, I want one tap per finished prep block, so that the app learns my pace.<br>
Status: ✅

- **AT-12** ✅ *Given* a morning session · *When* marking "shower" done · *Then* its duration and the slack at its start are uploaded

**US-11** As a user, I want tomorrow's alarm to fire even if the server or network is down, so that an outage can't make me late.<br>
Status: ✅

- **AT-13** `[CORE]` ✅ *Given* 3 registered alarms · *When* background sync can't reach the server · *Then* all 3 stay registered; only a retry is scheduled
- **AT-14** `[CORE]` ✅ *Given* an expired access token · *When* refresh fails with a 5xx or network error · *Then* the user stays signed in; only 400/401/403 sign out

**US-12** As a student, I want to import events from my device calendar, so that I don't type them twice.<br>
Status: ✅

- **AT-15** ✅ *Given* 5 device calendar events · *When* importing the same 2 twice · *Then* the second run reports `unchanged` and adds no rows

#### Iteration 3: Personalization and evaluation

**US-13** As a user, I want to see my probability of arriving on time, so that I judge the margin by a number.<br>
Status: 🚧 blank until travel variance is observed

- **AT-16** `[CORE]` ✅ *Given* an account with no observations · *When* opening the alarm screen · *Then* the probability is blank and marked "learning"; a 0–100 value appears only when prep and travel both have variance

**US-14** As a new user, I want a usable alarm on day one, so that I don't wait weeks for data.<br>
Status: ✅

- **AT-17** ✅ *Given* "shower 12–18" declared and 8 observations · *When* computing the alarm · *Then* observations weigh 8/(8+5) ≈ 0.62 and the declared range 0.38

**US-15** As a user deciding whether to trust the app, I want to see whether its promised on-time rate held, so that I know if I can sleep longer.<br>
Status: ✅

- **AT-18** `[CORE]` ✅ *Given* 90 days of events with arrivals · *When* opening the calibration report · *Then* each 0.05 τ bucket shows predicted vs. actual on-time rate, buckets under 3 samples are marked unreliable, and the verdict is calibrated / overconfident / conservative / insufficient
- **AT-21** `[CORE]` ❌ no fixed-buffer baseline yet · *Given* the same events planned personally and with a fixed buffer · *When* both reach a comparable on-time rate · *Then* the personal plans leave significantly less total slack

**US-16** As a chronically late user, I want my lateness broken into causes (woke late, prep ran over, left late), so that I know what to change.<br>
Status: 🚧 wake time not recorded

- **AT-19** ✅ *Given* a late event with a departure but no block observations · *When* opening the weekly report · *Then* `depart_late` is filled, `prep_over` is null (not 0), and the cause is picked only among measured terms
- **AT-25** ❌ *Given* a ringing alarm · *When* the user dismisses it · *Then* a `wake` observation with the dismissal time is queued and uploaded

**US-17** As a student, I want the fastest route from where I am and a warning when I fall behind, so that I still make the attendance call.<br>
Status: 🚧 live route (fastest for the chosen mode) and ETA only

- **AT-20** ❌ *Given* a morning session in progress · *When* a block finishes later than planned · *Then* the on-time probability is recomputed from the remaining blocks and a warning appears past a threshold

**US-18** As a student, I want a few wake-up options with their on-time probability (7:20 97% / 7:40 90%), so that I choose the trade-off instead of guessing.<br>
Status: 🚧 option cards built; until the server sends options, ⑤ explains why there are none

- **AT-28** ❌ *Given* an event whose preparation and travel times both have a spread · *When* opening ⑤ Risk choice · *Then* each option shows a wake-up time with its on-time probability, and choosing one saves it as that event's τ and moves the alarm to the matching time

**US-19** As a user who dislikes forms, I want to type "presentation at 9 tomorrow", so that one line creates the event.<br>
Status: ❌

- **AT-29** ❌ *Given* the line "presentation at 9 tomorrow" · *When* submitting it · *Then* a draft event titled "presentation" at 09:00 tomorrow with the presentation type is shown for confirmation before saving; when the parser is unsure (confidence < 0.7) the user confirms each field, and a place can only come from Kakao search results

#### Iteration 4: Group rooms and hardening

**US-20** As a friend in a group, I want each member to get their own alarm from one appointment, so that people farther away wake earlier.<br>
Status: ❌

- **AT-22** ❌ *Given* a 4-member room with a 0.9 group target · *When* fetching the room · *Then* each member's τ becomes 0.9^(1/4) ≈ 0.974 and their alarm is recomputed from their own origin

**US-21** As a group member, I want to know who should wake earlier, so that we don't all lose sleep.<br>
Status: ❌

- **AT-23** ❌ *Given* members with different on-time probabilities · *When* the group target isn't met · *Then* τ rises for the one member that costs the group the least total sleep

**US-22** As a phone user, I want to know which settings could silence my alarm, so that power saving doesn't make me late.<br>
Status: ❌ ⑯ shows only the location permission

- **AT-30** ❌ *Given* notifications, full-screen alarms or the battery-optimization exemption are not allowed · *When* opening ⑯ Settings · *Then* each setting that could silence the alarm is listed with its state and a shortcut to fix it

**US-23** As a user, I want the alarm to fire every day for a week on my own phone, so that one miss doesn't end my trust.<br>
Status: ❌

- **AT-24** `[CORE]` ❌ *Given* the app on a physical Galaxy phone · *When* 7 mornings in a row, covering locked screen, power saving, reboot and network loss · *Then* it fires every morning within 5 s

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
skipped; new items take the next free number (N38 onward). Some acceptance tests double as
checks: AT-24 (N1, N2), AT-13 (N3), AT-14 (N4), AT-8 (N7), AT-16 (N16).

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
| N24 | Per-user request limits: routes 120/h, static maps 120/h, live route 80/h, observation uploads 600/h; password check 600/min per IP | ✅ |
| N41 | Kakao calls per user stay bounded as users grow: listing events never triggers a computation; background route refresh covers at most 2 events per 15 min, only within 3 h of their alarm; the live route is fetched at most once a minute | ✅ |
| N42 | The static-map daily budget is counted exactly across server workers and survives redeploys | ❌ file counter per instance, reset on redeploy; needs a shared cache (e.g., Redis) or a paid plan |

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

### 6.5 Security and Privacy

| ID | Requirement | Status |
| --- | --- | --- |
| N19 | No movement traces: only the fix that decided a departure or arrival is stored | ✅ |
| N20 | No API keys in the app; the server proxies Kakao and real-time APIs | ✅ |
| N21 | Another user's data returns 404, not 403 | ✅ AT-2 |
| N22 | Passwords never appear in logs (masked in the app's HTTP log) | ✅ |
| N43 | Passwords have 8+ characters with letters and digits and aren't a common password, checked on the server; terms consent is stored with its time | ✅ AT-1 |
| N44 | Sessions use short-lived access tokens (30 min) renewed by a refresh token (14 days) | ✅ |
| N23 | Tokens are stored encrypted on the phone | ❌ plain SharedPreferences; required before release |
| N25 | Switching accounts never shows the previous user's local data | ✅ owner-stamped stores, audit tests |
| N26 | Test and QA data never mixes into learning | 🚧 emulator verification data is cleaned up, but shared-server QA accounts (`qa-ui-…`) stay and training doesn't exclude them yet |

### 6.6 Usability and Accessibility

| ID | Requirement | Status |
| --- | --- | --- |
| N28 | Every figure is labeled measured or fixed | ✅ |
| N29 | An unknown value says "learning", why, and what the user can do, never a made-up number | ✅ |
| N45 | Every failure tells the user what happened and what to do (7.3, 7.4) | 🚧 no in-app warning yet when notifications are denied; a failed route lookup can only be retried by adding the event again |
| N31 | Touch targets ≥ 48 dp, TalkBack labels | not reviewed |

### 6.7 Availability

| ID | Requirement | Status |
| --- | --- | --- |
| N38 | With the server or network down, registered alarms still ring and the event list and each alarm's reasoning still open from the last saved data, labeled with its age | ✅ offline cache |
| N39 | The shared server sleeps after 15 min idle (free plan). The first request wakes it within about a minute, and the app says it is waking the server | ✅ waking notice, retries |
| N30 | The running server version is visible (`/api/health`), and the app warns when the server is older than the app | ✅ |

### 6.8 AI Output Quality

| ID | Requirement | Status |
| --- | --- | --- |
| N13 | Prep prediction MAE ≤ 12 min global, ≤ 7 min personal after 2 weeks | not measured (Iteration 3) |
| N14 | Travel correction cuts MAE ≥ 20% vs. raw Kakao | not measured (Iteration 3) |
| N15 | Calibration gap ≤ 0.10 per τ bucket | 🚧 report built, data thin |
| N16 | No fabricated probability: null plus a reason when unknown | ✅ AT-16 |
| N18 | Same input → same alarm | ✅ fixed Monte Carlo seed |

### 6.9 Maintainability and Testability

| ID | Requirement | Status |
| --- | --- | --- |
| N32 | Backend tests run without a server or external calls | ✅ 795 tests, in-memory SQLite |
| N33 | App unit tests run without a device | ✅ 528 tests on the JVM |
| N34 | App–server field-name mismatches are caught in CI | ✅ contract check |
| N35 | Verification scripts never touch the team database | ✅ throwaway SQLite |
| N36 | CI passes without API keys (checks needing a key are skipped, not failed) | ✅ |
| N37 | New NOT NULL columns get a database default | ✅ `check_db_defaults.py` |

---

## 7. User Interface Requirements

The app's text is Korean. Button and message text is quoted as it appears, with an English
gloss in parentheses.

### 7.1 Wireframe

![Figma board, 2026-09-30](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-18/main/docs/figma-board.png)

Figma board as of 2026-09-30: 17 screens plus state variants. Columns are stages; frames
below a screen are its children. The board shows layouts; 7.2 shows how the screens connect
and which input moves between them, and 7.3 describes what each screen does, which inputs
it accepts and how it handles failures.

Screens in the app but not on the board yet are marked `*`: routine blocks, event blocks,
calendar import, morning progress and the full-screen alarm. Not built yet: ⑥ replan before
departure and ⑩ ⑪ group room and member detail. ⑦ replan in transit exists only as the
trip progress inside ④, and ⑨ detail report is merged into ⑧.

### 7.2 Screen transitions

Arrows are labeled with the user input that triggers them.

```mermaid
flowchart LR
  login["① Login"] -->|"tap Sign up"| signup["② Sign up"]
  signup -->|"tap Log in"| login
  login -->|"log in"| home["③ Home"]
  signup -->|"sign up"| home
  home -.->|"home or prep time not saved yet"| h14["⑭ Home address"]
  h14 -->|"save or later"| p15["⑮ Prep time"]
  p15 -->|"save or later"| home
  home -->|"tap + Add event"| add["⑫ Add event"]
  add -->|"tap Choose route"| route["⑬ Route choice"]
  route -->|"tap Use this route"| add
  add -->|"tap Map"| mapPick["⑰ Map pick"]
  h14 -->|"tap Map"| mapPick
  mapPick -->|"tap Choose this place"| add
  mapPick -->|"tap Choose this place"| h14
  add -->|"tap Add (saved)"| home
  home -->|"tap an event"| decision["④ Alarm decision"]
  decision -->|"tap Change lateness risk"| risk["⑤ Risk choice"]
  decision -->|"tap Choose this morning's tasks"| blocks["Event blocks *"]
  decision -->|"tap OK or Delete"| home
  home -->|"tap avatar"| settings["⑯ Settings"]
  settings -->|"tap Change home"| h14
  settings -->|"tap Change prep time"| p15
  settings -->|"tap Log out"| login
  home -->|"tap Weekly report"| report["⑧ Weekly report"]
  home -->|"tap Morning routine"| routine["Routine blocks *"]
  home -->|"tap Import from calendar"| cal["Calendar import *"]
  home -->|"tap Morning record card"| morning["Morning progress *"]
  alarm["Full-screen alarm *"] -->|"tap I'm up / Dismiss"| morning
  alarm -->|"tap Snooze 5 min"| alarm
```

**Key flows**

- **First run**: sign up (live password check, terms consent) → ⑭ home → ⑮ prep time →
  ③ → ⑫ add event → ⑬ pick a route → ④ the alarm and its reasoning
- **Morning**: full-screen alarm (only the day's first alarm unless others are switched
  on) → dismiss → one tap per prep block and GPS tracking → departure → fastest route for
  the chosen mode from the current position every minute → arrival (50 m for 2 min) → the
  result stays on screen
- **Trust check**: ③ → ⑧ on-time rate, slack, lateness causes, calibration verdict

### 7.3 Screens: functions, inputs and failure handling

**Sign-in and onboarding**

| Screen | What it does | User input and actions | Failure handling |
| --- | --- | --- | --- |
| ① Login 🚧 | Signs in with email and password. Shown at launch when no session is saved | Email and password. "로그인" (log in) is enabled only when both are filled → ③. "회원가입" (sign up) → ②. The Google and Kakao buttons only say "소셜 로그인은 아직 없음. 이메일로 로그인한다." (no social login yet, use email) | Wrong email or password: "이메일 또는 비밀번호가 올바르지 않다." (email or password is wrong). Server asleep: after 2 s, "서버를 깨우는 중… 최대 1분 걸림" (waking the server, up to 1 min) |
| ② Sign up ✅ | Creates an account | Email, nickname, password, password confirmation, terms consent. The rule card checks the password on the server while typing (8+ characters, letters and digits, not a common password), and the confirmation shows ✓ when it matches. "가입하고 시작하기" (sign up and start) is enabled only when every field is filled, the rules pass, the passwords match and the terms are agreed → ③, then ⑭ and ⑮. "로그인" → ① | A failing rule is marked on the card and the button stays disabled; if the check can't reach the server, its error shows and the button stays disabled. Email already registered or invalid: the server's reason under the form |
| ⑭ Home address ✅ | Sets the origin used for every alarm. Opens on first run, from the ③ banner, from ⑫ and from ⑯ | Search by road-name or lot-number address, or by place name ("검색"), then pick a result; sort by accuracy or distance; "지도" (map) → ⑰. "이 주소로 저장" (save this address) is enabled once a result is picked; "나중에 입력" (later) skips | No results: "검색 결과가 없음. 상호나 지번을 넣어 볼 것" (no results; try a business name or lot number). A location outside Korea is rejected by the server. If skipped, ③ shows the home banner and alarms stay `no_home` |
| ⑮ Prep time ✅ | Asks how long the user usually takes from waking to leaving; the starting value until observations exist | Minutes typed, ±5 buttons or preset chips; only 5–240 is accepted. "저장하고 시작하기" (save and start) is enabled only for a value in range; "나중에 입력" (later) skips | Out-of-range value: the button stays disabled. If skipped, the estimate uses 30 min and the question comes back at the next launch |

**Events and alarms**

| Screen | What it does | User input and actions | Failure handling |
| --- | --- | --- | --- |
| ③ Home ✅ | Upcoming events with their alarms; the next alarm on top | Tap an event or the next-alarm card → ④. Alarm switch per event: only the day's first alarm is on unless others are switched on. "+ 일정 추가" (add event) → ⑫. Avatar → ⑯. Cards: "아침 루틴 설정" (morning routine) → routine blocks, "캘린더에서 가져오기" (import from calendar), "주간 리포트" (weekly report) → ⑧, and "아침 기록 N개 남음" (N morning blocks left) → morning progress while a morning is under way | No home: banner "집 위치를 설정해야 알람이 계산됨" (set home to compute alarms) → ⑭. Offline: "오프라인 · 12분 전 정보" (offline, saved 12 min ago) shows the last saved data, registered alarms still ring, alarm switches can't be changed; tap to retry. Nothing saved and the load failed: "불러오지 못했음 · 눌러서 다시 시도" (couldn't load, tap to retry). An event without an alarm shows "알람 계산 불가" (alarm can't be computed); ④ gives the reason. Probability unknown: "정시 도착 확률 학습 중" (learning) |
| ⑫ Add event ✅ | Creates an event; the server computes its alarm right away | Title (required). Date picker (past dates can't be picked) and start time (AM/PM, hour, minute). Type, which sets τ ("선택 안 함" uses the profile default). Origin: home by default, or search, map or "📍 현재 위치 사용" (use current location). Destination: search or map. Route (optional): "경로 고르기" (choose route) needs an origin and a destination → ⑬; without a choice the server uses the fastest route. "일정 추가" (add) is enabled once the title is filled → ③ with "일정을 추가했습니다" (event added). Repeat and custom types show "준비 중" (coming soon) | No destination: saved, but ④ says travel can't be computed. A start time already past today: saved, but its alarm isn't registered. Current location unavailable: "현재 위치를 확인할 수 없음. 위치 권한과 GPS 를 확인하거나 직접 검색할 것" (check permission and GPS, or search) and the origin stays as it was. Changing the origin or destination drops the chosen route. Save failed (for example, a place outside Korea): the server's message, and the form keeps its values |
| ⑬ Route choice 🚧 | Kakao route candidates by mode: transit, walk, bicycle, car. Car alternatives, badges and route guides wait for the server | Mode tabs; tap a candidate to select it; "이 경로로 계산" (compute with this route) → back to ⑫ with the route set | Loading: "경로를 불러오는 중" (loading routes). Failed: "경로를 불러오지 못했음 · 눌러서 다시 시도" (couldn't load, tap to retry). No route at all: "경로를 찾지 못했다. 장소를 다시 확인한다." (no route found, check the place). A mode without a route says so; for short distances only walking routes are fetched |
| ⑰ Map pick ✅ | Picks a place on a map rendered by the server from Kakao static maps | Drag and pinch the map; "이 지역 재검색" (search this area); tap a numbered marker; "이 장소로 선택" (choose this place) → back to ⑫ or ⑭; current-location button; "카카오맵에서 평점·사진 보기" opens Kakao Map | Map image failed: the previous map stays with "탭하여 재시도" (tap to retry). No results in the area: "이 영역에는 결과가 없음. 지도를 옮기고 재검색할 것" (nothing here; move the map and search again) |
| ④ Alarm decision ✅ | The alarm time and how it was computed: prep, travel and buffer, each labeled measured or fixed, the τ used, the on-time probability, the route map (④-a) and, while moving, trip progress (④-b) | Once the alarm is computed: "확인" (OK) → ③, "지각 위험 바꾸기" (change lateness risk) → ⑤, "다시 계산" (recompute). Always: "이 아침 할 일 고르기" (choose this morning's tasks) → event blocks, and "일정 삭제" (delete event) → ③, with no confirmation step yet. Map: drag, pinch, recenter | When the alarm can't be computed, a card gives the reason and there is no recompute button. No home: "이동 시간을 구하려면 출발지가 필요함…" (an origin is needed); setting home on ③ computes it right away. No place: "일정에 장소가 없어서 이동 시간을 구할 수 없음…" (no place, so no travel time); events can't be edited yet, so delete and add it again with a place. Route lookup failed: "경로 조회가 실패했음…" (maybe no stops nearby or a temporary error); delete and add it again with another mode or place. Chosen route gone: "고른 경로가 없어져 다른 경로로 계산함…" (computed with another route; picking again is more accurate). Probability unknown: "정시 도착 확률 학습 중" with the reason and a next step. Offline: opens from the last saved data |
| ⑤ Risk choice 🚧 | Lets the user choose a lateness risk instead of a time | Read-only until options exist: the τ in use and why (event type), a progress bar for trip records ("실제 출발·도착 기록 0일 / 14일", fixed at 0 for now, not a live count), and what Safe, Normal and Gamble will mean. Back → ④ | No spread yet: "선택지를 만들려면 관측이 필요함" (options need observations) explains why there are no options |
| Event blocks * ✅ | Which routine blocks this event's morning needs | Check or uncheck blocks. "저장하고 알람 다시 계산" (save and recompute) is enabled once something changed ("바뀐 항목 없음", nothing changed, otherwise) and recomputes only this event | Save failed: the server's message, and the checks stay as edited |
| Routine blocks * ✅ | The morning routine as blocks with a min–max range. Editing a block doesn't move alarms already computed; "다시 계산" on ④ applies it | "항목 추가" (add item), or tap a block to edit: name (required, ≤ 40 characters, unique), min and max minutes (0–480, max ≥ min), drop cost ("없음 / 작음 / 보통 / 큼 / 불가", none to impossible), "병렬로 진행 가능" (can overlap other blocks), "새 일정에 기본 포함" (included in new events). "저장" (save); "항목 삭제" (delete; the block's observations go too) | An invalid field shows its reason under the field, e.g. "이름을 입력해야 한다." (name required) or "최대가 최소보다 작을 수 없다." (max can't be below min); a duplicate name shows the server's reason. Blocks whose measured time falls outside their range are flagged: "실측이 신고 범위를 벗어난 항목 N개" (N blocks outside their range) |
| Calendar import * ✅ | Imports timed events from the device calendar for the next 2 weeks | "권한 허용하기" (allow) for the calendar permission; pick events (already imported ones start unchecked); "N건 가져오기" (import N) is enabled once one is picked → ③ with the result | No permission: a card explains that the app only reads the calendar and that events can be added by hand. Nothing to import: "가져올 일정이 없음" (all-day events are excluded). Load failed: "불러오지 못했음 · 눌러서 다시 시도". Events whose place isn't found are imported without an alarm |

**Morning**

| Screen | What it does | User input and actions | Failure handling |
| --- | --- | --- | --- |
| Full-screen alarm * ✅ emulator | Rings at the alarm time over the lock screen | "일어났음 · 이동 기록 시작" (I'm up, start trip recording) starts tracking; it reads "알람 해제" (dismiss) when tracking can't start (no location permission, or neither home nor destination is known). Either way → morning progress if routine blocks exist. "5분 뒤 다시" (snooze 5 min), noting "미루면 도착 확률이 그만큼 떨어진다" (snoozing lowers the on-time chance) | No response: the sound stops after 5 min. Notifications or full-screen alarms not allowed: the alarm may not open full screen, and there is no in-app warning yet. Location not allowed: tracking doesn't start |
| Morning progress * ✅ | One tap per finished prep block records its duration and the slack at its start | Tap a block when it is done; "마지막 기록 되돌리기" (undo the last record; on screen only, uploaded records stay); "기록 끝내기" (finish; blocks not done aren't recorded) | No network: records stay queued and upload when online. Departure time unknown: "출발 시각을 계산하지 못했음" (slack can't be shown, but records are kept) |
| Trip progress (in ④) 🚧 | While moving: progress along the route, ETA and a lateness color, with the fastest route for the chosen mode from the current position, refreshed every minute | Map gestures only | At the destination, the tracking notification says "도착 확인 중" (confirming arrival) with a stay timer; stay within 50 m for 2 min. Off the planned route: no lateness outlook is shown |

**Report and settings**

| Screen | What it does | User input and actions | Failure handling |
| --- | --- | --- | --- |
| ⑧ Weekly report 🚧 | On-time rate, slack, lateness causes and the calibration verdict for one week (⑨ merged in) | Previous and next week; back → ③ | Load failed: tap to retry. τ buckets with fewer than 3 samples are marked unreliable |
| ⑯ Settings ✅ | Changes home and usual prep time and shows the device status | "집 주소 변경" (change home) → ⑭; "평소 준비 시간 변경" (change prep time) → ⑮; "로그아웃" (log out) → ①, which clears this account's data on the device | Status lines: events, registered alarms and the next one, alarms not computed, "위치 권한: 없음 · 출발·도착이 기록되지 않음" (no location permission, trips aren't recorded) and "올리지 못한 이동 기록 N건" (N trip records not uploaded) |

### 7.4 Failures on any screen

| Situation | What the app shows | What the user does |
| --- | --- | --- |
| Server asleep (idle 15+ min) | Login says it is waking the server; read requests retry for up to about a minute | Wait, then try again if it still fails |
| No network | Home and ④ open from the last saved data with its age; registered alarms still ring. Saving needs the server: "서버에 연결할 수 없다. 네트워크와 서버 상태를 확인한다." (can't reach the server) | Reconnect, then redo the change |
| Session expired (refresh token rejected) | Back to the login screen | Sign in again |
| Too many requests | The server's message; routine screens say "요청이 너무 잦다. 잠시 후 다시 시도한다." (too many requests, try again shortly) | Wait a moment |
| Server older than the app | Home's error adds a note that the server is behind | The team redeploys the server |
| Notifications denied | The alarm may not open full screen; no in-app warning yet | Allow notifications, and full-screen alarms on Android 14+ |
| Location denied | ⑯ shows it; tracking doesn't start, so trips aren't recorded | Allow precise location |
| Uploads pending | ⑯: "올리지 못한 이동 기록 N건"; they retry when online | Nothing to redo |
