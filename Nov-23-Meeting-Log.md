## Agenda: Iteration 5 plan: UAT cycle 2 feedback, ONE store location handling, remaining work by owner

* Status
  * Server 0.22.0 is deployed (`/api/health` reports `0.22.0`, 11-22). The app side that reads its new values (wheel-time probability table, `samples_needed`, `preferred_match`, route times for `arrive_by`, prep margin of a user-set alarm) is done on `front-iter4` and not committed yet.
  * The app is registered on ONE store and shows "검증완료" (verified).

* UAT cycle 2 feedback (not in the remaining-work list yet)
  * "집이 어디인가요?" (home setup)
    * After tapping 집 there is no visible next button; it took a long time to find it by scrolling. The same happens on the route confirmation screen.
    * Back goes straight to the home screen, so the user could not get back to the setup screens. Back should return to the previous setup step.
  * Event edit: the save button should be reachable without scrolling.
  * Morning routine: when does the routine setup screen appear? An "add routine" button on the home screen would help.
  * Quick select: the three options often show nearly the same probability. Suggest offering times that are far enough apart to differ.
  * "추천 시각으로 되돌리기" went back to 빠듯하게, not to the recommended option. Possibly because 빠듯하게 had been chosen before; needs checking.
  * Routes should consider fare (from 서울대입구 to building 220 the app suggested bus 3500).
  * Tapping 도착했어요 somewhere other than the planned destination gave no report. What counts as completing an event (arriving at the destination)?
  * The trip tab could go; put its UI inside the alarm detail page instead, and remove what is not needed from that page.
  * The report is liked.
  * Alarm detail page: the information added for trust feels unnecessary, and boxes read better than text.

* ONE store: location information (P0)
  * We were told that processing location on the server needs a location-based service business filing (after business registration) or on-device processing.
  * Departure and arrival are decided on the phone, but phone GPS coordinates reach the server:
    * `POST /api/observations/batch`: the point of each departure and arrival decision (at most 2 per event), stored in `TripObservation` and never deleted.
    * `POST /api/routes/live`: the current position about every minute during a trip and once before leaving, used for a Kakao route lookup and not stored.
    * `GET /api/places/reverse`: the 현재 위치 button for the origin, which is then saved as the event's origin.
    * `GET /api/places/search`: sorting by the phone's last known position.
  * Addresses the user searches and picks (destination, home, saved homes) are input, not positioning.
  * Action: the PM asks ONE store (상품 검증) whether each of these needs the filing, and whether removing the stored departure/arrival coordinates is required. Keep the answer as evidence.
  * Prepared regardless of the answer: send departure/arrival results without `lat`/`lng` (app) and drop the `obs_gps_has_location` constraint and the stored coordinates (server, shipped together). Learning, reports and recompute do not read these coordinates.
  * Depending on the answer: turn off `routes/live` (mid-trip alternative route and pre-departure check), remove the 현재 위치 origin button, sort place search by the chosen origin or home.

* Group feature (promise room), minimal scope by 12-04
  * 2-1 Scope: create a room, join by invite code, one promise (place, time, group target probability), an alarm per member. No chat and no proposals to move the time. (PM)
  * 2-2 Redraw Figma ⑩ for the current tab structure; entry from Home or Me. (PM, FE)
  * 2-3 Server `rooms` app: `Room`, `RoomMember`, invite code, the promise as a personal `Event` per member (own origin, route, prep). (BE)
  * 2-4 AT-22: n members, group target 0.9 → each τ = 0.9^(1/n) (≈ 0.974 for 4), recompute alarms. (BE)
  * 2-5 AT-23: if the group target is missed, raise the τ of the one member with the least total sleep loss (one greedy step). (BE)
  * 2-6 App: room list, create, join by code, room screen (wake time per member, who must get up earlier). (FE)
  * 2-7 Tests: pytest (τ split, greedy pick, 404 for other rooms' members), app mapping/logic JVM tests, one device test. (BE, FE)
  * 2-8 Privacy: other members see only nickname and wake time, never home coordinates or routes (add a line to requirement 6.5). (BE, PM)

* After UAT
  * Fill the UAT sheet with results and evidence; list the acceptance criteria met, not met and to improve.
  * Summarize key findings and follow-ups in the Testing Documentation, update the schedule, and include the sheet in the Iteration 4 submission.

* US / AT not covered
  * P1: US-25 / AT-32 signed APK and install guide, setup to first alarm without dev tools (FE, PM); US-15 / AT-21 `[CORE]` personalized plan vs fixed-buffer baseline (BE).
  * P2: US-16 "woke up late" as a lateness cause (BE, FE); US-19 / AT-29 one-line natural-language input, build or drop (PM decides); US-32 / AT-48 daily job closing open trips (BE); US-36 / AT-58 trip progress drawn in the trip tab (FE).
  * P3: US-17 / AT-20 re-estimate and warn when a morning block runs late, or document as out of scope (BE, FE); US-9 several car routes (BE-8) and documenting the Kakao timetable limit (BE); US-45 / AT-72 renaming a saved home (FE).
  * Screens that drifted from the AT text: restore a short source line on ④ for prep/travel measured vs fixed and the travel correction count (AT-5 `[CORE]`, AT-34); a short grey reason line with "i" when the probability is unknown (AT-16 `[CORE]`); restore the "AI 요약" label (AT-35); revise AT-38 for the new report tab (PM); document the 100 ms limit (AT-10, PM).

* Non-functional requirements not yet ✅
  * P0: N1 no missed alarms (7-day device run + beta week alarm logs instead of 30 days) and N2 ringing within 5 s, from the same run. (FE, PM)
  * P1: N8 / N9 p95 of alarm calculation and route lookup from `ApiRequestLog` (no route cache, so revise the cache condition) (BE); N11 battery ≤ 3 %/day on one device (FE); N13 / N14 prep MAE and travel correction gain from beta data (BE); N26 keep QA accounts out of learning before the beta numbers (BE); N28 / N29 with AT-5 / AT-16 above (FE).
  * P2: N15 τ-bucket calibration after the beta (BE, PM); N31 48 dp touch targets and TalkBack labels, Accessibility Scanner on 5 screens (FE); N45 home banner when notifications are off (FE); N51 daily job closing open trips (BE); N52 refresh token rotation once all beta builds are new (BE); N34 contract checks for the 0.21 / 0.22 APIs (BE).
  * P3: N10, N12 / N42 and N53 documented as limits or closed as not needed. (PM, BE)
  * Built but not verified end to end: N54 login lock, N55 rate limits (429), N57 confirmed alarm stability, N58 learning reset, N59 inquiry storage, N56 해요체 (DRF default error messages are still 합니다체; BE changes them in the common error handler).

* Test coverage
  * ViewModel 7.3 % → 30 %, Platform 13.2 % → 30 %.

* Usability (HE) left
  * P0: `HelpFaq.kt:112` still names the old button "지각 위험 바꾸기". (FE)
  * P1: remaining developer tone and τ symbols (H2-1, FE); whether ④ gets a "확인 전" mark and confirm button for a recomputed alarm (H2-3, PM decides, then FE).
  * P2: apply the four `JitButton` levels to the remaining screens (H2-6); route bar legend or color guide (H2-10); crowded screens, decided after the cycle 2 results (H2-2). (FE)
  * P3: predictive back preview (H2-7). (FE)

* Device test: 7 consecutive days of alarms on a real phone (AT-24), also the evidence for N1, N2 and N11.

* Weekly report evaluation
  * S-3 evaluation set of 35+ weekly summary cases with an `eval_weekly_summary` command, criteria and set in the same commit before the first run; add thin-week cases now that 0.22.0 is deployed. (BE)
  * Human rating of 10 summaries (1–5, target mean ≥ 4.0) by the two who did not build the set.
  * Learning vs baseline on a fixed set of mornings (MAE, on-time rate, spare minutes), together with AT-21. (BE)
  * Results go to Testing Iteration 5 section 5 with the model, `PROMPT_VERSION` and commit. (PM)

* Beta test preparation
  * S-4 key event counts per day and app version (users, sign-ups, events added, alarms rung / dismissed / snoozed, departures and arrivals, alarm time changes, report views, 5xx rate).
  * S-6 beta summary (= AT-31): on-time rate and sleep change per user and week, snoozes, prep and travel prediction error (N13, N14).

* Refactoring
  * Split `HomeViewModel` (Home, Trip, AlarmDecision + sheet, EventEditor + route, Me + settings) with an Observer on repository changes; move direct `ApiClient` calls into repositories with interfaces; decide Hilt vs a manual `AppContainer`. (FE)
  * Strategy for the prep estimator, Chain of Responsibility for the alarm decision pipeline, Factory for replanning alternatives. (BE)
  * Document the existing Strategy / Adapter in the summary choice and DTO mapping. (PM)
  * Accessibility: 56 icons with `contentDescription = null`, contrast, 48 dp targets, terms text 11 sp → 12 sp or more. (FE)
  * Measure coverage again after the refactoring and fill the gaps.
