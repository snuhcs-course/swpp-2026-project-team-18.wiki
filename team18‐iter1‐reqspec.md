# JustInTime — Requirements & Specifications

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-09-30 | Iteration 1. Based on the revised proposal (09/25) and the app as of 0.9.0 |
| 1.1 | 2026-10-07 | Updated to 0.10.0 (`main` `0682182`): sign-up checks, per-event alarm switch, per-mode route tabs, address search. Added US-26 and AT-27 |
| 1.2 | 2026-10-07 | Add details for Customer and Competitive Landscape section |

Status: ✅ done · 🚧 partial · ❌ not started

---

## 1. Abstract

A normal alarm asks for a clock time, so the user has to add up preparation, travel and
a safety margin in their head, and people misjudge all three. JustInTime asks instead
how sure the user wants to be of arriving on time — τ, e.g. 0.90 for a class, 0.99 for
an exam — and works backwards from the event:

```
alarm = event start − 10-min buffer − τ-quantile of (preparation + travel)
```

Travel comes from Kakao routes, corrected by the user's own trips. Preparation is
learned from one tap per finished routine block. The app shows how each alarm was
derived, labels every figure as measured or fixed, and later reports whether the
promised on-time rate held. Without evidence it leaves a value blank instead of filling
in a plausible number.

## 2. Customer

| | Who | Pain |
| --- | --- | --- |
| U1 | Students with irregular schedules | Class times change daily, so one fixed alarm is too early or too late |
| U2 | Chronically late commuters | Underestimate the time they need |
| U3 | Over-bufferers | Wake an hour early "just in case" and lose sleep every day |
| U4 | Friends meeting at one place | One late member breaks the plan (Iteration 4) |
| U5 | Anyone who want to automatize their morning alarms | Feels frustration calculating when to set an alarm every day |

Primary: U1 and U3.

## 3. Competitive Landscape

| | Arrive-type apps(e.g. Arrive) | Alarmy | Google Calendar "time to leave" | **JustInTime** |
| --- | --- | --- | --- | --- |
| User decides | destination, prep, buffer | wake time | — | **lateness risk τ** |
| Travel time | live traffic | — | live traffic | Kakao route × personal correction |
| Prep time | fixed input | — | — | **learned per block** |
| Safety margin | fixed minutes | — | fixed | **τ-quantile** |
| Shows reasoning | partly | no | no | every item, measured or fixed |
| Checks its own predictions | no | no | no | **calibration report** |

Not claimed as new: backward calculation, live traffic, wake-up missions. Our claims are
that (1) the margin is a probability, not minutes, (2) personal preparation time is
learned, and (3) predictions are checked after the fact and shown to the user.

---

## 4. Functional Requirements

**Iteration 1 goal** — one flow end to end: sign in → add an event → the server computes
the alarm → the alarm fires → departure and arrival land in the server DB. Done on the
emulator as of 0.10.0, including an automated run through the real UI (`qa/demo/run.py`).

### 4.1 User stories

*Iter* is the planned iteration. The code is ahead of the plan in places. IDs are never
reused; new stories take the next free number.

| ID | User story | Iter | Status |
| --- | --- | --- | --- |
| US-1 | As a user, I want to sign in with email and password, so that my alarm data stays mine | 1 | 🚧 email only; the server checks the password rules and requires terms consent |
| US-2 | As a new user, I want to set my home and usual prep time once, so that I don't enter them per event | 1 | ✅ |
| US-3 | As a student, I want to add an event with time, category, destination and route, so that I get an alarm right away | 1 | 🚧 a saved event can't be edited |
| US-4 | As an over-bufferer, I want the alarm broken into prep, travel and buffer, so that I can trust it and sleep longer | 1 | ✅ |
| US-5 | As a user, I want the alarm to fire on a locked screen and after a reboot, so that I can fall asleep trusting it | 1 | ✅ emulator |
| US-6 | As a user, I want departure and arrival recorded automatically, so that predictions improve without daily input | 1 | ✅ |
| US-7 | As a user, I want my preparation split into blocks with time ranges, so that I can pick only today's | 2 | ✅ |
| US-8 | As a user, I want to uncheck "wash hair" and get a later alarm, so that I don't wake up for something I skip | 2 | ✅ |
| US-9 | As a commuter, I want to choose among transit, walk, bicycle and car routes, so that I decide whether avoiding a transfer is worth 4 minutes | 2 | ✅ per-mode tabs; one car route for now |
| US-10 | As a user, I want one tap per finished prep block, so that the app learns my pace | 2 | ✅ |
| US-11 | As a user, I want tomorrow's alarm to fire even if the server or network is down, so that an outage can't make me late | 2 | ✅ |
| US-12 | As a student, I want to import events from my device calendar, so that I don't type them twice | 2 | ✅ |
| US-13 | As a user, I want to see my probability of arriving on time, so that I judge the margin by a number | 3 | 🚧 blank until travel variance is observed |
| US-14 | As a new user, I want a usable alarm on day one, so that I don't wait weeks for data | 3 | ✅ |
| US-15 | As a user deciding whether to trust the app, I want to see whether its promised on-time rate held, so that I know if I can sleep longer | 3 | ✅ |
| US-16 | As a chronically late user, I want my lateness broken into causes (woke late, prep ran over, left late), so that I know what to change | 3 | 🚧 wake time not recorded |
| US-17 | As a student, I want the fastest route from where I am and a warning when I fall behind, so that I still make the attendance call | 3 | 🚧 live route and ETA only |
| US-18 | As a student, I want a few wake-up options with their on-time probability (7:20 97% / 7:40 90%), so that I choose the trade-off instead of guessing | 3 | 🚧 option cards built; waits for the server options API |
| US-19 | As a user who dislikes forms, I want to type "presentation at 9 tomorrow", so that one line creates the event | 3 | ❌ |
| US-20 | As a friend in a group, I want each member to get their own alarm from one appointment, so that people farther away wake earlier | 4 | ❌ |
| US-21 | As a group member, I want to know who should wake earlier, so that we don't all lose sleep | 4 | ❌ |
| US-22 | As a phone user, I want to know which settings could silence my alarm, so that power saving doesn't make me late | 4 | ❌ |
| US-23 | As a user, I want the alarm to fire every day for a week on my own phone, so that one miss doesn't end my trust | 4 | ❌ |
| US-24 | As the team, we want on-time rate and sleep change from real use, so that our claim rests on data | 5 | ❌ |
| US-25 | As a beta tester, I want to use this as my real alarm for a week, so that I can judge whether to trust it | 5 | ❌ |
| US-26 | As a student with several events a day, I want only the first one to wake me unless I turn others on, so that later events don't wake me again | 1 | ✅ |

### 4.2 Acceptance tests

`[CORE]` tests are frozen after Iteration 3.

| AT | US | Given | When | Then | Status |
| --- | --- | --- | --- | --- | --- |
| AT-1 | 1 | an unused email | signing up | 201 with a JWT pair and a profile, and the consent time is stored; a reused email, no terms consent, or a password that fails the rules (8+ characters, letters and digits) → 400 | ✅ |
| AT-2 `[CORE]` | 1 | user A's event | user B requests it by id | **404, not 403** — 403 would reveal that the id exists | ✅ |
| AT-3 | 2 | an account with no home | opening Home | a banner asks for a home and plans stay `no_home`; saving a home recomputes them | ✅ |
| AT-4 | 3 | a home is set | creating an event with a place | the response carries its `alarm_plan`; without a place the status is `no_place` and no time is invented | ✅ |
| AT-5 `[CORE]` | 4 | prep 30 + travel 27 + buffer 10 for a 14:30 event | opening the alarm screen | the alarm is 13:23, prep + travel + buffer = start − alarm exactly, and each item is labeled measured or fixed | ✅ |
| AT-6 `[CORE]` | 5 | a registered alarm and a locked screen | the time comes, also after a reboot without opening the app | the full-screen alarm shows at the same absolute time | ✅ emulator |
| AT-7 `[CORE]` | 6 | tracking started at dismissal | 2 fixes in a row are ≥ 150 m from home (or the user keeps moving), then the user stays within 50 m of the destination for 2 min | departure and arrival are uploaded, tracking stops, and the arrival stays on screen | ✅ emulator |
| AT-8 | 6 | an upload that was cut off | it is resent with the same `client_uuid` | `{accepted: 0, duplicated: 1}`, no new row | ✅ |
| AT-9 | 7 | prep is a single value | declaring "shower 12–18 min" | prep sd = (18 − 12) / 4 = 1.5 | ✅ |
| AT-10 `[CORE]` | 8 | an event with shower, hair and clothes blocks | unchecking hair | the alarm moves later by that block and its line disappears | ✅ (N10 not met) |
| AT-11 | 9 | route candidates for an event | choosing "27 min, bus, 0 transfers" | the plan uses that route and 27 min; with no choice, the faster of transit and walking | ✅ |
| AT-12 | 10 | a morning session | marking "shower" done | its duration and the slack at its start are uploaded | ✅ |
| AT-13 `[CORE]` | 11 | 3 registered alarms | background sync can't reach the server | all 3 stay registered; only a retry is scheduled | ✅ |
| AT-14 `[CORE]` | 11 | an expired access token | refresh fails with a 5xx or network error | the user stays signed in; only 400/401/403 sign out | ✅ |
| AT-15 | 12 | 5 device calendar events | importing the same 2 twice | the second run reports `unchanged` and adds no rows | ✅ |
| AT-16 `[CORE]` | 13 | an account with no observations | opening the alarm screen | the probability is blank and marked "learning"; a 0–100 value appears only when prep and travel both have variance | ✅ |
| AT-17 | 14 | "shower 12–18" declared and 8 observations | computing the alarm | observations weigh 8/(8+5) ≈ 0.62 and the declared range 0.38 | ✅ |
| AT-18 `[CORE]` | 15 | 90 days of events with arrivals | opening the calibration report | each 0.05 τ bucket shows predicted vs. actual on-time rate, buckets under 3 samples are marked unreliable, and the verdict is calibrated / overconfident / conservative / insufficient | ✅ |
| AT-19 | 16 | a late event with a departure but no block observations | opening the weekly report | `depart_late` is filled, `prep_over` is null (not 0), and the cause is picked only among measured terms | ✅ |
| AT-20 | 17 | a morning session in progress | a block finishes later than planned | the on-time probability is recomputed from the remaining blocks and a warning appears past a threshold | ❌ |
| AT-21 `[CORE]` | 15 | the same events planned personally and with a fixed buffer | both reach a comparable on-time rate | the personal plans leave significantly less total slack | ❌ no fixed-buffer baseline yet |
| AT-22 | 20 | a 4-member room with a 0.9 group target | fetching the room | each member's τ becomes 0.9^(1/4) ≈ 0.974 and their alarm is recomputed from their own origin | ❌ |
| AT-23 | 21 | members with different on-time probabilities | the group target isn't met | τ rises for the one member that costs the group the least total sleep | ❌ |
| AT-24 `[CORE]` | 23 | the app on a physical Galaxy phone | 7 mornings in a row, covering locked screen, power saving, reboot and network loss | it fires every morning within 5 s | ❌ |
| AT-25 | 16 | a ringing alarm | the user dismisses it | a `wake` observation with the dismissal time is queued and uploaded | ❌ |
| AT-26 | 3 | a saved event | changing its time, place or route in the app | the server recomputes and the new alarm replaces the old one | ❌ server `PATCH` ready |
| AT-27 | 26 | two events on the same day, both with computed alarms | no switch has been touched, then the earlier one is switched off | only the earlier alarm is on and marked first; once it is off, the later one becomes first. The phone registers only alarms that are on | ✅ |

---

## 5. Non-functional Requirements

| ID | Requirement | Status |
| --- | --- | --- |
| N1 | No missed alarms in 30 days | ❌ unverified, needs AT-24 |
| N2 | Fires within 5 s of the set time | ❌ unverified |
| N3 | Registered alarms survive a server outage | ✅ AT-13 |
| N4 | A network outage never signs the user out | ✅ AT-14 |
| N5 | Alarms re-register after reboot, app update and clock change | ✅ emulator |
| N7 | Resent uploads add no rows | ✅ AT-8 |
| N8 | Alarm computation p95 < 300 ms | not measured |
| N10 | Block toggle updates the alarm within 100 ms (perceived) | ❌ server round trip plus a Kakao call |
| N11 | Battery use ≤ 3% per day | not measured |
| N12 | ≤ 900 Kakao calls per day per API (free quota 1,000) | 🚧 enforced for static maps only |
| N13 | Prep prediction MAE ≤ 12 min global, ≤ 7 min personal after 2 weeks | not measured (Iteration 3) |
| N14 | Travel correction cuts MAE ≥ 20% vs. raw Kakao | not measured (Iteration 3) |
| N15 | Calibration gap ≤ 0.10 per τ bucket | 🚧 report built, data thin |
| N16 | No fabricated probability — null plus a reason when unknown | ✅ AT-16 |
| N18 | Same input → same alarm | ✅ fixed Monte Carlo seed |
| N19 | No movement traces — only the fix that decided a departure or arrival | ✅ |
| N20 | No API keys in the app — the server proxies Kakao and real-time APIs | ✅ |
| N21 | Another user's data returns 404, not 403 | ✅ AT-2 |
| N23 | Tokens stored encrypted | ❌ plain SharedPreferences, required before release |
| N28 | Every figure labeled measured or fixed | ✅ |
| N31 | Touch targets ≥ 48 dp, TalkBack labels | not reviewed |

---

## 6. User Interface Requirements

![Figma board, 2026-09-30](https://raw.githubusercontent.com/snuhcs-course/swpp-2026-project-team-18/main/docs/figma-board.png)

Figma board as of 2026-09-30: 17 screens plus state variants. Columns are stages;
frames below a screen are its children.

### 6.1 Screens

| # | Screen | Status |
| --- | --- | --- |
| ① ② | Login · Sign up | 🚧 email only; live password check and terms consent; the social buttons show a notice |
| ③ | Home — upcoming events, their alarms and an alarm switch for each | ✅ |
| ④ | Alarm decision — reasoning, progress bar (④-b), route map (④-a) | ✅ |
| ⑤ | Risk choice — wake-up options with probabilities | 🚧 option cards built; shows a notice until the server sends options |
| ⑥ | Replan before departure | ❌ |
| ⑦ | Replan in transit | 🚧 live route, ETA and lateness colors only |
| ⑧ ⑨ | Weekly report · Detail report | 🚧 ⑨ merged into ⑧ |
| ⑩ ⑪ | Group room · Member detail | ❌ |
| ⑫ | Add event (⑫-a input states) | ✅ date and time pickers; repeat and custom categories show "coming soon" |
| ⑬ | Route choice by mode (⑬-a car · ⑬-b all · ⑬-c walk · ⑬-d bicycle) | 🚧 mode tabs work; car alternatives, badges and route guides wait for the server |
| ⑭ ⑮ | Home address · Prep time — onboarding, also reachable from ⑯ | ✅ home accepts road-name and lot-number addresses |
| ⑯ | Settings | ✅ |
| ⑰ | Map pick · search results (⑰-a) | ✅ |

In the app but not on the board yet (marked `*` below): routine block editor, per-event
block selection, calendar import, morning progress, full-screen alarm.

### 6.2 Screen transitions

```mermaid
flowchart LR
  auth["① Login / ② Sign up"] -->|first run| h14["⑭ Home address"]
  h14 --> p15["⑮ Prep time"] --> home["③ Home"]
  auth --> home
  home --> add["⑫ Add event"]
  add --> route["⑬ Route choice"]
  add --> mapPick["⑰ Map pick"]
  route --> mapPick
  h14 --> mapPick
  home --> decision["④ Alarm decision"]
  decision --> risk["⑤ Risk choice"]
  decision --> blocks["Event blocks *"]
  home --> settings["⑯ Settings"]
  settings --> h14
  settings --> p15
  home --> report["⑧ Weekly report"]
  home --> routine["Routine blocks *"]
  home --> cal["Calendar import *"]
  home --> morning["Morning progress *"]
  alarm["Full-screen alarm *"] -->|dismiss| morning
```

### 6.3 Key flows

- **First run** — sign up (live password check, terms consent) → ⑭ home → ⑮ prep time →
  ③ → ⑫ add event → ⑬ pick a route → ④ the alarm and its reasoning
- **Morning** — full-screen alarm (only the day's first alarm unless others are switched
  on) → dismiss → one tap per prep block and GPS tracking → departure → fastest route
  from the current position every minute → arrival (50 m for 2 min) → the result stays
  on screen
- **Trust check** — ③ → ⑧ on-time rate, slack, lateness causes, calibration verdict
