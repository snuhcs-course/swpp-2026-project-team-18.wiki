# AI Collaboration Report — Iteration 5 — Prompt Log

Prompts for [AI Collaboration Report — Iteration 5](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-5),
quoted verbatim as Kim Sooyeon sent them to Claude in the project threads (sections 1–5), with an
English gloss. Times are KST. Outputs are summarized with where to check them: the commits and wiki
revisions named in each entry. Kim Jinho's and Park Junha's prompts follow from section 6.

---

## 1. [11-21 22:58 → 11-22 13:14] Remaining work, E2E and coverage

> "이제 iteration 5에 도달했어. 이제 마지막 iteration이야. 내가 PM이야. wiki에 있는 문서들 참고해서 남은 작업 정리해줘. 웬만해서는 AT/US 다 커버됐으면 좋겠어. coverage도 고려해야 할 거야."
> (We've reached Iteration 5, the last one. I'm the PM. List the remaining work from the wiki documents. I'd like every AT/US covered if possible. Coverage has to be considered too.)

- **Output:** every US, AT and non-functional requirement not yet ✅, with owner, priority and size;
  later split by owner (`docs/iter5/remaining-work.md`).

> "non-functional requirements 잘 반영됐는지도 확인해야 하지 않나?" … "E2E 스크립트 실행해"
> (Shouldn't we also check that the non-functional requirements are met? … Run the E2E script.)

- **Output:** a 33-step phone checklist and `qa/e2e-iter5/check_e2e_iter5.py` (standard library
  only), tested on a local replay server and then run once from the PC against the shared server:
  55 passed, 11 failed, 1 skipped. Nine failures: the server was still 0.21.0. Two were real: no
  `Retry-After` on the 423 lock response, two DRF default messages in 합니다체. A non-functional
  review of 24 items went into Requirements 4.4 (`cbe8fe8`).

> "Platform 로직 분리 테스트와 AuthViewModel 테스트를 시작하라" … "커밋하고 올리는 것도 하자. 대신 브랜치는 바로 메인에 올려줘." →
> "허용할 건데, main 말고 front-iter4에 올리자."
> (Start the Platform logic-split tests and the AuthViewModel tests … Let's commit and push too, but
> straight to main → I'll allow it, but not main; let's push to front-iter4.)

- **Output:** six commits on `front-iter4` (`becce81` alarm, `09c0a67` sensing, `d8778e1`
  background, `21dcfa6` calendar, `ad9e3de` reminder, `c65e417` auth): decisions moved into plain
  functions, a test-only constructor for `AuthViewModel`, 147 new tests, 1,599 passing, lint 0.
  Platform 13.2% → 40.8%, ViewModel 7.3% → 14.1%, overall 26.0% → 30.1%.
- **Decided by Kim Sooyeon:** the branch (`front-iter4`, to avoid conflicts with the app owner's
  changes); the PR text came as `plans/iteration-5/pr-coverage.md` for her to open, since the cloud
  session could not.

## 2. [11-22 19:51 · 11-23 20:08 → 21:30] Location data and the ONE store inquiry; UAT cycle-2 APK

> "JustInTime팀 혹시 위치서비스 처리 서버에서 하나요? 아니면 기기내에서 처리가 가능한가요? …" 이렇다는데, 출발/도착 판정은 기기에서 하는데 측위한 좌표가 서버로 가서 온디바이스 처리를 해야할 것 같대
> (Forwarding a question: does the team process location on the server or on the device? … They
> say departure and arrival are judged on the device, but the measured coordinates go to the server,
> so it seems we need on-device processing.)

- **Output:** four places where coordinates leave the phone; only the event's departure and
  arrival points are stored. Removing them loses no feature but needs a server change first.
  A draft inquiry to ONE store.

> "1번 내용은 반드시 수정해야 하는 거야?" … "아니 1번도 제거 안 하면 안 되냐는 걸 물어봐야지" (11-23 20:45 – 20:47)
> (Does #1 have to be changed? … No, we should ask whether we can keep #1 without removing it.)

- **Decided by Kim Sooyeon:** the question added; she sent the inquiry herself. Nov 23 meeting log
  (`6c35d74`, `fd9964f`).

> "현재 main코드 기반으로 만든 apk였으면 좋겠는데 어느 경로에 있어/" … "음? 이미 커밋되어 있는 거 아니야? 아 stash되어 있나?" (11-23 21:01 – 21:07)
> (I'd like an APK built from the current main code; where is it? … Huh? Isn't it already committed? Oh, is it stashed?)

- **What went wrong:** the AI said `main` was the old 0.16.0 and the changes were uncommitted.
  `main` had moved to `10cbd5a`. "제가 틀렸어요"; the APK was rebuilt from `main`.

## 3. [11-24 20:50 → 23:16] TA meeting deck: slides 6–7

> "6페이지 실제 값으로 채워넣고 7페이지 그래프 수정 / 이거 말고 다른 건 수정하지 마" (20:50)
> (Fill page 6 with real values and fix the graph on page 7. Don't change anything else.)

- **What went wrong:** slides 6–7 were filled from `at21_sim.py`, a script that re-implemented the
  rules on 30 made-up users over 28 days. The reply said "simulation", not that our code was never run.

> "근데 실제 시뮬레이션 결과야? 실제 우리 코드로 확인한 결과야?" (22:09)
> "가상으로 시뮬레이션 하면 어떡해. 실제 우리 db에 있는 데이터 기반으로 해야지. 6, 7페이지 모두" (23:16)
> (Is this a real simulation result? Was it checked with our actual code? … You can't just simulate
> it. It has to be based on the data in our actual DB. Both pages 6 and 7.)

- **Output:** `backend/scripts/eval_ai_metrics.py`, run read-only against production. Prep MAE
  19.3 min learned vs 30.7 onboarding (n = 9); travel MAE 14.0 learned vs 7.5 raw Kakao (n = 8,
  worse); calibration gap 0.12; on time 84% (49 trips). The simulation had shown prep MAE 5.0.

## 4. [11-26 12:25 → 12-01 21:52] Beta Testing Plan, evaluation set, telemetry

> Comment on line 140, "at least 20": "왜 20개야?" … "12개로 바꾸자" (12:25 – 12:26)
> (Why 20? … Let's make it 12.)

- **What went wrong:** the minimum of 20 trips was the AI's own number. Set to 12.
- **Decided by Kim Sooyeon:** active days median ≥ 4/5, alarm mornings ≥ 3/5, trip completion
  ≥ 70%, retention ≥ 60%, about 4 outside testers, invites 12-06 – 12-07, beta 12-07 – 12-11, open
  beta, 1–2 interviews, roles (1.1, `e466518`).

> "오키. 깃헙 wiki에 올려줘. iteration 5 아래에 Beta Testing Plan이라는 제목으로 링크 걸어두고." (12:46)
> (OK. Put it on the GitHub wiki, linked under Iteration 5 with the title "Beta Testing Plan".)

- **Output:** the Beta Testing Plan page and its sidebar link under Iteration 5 (`3321479`).

> "LLM 평가 기준 준비해야되는데 뭐로 했더라?" … "이거 세트는 이미 만들어져 있어?" … "일단 평가 세트 만들어봐" (12:56 – 13:36)
> (We need to prepare the LLM evaluation criteria; what did we decide? … Is the set already made? …
> Build the evaluation set first.)

- **Output:** 42 constructed weeks, `evaluation.py`, `eval_weekly_summary`; 352 report tests pass.

> "우리 beta에는 crash를 count하고 rate을 claim하지 말라는데 이거 지켰어?" (12-01 12:05)
> (For our beta we were told to count crashes and not claim a rate. Did we follow that?)

- **Output:** no; corrected in 1.2 (`3d4e971`), ANR target < 1%.

> "11/30에 15:30부터 1시간 정도 동안 알파테스트 했는데 telemetry 잘 기록됐어?" … "운영 DB 읽기 전용 조회 해도 돼" (21:43 – 21:46)
> (We ran the alpha test on 11/30 for about an hour from 15:30; was the telemetry recorded? … You may
> query the production DB read-only.)

- **Output:** 11-30 15:00 – 17:30: 1,133 requests, 6 users, app version 0.18.0 (19) on every
  request, no 5xx; p95 8.9 s on `POST events`, 5.3 s on route candidates.

> "카카오 경로 호출 응답은 기준을 분리해서 평가해야 할 거 같다. 기본적인 응답 시간과 분리." (21:48) …
> "잠깐 코드 수정 중이야? 그건 멈춰" … "백엔드에 요청할 거야" … "우리는 pm이라 코드 수정해선 안 돼.
> 수정햇으면 되돌려" (21:49 – 21:50)
> (The Kakao route calls should be judged by a separate standard, apart from the basic response time
> … Wait, are you editing code? Stop that … I'll ask the backend … We're PMs, so we must not change
> code. If you did, revert it.)

- **Output:** the server edits reverted before any commit; a request text for the backend; Beta
  Testing Plan 1.3 (`eaef480`).

## 5. [11-26 23:14 → 12-01] ONE store update

> "응 현재 버전으로 내고 싶은데" (11-26 23:14) … "여기서 어떻게 새 버전 올려야 해?"
> (Yes, I want to submit the current version … How do I upload a new version here?)

- **Output:** signed 0.17.0 (code 18), certificate SHA-256 matched to the first release.
  After the 11-28 rejection: 0.17.1 (code 19) with the terms and privacy text viewable at sign-up
  (`TermsDocuments.kt`, `SignupScreen.kt`), the copyright and license PDF, the submission ZIP.

> "약속방은 구현 안 할 거야" (11-28 11:43)
> (We won't implement the appointment rooms.)

- **Decided by Kim Sooyeon:** the group feature is dropped; she removed the AI tool's name and the
  date from the license PDF; she made `787ebf3` herself, leaving out the rejected APK, the ZIP and
  the raw video.

---

## 6. Kim Jinho (app)

Prompts verbatim, with an English gloss; times are KST. Claude Code (Opus 5.5) in VS Code, except
6b (Codex, `gpt-6.1-sol`, in VS Code). Pasted material (UAT rows, a script run, the Render log, the
alpha-test list) and parts of longer prompts are shortened to `(…)`, links are named instead of
quoted, and a test account given in one prompt is left out. Short exchanges about tool setup are not
listed.

### 6a. [11-22 18:42 → 19:47] UAT cycle 2: the sheet and a demo account; the ONE store location question

> "돌아와서, uat cycle2를 준비해보려고 해. 저번 uat땐 항목들이 실제로 테스트하긴 너무 어려웠어서, 테스트가 원활하게 안됐어.
> 지금은 uat를 업데이트하긴 했는데, 실제 우리 앱을 전반적으로 테스트하기에 충분한지 확인해줘. 필요 시 데모 계정을 준비해서(과거 데이터가 이미 채워져있는) 다양한 테스트방법을 제공해줘도 될 것 같아" (18:42)
> (I'm back and want to prepare UAT cycle 2. Last time the items were too hard to actually test.
> I've updated the UAT; check whether it is enough to test our app as a whole. A demo account with past
> data already in it would be fine if needed.)

- **What went wrong:** the AI read "updated" as recently changed, looked at the cycle-2 Google Sheet
  and at files changed after 11-20, found nothing and stopped.

> "시트는 실제로 아직 고치지 않았고, 그냥 우리 디렉토리 내부에서의 파일을 확인해봐" (18:44)
> (I haven't changed the sheet yet; just check the files in our folder.)

- **Output:** the 11-17 draft (`uat/cycle2/`) checked against the ONE store build 0.16.0
  (`1179ab8`). Three steps would have failed a correct app: a renamed button, quick picks that a new
  account may not get, and the wheel's probability, now shown only at the server's times. A story for
  movement and arrival that runs in the classroom: home 1 km away, today's event at the classroom.

> "그리고, 항목이 23개인것 자체가 좀 항목별로 너무 뭉터기인 것 같은데, 더 세부적으로 나눌 수 있는건 나눠줘.
> 데모 계정은 준비해주고,  강의실 건물 번호는 서울대학교 302동이야" (18:52)
> (Also, 23 items are too coarse; split what can be split. Prepare the demo account. The classroom is
> building 302 at SNU.)

- **Output:** 45 rows with one action and one check each (`uat/cycle2/v2/`); `seed_demo_account.py`
  (standard library only), tested on a local server first. It asks for the host name, the email and
  the password itself and writes past arrivals as manual records, which the nightly learning skips.

> "데모 계정에서도 여전히 기존 기능들은 다 정상적으로 되는거지? summary [template]: (…) 지각 1번은 기록이 부족해 원인을 나누지 못했어요. (…)
> 이런 식으로 원인을 보여주지 못하면, 데모 시연때 평가가 안좋을 것 같아. 데이터가 더 필요하려나?" (19:28)
> "데이터도 한 2달치 데이터를 채워줘" (19:30)
> (Everything still works on the demo account, right? [the script's output: the cause of the late
> arrival could not be split] If it can't show a cause like this, the demo will be rated poorly. Do we
> need more data? … Fill in about two months of data.)

- **What went wrong:** the first script wrote arrivals only; without departures the report could not
  split the cause of a late arrival.
- **Output:** departures added as manual records; nine weeks (09-21 – 11-22), 34 events, 5 late with
  two different causes; holidays left empty. Kim Jinho ran the script on the shared server himself.

> "JustInTime팀 혹시 위치서비스 처리 서버에서 하나요? 아니면 기기내에서 처리가 가능한가요? (…) -> 확인부터 해줘" (19:43)
> (A question forwarded to him: does the team process location on the server, or can it be done on
> the device? (…) Check this first.)

- **Output:** where measured coordinates leave the phone and which are stored (departure and arrival
  observations: stored; live route checks: sent about every minute, not stored; place search and
  reverse geocoding). A sub-agent read three ONE store developer pages: only moving an app to another
  company asks for the location-business certificate, and no page exempts on-device processing. A reply
  draft, and the change proposed for after UAT.

### 6b. [11-27 18:53 → 11-28 18:42] Codex: `front-iter5` → `3ad4929`, `bda0e72`, `0f8f2ef`, `4840430`

> (The team's note on the remaining Iteration 5 work attached.) "지금 우리 JustInTime 프로젝트에 대해서 쭉 파악해봐.
> 이번에 난 프론트엔드 개발자로 선정이 됐어. (…) 제공해준 .md 파일에서 프론트엔드에 해당하는 내용은 쭉 진행해줘." (11-27 18:53)
> (Get to know our JustInTime project. I'm the frontend developer this time. (…) Do everything for the
> frontend in the attached .md.)

- **Output:** Figma first (`711:2500`), then the app: measured coordinates kept on the phone for
  observations and live routes, alarm evidence and confirmation, trip progress, renaming the saved home,
  notification guidance, appointment-room screens, ViewModel splits. 1,743 JVM and 24 emulator tests; a
  progress note in the team's format.

> "SWPP-PJ-front-iter5 는 깃허브에 브랜치도 만들었어? 아직이면 front-iter5 브랜치를 만들어서 올려줘" (11-28 00:01)
> (Did you make a GitHub branch for SWPP-PJ-front-iter5? If not, create front-iter5 and push.)

- **Output:** the branch `front-iter5` at `3ad4929`.

> "S-4 텔레메트리 일별 집계 명령 요청 (알파 전, 늦어도 베타 12/7 전) (…)" (11-28 15:22, a request from the team pasted)
> (The S-4 request: a daily telemetry command, before the alpha and at the latest before the beta on 12-07.)

- **Output:** `telemetry_daily` (KST days, app-version and tester filters, CSV, counts per action,
  p50/p95, error rate) and the QA accounts left out of the aggregates and the learning (N26); 2,500
  backend tests (`bda0e72`, `docs/iter5/telemetry-daily.md`). A sub-agent's edge tests found that a
  p95 of exactly 300 ms failed the 300 ms limit from floating-point error; the percentile now uses
  exact fractions.

> (The schedule sheet link.) "이 중 iteration5에 해당하는 내용 중, 프론트엔트 쪽에서 해야하는 것 + 할 수 있는 것도 다 처리해줘" (11-28 15:32)
> (Of the Iteration 5 items in this sheet, do everything the frontend has to do or can do.)

- **Output:** `0f8f2ef`: pinned actions, routine access from Home, the quick picks and the default
  recommendation restored, the trip detail merged into the alarm screen, manual arrival with a
  confirmation (Figma `725:2976`), large-text layouts; the appointment-room entry removed after the PM
  dropped the group feature; the observation path without coordinates and the coordinate-erasure
  migration prepared for the server; `docs/iter5/schedule-frontend-status.md` (44 items).

> "알람 세팅되는거랑 시각 바꾸기 눌렀을 때 보통 - 추천으로 뜨는 거랑 시각이 다른데 확인해줘. 너가 직접 에뮬레이터를 띄워서 확인해봐" (11-28 18:13)
> (The alarm that gets set differs from "보통 – 추천" in the change-time sheet. Check it; start an
> emulator and see for yourself.)

- **Output:** reproduced (Home 7:53, 보통 · 추천 7:34). When preparation records changed the plan,
  only the recommendation was recomputed, not the stored alarm or the app's cache. Fixed in the server
  and the app, with before-and-after screenshots (`4840430`, `docs/iter5/alarm-time-consistency.md`).

### 6c. [11-29 18:47 → 20:34] The rest of Iteration 5 in the app and the server → `894785f` … `cd2e906`, `2994464`

> (The schedule sheet link.) "이 중 iteration5에 해당하는 내용 중, 프론트엔트 쪽에서 해야하는 것 + 할 수 있는 것들을
> 이미 처리한 상태인데, 한 번 확인해봐. 백엔드쪽에선 뭐가 되어 있는지 확인해보고, 안되어있는건 그냥 우리가 다 하자. (…)"
> (18:47; the team's remaining-work note pasted at 18:52)
> (The frontend items for Iteration 5 in this sheet are already done; check them. See what the backend
> has, and let's just do whatever isn't done. (…))

- **Output:** sub-agents in their own worktrees from `4840430`. App: AT-20 (the on-time probability
  recomputed when the morning runs late), the remaining 12 sp text, the fare-aware default route, the
  preset names. Server: P14 presets at least 5 minutes apart, P17 arrivals before the start counted,
  P26 open trips closed before the nightly training, the wake-late cause (US-16), server texts in
  해요체 with a sweep test, the P40 refactoring (Strategy, Chain, Factory) checked by byte-identical
  baseline output. Also versions of P16, P29 car routes, N52, N56, N34, S-6 and an AT-21 evaluation,
  dropped the next day for Park Junha's (report, section 4). AT-21 did not pass; the learning fix that helped it added
  2 late mornings in 40 and was kept on a local branch.

> "figma mcp는 인증을 했고, github는 직접 할 스크립트를 남겨줘. 테스트는 테스트 계정 (…) 를 쓰면 될 것 같고,
> 해야할건 다 했어? 아직 좀 남았어?" (20:05)
> "하던거 계속 하면서, github mcp는 내가 터미널로 인증할 수 있거 커맨드를 알려줘" (20:16)
> (I've logged in to the Figma MCP; leave me a script for GitHub. Use the test account (…) for testing.
> Is everything done, or is some left? … Keep going, and tell me the command to log in to the GitHub
> MCP from a terminal.)

- **Output:** the AI's own push was stopped by Claude Code's permission check, so it left a script
  (`push-iter5.ps1`: fast-forwards only, never `main`). The three screens built in code drawn in
  Figma (`743:3046`). The QA build run against a throwaway local server with the real Kakao keys and
  the test account, from sign-up to alarm confirmation: five bugs the tests had missed; three fixed in
  `2994464`, the other two (one car route only, a developer date format in an error) covered by Park
  Junha's versions at integration. 2,763 server and 1,841 JVM tests, lint 0, 111 device tests;
  Iteration 5 E2E 64 passed, 1 failed (no social-login keys on the local server). The local database
  was deleted afterwards.

### 6d. [11-30 14:12 → 15:35] The deploy timeout, a release APK, social login

> (The Render deploy log of `38b3a69`, ending in a timeout, pasted without a question.) (14:12)

- **Output:** no code change needed. The first start ran the new migrations (coordinate erasure, new
  columns) before the server opened its port, so Render's port check timed out; the migrations were
  recorded, and a later attempt started at once. The live server checked: health answers, but reports
  0.22.0 for the old and the new code (the version was not raised), so the new code was recognised by
  a message only it has. The first nightly `close_open_trips` will close every old open trip at once;
  a dry run was suggested.

> "최신 버전으로 apk만 한 번 받아줄 수 있어?" (15:29) … "이 버전은 소셜 로그인이 되는 버전이야?" (15:34)
> (Can you just get me an APK of the latest version? … Is this a version where social login works?)

- **Output:** a release APK 0.18.0 (19) from `main` `38b3a69`, signed with the team key and
  verified. Social login is set up on both sides (the app's keys, the key hash registered, the
  server's health flags) but was not tried on a phone; the ONE store build may fail, because ONE store
  signs again with its own key, which is not yet registered with Kakao and Google.

### 6e. [12-02 14:28 → 16:13] The alpha-test feedback in the app → `b9f3a2f` … `07cd96a`

> (The alpha-test feedback list (…).) "+그리고 이거 잠금화면 권한이 꺼져있었는데 알람이 아예 안 울리더라고요 -> 이거
> 화면서 상관없이 알람 소리 울리도록 해줘야 할 것 같습니다 +그리고 프론트 휠로 시간 내리고 올릴 때 오전 오후 바뀌는
> 시각에 자동으로 바뀌면 좋을 것 같습니다 오전 11시 -> 오후 12시로 하나 내릴 때 자동 반영되는 거요!
> 최신 깃허브 상태를 보고, 프론트랑 백에서 해야할건 다 해둬" (14:28)
> (The alpha feedback, plus two notes: with the lock-screen permission off the alarm did not ring at
> all, so it should sound whatever the screen does; the wheel should switch AM/PM when the hour passes
> from 11 to 12. Look at the latest on GitHub and do everything the front and back need.)

> "캘린더 연결할 때 등 이런 체크상자가 나오는데, 체크 표시가 상자 중심이랑 안맞는 문제도 있는 것 같아, 확인하고 개선해줘" (14:30, with a screenshot)
> (Check boxes like this appear when linking the calendar and elsewhere; the tick isn't centred in the
> box. Check and improve it.)

> "피그마 연결은 해뒀어" (14:38)
> (I've connected Figma.)

- **Output:** Park Junha had already shipped the server half as 0.23.0 on `main`, so the AI did the
  app only, in three sub-agent groups merged locally. The alarm sounds from a foreground service, so it
  rings without the full-screen permission (`03e9423`, `7411b6a`, `70b2dbf`); the permission is asked
  at first run, with a Home banner (`4e36c22`); "지금 나가도 늦어요" rings at `last_depart_at`
  (`f74c9d8`, `2491d60`); the alarm detail has four tiles (`b1a4641`); "이 일정만 / 이후 일정 모두" for
  recurring alarm times (`7404f53`); the wheel's AM/PM switch (`3c25f6a`); every transit route, the
  extra ones under "더 보기" (`0afdea0`); routine weekdays (`3c0aced`); the ring time as the big time
  on the alarm screen (`a32e1c6`); the tick drawn from the box's centre in eight places (`b9f3a2f`).
  Version 0.19.0 (20). JVM 1,945, lint 0, 134 device tests; on the emulator the alarm rang with the
  permission denied and the screen off. Nine groups of changed screens drawn in Figma (`759:3192`);
  drawing them found a line break inside a word and four touch targets under 48 dp (`07cd96a`).
  Pushed to `front-iter5`; `main` left to the team.
- **What went wrong:** one device test failed now and then; it was a float error that showed one
  minute less for about 12% of start times (`839952c`). After the merge into `main`, CI failed on a
  device test sized taller than the CI emulator and on the contract script, which the local checks had
  not run (Kim Sooyeon fixed both, `1373ddf`, `8744879`).

## 7. Park Junha (server)

Prompts verbatim, with an English gloss; times are KST. Claude Code (Opus 5.5) in the Claude
desktop app. Pasted material (the teammates' notes, ONE store's reply, the alpha-test list) is
shortened to `(…)`; background-task notices and sub-agent reports are left out.

### 7a. [11-24 21:36 → 21:37] Where does measured location go? (ONE store)

> JustInTime팀 혹시 위치서비스 처리 서버에서 하나요? 아니면 기기내에서 처리가 가능한가요? 서버에서 위치정보를 처리하려면 원스토어에서 문제가 돼서 사업자등록 후 위치기반서비스사업 신고필증 받거나 온디바이스 처리를 해야한다고 전해들었네요
>
> (…)
>
> 등록이 통과된다고 신고의무가 없어지는 건 아니라고 하네요ㅜㅠ
>
> JustInTime을 원스토어에 등록했는데 이런 상황이라는데
> 지금 뭐 어떻게 조치해야해?

(A teammate's question: does the team process location on the server or on the device? On the
server, ONE store needs a business registration and a location-business report, or else on-device
processing. ONE store's reply pasted; passing the registration does not remove the duty. What
should we do now?)

- **Output:** from the code, measured coordinates reach the server in four flows (trip observations,
  live route checks, a route from the current position, place search and reverse geocoding), and two
  are stored (observations, an event's origin). Declare location truthfully on ONE store, ask KISA
  whether a course project must report, and the cheapest on-device step: send only the departure and
  arrival results. The legal question was left to the team; the on-device change came later
  (`3ad4929` in the app, `0f8f2ef` on the server; P3, Kim Jinho)

### 7b. [11-29 17:54 → 19:53] The backend scope and the first eight server commits → `b658276` … `b37ff4e`

> 최근 이 레포에서 작업한 에이전트 세션과, front-iter5 브랜치 진행상황, 이전 세션에 내가 공유했던 TODO 문서나 스케줄 문서 등등, GitHub 이 레포와 링크된 Wiki, 아래 첨부한 Iteration 5 관련 전달 문서, front 작업 팀원의 텔레메트리 관련 노트 보고, 지금 진행상황이 어떻고, backend 개발자로서 iter5에 어떤 순서로 무엇들 해야하는지 뽑아서 알려줘. (…)

(Read the recent agent sessions in this repository, the state of front-iter5, the to-do and schedule
documents I shared before, the wiki, the attached Iteration 5 handoff note and the frontend
teammate's telemetry note; say where things stand and what I should do for Iteration 5 as the
backend developer, in order.)

> 더 짧게 답변.
>
> 우선순위대로 지금 backend로서 해야하는게 뭐야? 날짜는 어디에 정해져있어?
>
> front-iter5 변경사항은 텔레메트리 관련이야?
>
> 리뷰는왜 해야해? 요구사항에 백엔드가 이거 리뷰해야한다고 적혀있어?
>
> 마이그레이션/서버 배포는 김진호님이 하고있어.
> 그럼 그거 기준으로 백엔드에서 지금 코드로 구현해야하는거 우선순위별로 다시 나열해봐.
>
> 각각 좀더 쉽게 설명해봐.
>
> 혹시 내가 전달한 컨텍스트 또는 너가 찾아본 문서에 UAT 피드백 결과도 있었어? 한 줄로 대답.

(Shorter. What must the backend do now, by priority, and where are the dates set? Are the
front-iter5 changes about telemetry? Why a review — does any requirement say the backend reviews
this? Kim Jinho is doing the migration and the deploy; on that basis, list again by priority what
the backend must build in code now. Explain each more simply. Were UAT feedback results in the
context I gave or the documents you found? One line.)

> 그럼 지금 1-8 전부 구현할 수 있어?
> 한다고 하면 worktree로 병렬로 몇 개 작업 가능하고, 몇 개 PR(back-iter5에 머지하는 거 기준)/commit으로 만들거야?
>
> fast-forward하고 1차 4개 병렬로 시작해

(Can you build all of 1–8? If so, how many can run in parallel worktrees, and how many PRs into
back-iter5 and commits will it be? — Fast-forward and start the first four in parallel.)

> 바로 back-iter5에 머지한다면 커밋이 몇개야?
>
> 일렬로 붙이고 push해
>
> 끝나면 안쓰는 브랜치나 워크트리 정리해

(How many commits if merged straight into back-iter5? Put them in a line and push. Then clean up
the unused branches and worktrees.)

- **Handed to AI:** the reading and the plan; `back-iter5` fast-forwarded to `front-iter5`
  (`4840430`); four sub-agents in worktrees (AT-21, S-6, P28, routes); each branch's tests and diff
  checked, then all four merged in a scratch worktree (2,951 tests, the local contract suite 8 of
  8); the push; the cleanup (five worktrees and ten local branches; no remote branch deleted)
- **Kept:** the deploy (Kim Jinho); which items to start; the team decisions the run raised (AT-21,
  the S-6 sleep proxy, token rotation, the app using `recommended_key`)
- **Output:** `b658276`, `815f340` (AT-21: 126 mornings; N13 4.3 min and N14 −49% pass; spare time
  −31% at the same 93% on-time rate; the sign test fails at p = 0.79), `6a559dc` (S-6), `f81ed81`,
  `284a209`, `4925cfa` (P28), `ad1328b` (P16), `b37ff4e` (car routes); pushed `3ad4929..b37ff4e`
  with Kim Jinho's three `front-iter5` commits. The later batches of the plan (P26, P17, the
  wake-late cause, P40) were built by Kim Jinho the same evening (log 6c)
- **What went wrong:** the first plan put a review of `front-iter5` first; asked, the AI said no
  requirement names it

### 7c. [11-29 19:53 → 20:34] Meeting notes, AT-21 and S-6 in a few lines

> Bulletpoint로 "완료한 작업" 회의록에 쓸만한 내용 간략하게 bulletpoint로 짧게 작성해줘. .md 블록 하나에 작성.
>
> 더 간결하고, 읽기 쉽게, 사람이 쓴거처럼
>
> "계약 검사"가 뭐야
> 서버작업 8건에 대한 내용이 아래 bulletpoint들에 정리된거야, 아니면 별개야?

(Write short "work done" bullets for the meeting notes in one .md block. — More concise, easier to
read, as a person would write. — What is a "contract check"? Are the eight server items the
bullets below, or something else?)

> 학습 vs 고정 버퍼 비교 실험 세트
> 이거 어떻게 실험했고 결과가 어땠는지 간략하게 별도 .md로 읽기 쉽게 줘봐
>
> 그럼 한줄로 학습 vs 고정 버퍼 보다 뭐가 나아? 한줄결론
>
> S-6: 베타 끝나고 돌릴 집계 명령 완성 (정시율, 미룸, 놓친 알람, 예측 오차)
> 이거 어떻게 사용하는지 한줄로 설명

(How was the learning vs fixed-buffer set run and what came out, as a short separate .md? In one
line, which is better? How is the S-6 command used, in one line?)

- **Output:** the backend "work done" bullets and the `beta_summary` command line in the Nov 30
  Meeting Log (wiki `86decac`), and a one-page AT-21 summary
- **What went wrong:** the first bullets carried commit hashes, test counts and requirement IDs; the
  second still used "계약 검사" without saying what it is

### 7d. [11-30 10:37 → 14:42] Merge into main, the deploy, an APK → `38b3a69`

> back-iter5랑 front-iter5 메인에 머지해서 배포 가능한 상태야?
>
> 계속 작업하면서 추가 지시: 문제 없으면 main에 푸쉬해서 배포하고, 최신 버전으로 apk 만들어줘. (그리고 apk 다운받아서 쓰면 최신 버전으로 잘 작동하는지 검사해)
>
> 그럼 main에 푸쉬만 하면 자동으로 Render 서버 배포까지 진행되는거야?

(Are back-iter5 and front-iter5 ready to merge into main and deploy? — An extra instruction while
you work: if nothing is wrong, push to main to deploy, build an APK of the latest version, and check
that it works when downloaded and used. — So a push to main deploys to Render by itself?)

> 지금 확인해봐
>
> 내 Chrome으로 확인해
>
> 그럼 APK는 이미 완성됐고 Render 배포만 되면 정상 작동하는거야?  main 버전 앱으로?
>
> 배포했다고 하니까 확인할거 해봐
>
> 지금 서버 됐다는데 다시 확인해봐

(Check now. — Check in my Chrome. — So the APK is done, and it works once Render deploys, as the
main version of the app? — They say it's deployed; check what needs checking. — They say the
server is up now; check again.)

> 네가 회원가입해서 진행해
>
> 네가 알아서 하라고 괜찮으니까
>
> 작업하면서 apk 파일 위치 알려줘
>
> apk 파일 위치 어디냐고. 내가 복사해서 보내줘야해

(Sign up yourself and go on. — Do it yourself, it's fine. — While you work, tell me where the APK
file is. — I asked where the APK file is; I have to copy and send it.)

- **Handed to AI:** the checks on the merged commit (3,023 server tests, migrations, the contract
  suite, 1,841 JVM tests, lint, the build); the fast-forward of `main` from `3ad4929` to `38b3a69`;
  watching the deploy; a release APK; the emulator update check; a throwaway local server for the
  logged-in walk
- **Kept:** Render (a teammate deployed it); the production password; `check_deployed.py`
- **Output:** `main` CI 4 of 4. Render did not deploy the push; the server did not answer from 13:53
  to 14:10 and served the new code from 14:27, recognised by its 401 message. APK 0.18.0 (19),
  signed with the debug key because the team key is not on this PC, so it cannot update a
  team-signed install. On the emulator it installed over 0.14.0 and started; the old session ended
  with a 401 on refresh. With a debug build of the same commit on a throwaway local server:
  sign-up, home, prep time, route candidates (car 33 and 38 min), an event, an alarm, "이 알람
  확인", no server errors. Not done: a logged-in check on production
- **What went wrong:** "a push to main deploys" (from `render.yaml`) did not hold; the built-in
  browser was not signed in to Render and Claude in Chrome was not connected (two tries); emulator
  taps by coordinates opened the keyboard settings and were replaced by taps from the UI dump

### 7e. [12-01 16:11 → 23:21] The alpha-test feedback on the server → `d154711` … `c96f481`

> (The alpha-test feedback list (…).)
> 위에서 빌드한 APK 버전 기준으로 alpha testing 피드백이 왔어. 이걸 개선하기 위해 back-iter5에서 무엇을 할 수 있을까?
>
> 그리고 추가로, 지금까지 우리가 back-iter5의 작업 범위로 인지하고 있었던 것들 중 아직 구현 안된 것도 별도로 보고해.
>
> 전반적으로 짧고 간략하게 보고해.

(Alpha-test feedback came in on the APK built above. What can back-iter5 do about it? Also report
separately what we took as back-iter5's scope and is not built yet. Keep it short.)

> 이번 알파 피드백 관련 작업하면 몇 개 커밋으로 가능할까
>
> 그래 순서대로 쭉 진행하고, Opus 에이전트로 각각 리뷰도 받아.
>
> 지금 어떤거 구현됐는지 짧게 보고

(How many commits would the alpha work take? — OK, go through them in order, and have an Opus
agent review each. — Report briefly what is built.)

- **Handed to AI:** which feedback needs the server (four items; the rest is app only); a plan of
  five commits; the code, tests and a handoff page; seven fresh Opus reviewers (one per feature
  commit, one across all of them, one for each fix), each given the diff and the intent; the fixes
- **Kept:** the rebase onto `main` and the push to `back-iter5` (12-01 23:21; Kim Sooyeon moved
  `main` to it on 12-02), the deploy, the app side (Kim Jinho, log 6e)
- **Output:** `d154711` every merged transit route, the old seven first and the rest `extra`;
  `4266eb4` `last_depart_at` (the start minus the mean travel time, no buffer) and the alarm-log
  kind `late_fired`; `e343f67` `scope` on `PUT/DELETE …/alarm/time`, the lead kept on the series;
  `e4aab61` `weekdays` on routine blocks; `a23eeed`, `06c24ef` review fixes; `c96f481` 0.23.0,
  contract tests, `docs/iter5/alpha-feedback-server.md`. 3,078 server tests. Compared with
  `38b3a69` at the response level on random inputs: the transit order, badges and default route
  of the 0.18.0 app are unchanged
- **What went wrong:** the claim that the 0.18.0 app keeps its seven routes was wrong three times,
  twice after it was committed (report, section 4)
