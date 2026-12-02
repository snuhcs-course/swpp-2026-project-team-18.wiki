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

_To be added._

## 7. Park Junha (server)

_To be added._
