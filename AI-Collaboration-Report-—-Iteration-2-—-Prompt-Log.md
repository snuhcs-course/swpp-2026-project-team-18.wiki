# AI Collaboration Report — Iteration 2 — Prompt Log

Prompts for [AI Collaboration Report — Iteration 2](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-2),
quoted verbatim as Kim Sooyeon sent them to Claude Code (sections 1–5, 8), with an English
gloss. The main page shows versions the PM edited for readability; where the wording differs, this
page is the record. Outputs are summarized with their commits.

---

## 1. [10-12 23:47] Upcoming events loading forever

> 실행시켜봤는데 다가오는 일정 페이지에 로딩이 계속돼

(I ran it and the upcoming-events page keeps loading.)

- **Context:** at 13:13 the same day the app had been switched to the deployed server
- **Handed to AI:** finding the cause on the PC and the phone, and the fix
- **Output:** the server answered in 0.4 s; the app's old token got a 401, the refresh got a second
  401 that re-entered the locked refresh handler, and every request queued behind it. Fixed in
  `AuthInterceptor.kt` and installed on the phone, which then opened on the login screen
- **Next decision:** the fix was not committed (see the main page, section 7)

## 2. [10-14 19:07] Arrival flow, front and back

> 앱 사용해보니까 도착 관련 처리가 잘 안 되는 것 같아. 현재 도착 처리가 어떻게 되어있는지 확인해줘. 프론트와 백 구분해서.

(Using the app, arrival handling doesn't seem to work well. Check how it works now, frontend and
backend separately.)

- **Handed to AI:** tracing the flow with `file:line` references
- **Output:** `arrival-flow.md` with four suspects: tracking starts only from the alarm's "Dismiss"
  (`AlarmActivity.kt:143`); arrival lives only in memory (`TripLiveState.kt:37`); the 50 m, 2-minute
  rule stalls indoors (`TripGeofence.kt:183`); one 404 makes the app drop the whole upload queue
  (`TripObservationQueue.kt:108`)
- **Decided by the team:** drop the 2-minute stay and widen the radius (Oct 12 log), implemented by
  Park Junha as BE-24 (`3f8ab8d`)

## 3. [10-16 23:48] Testing plan

Attached: the course testing guidelines.

> 이 파일에 따라 testing 진행해야 해.  현재 구현된 코드들 기반으로 unit & integration testing 코드 작성하거나 실제 git에서 CI 돌릴 건데, 현재 우리 프로젝트에서 어떻게 진행해야 할지 plan 짜줘. 참고로 현재 iteration 2야.

(We have to do testing according to this file: write unit and integration tests for the current
code, or run CI on git. Plan how to do it in our project. It's Iteration 2.)

- **Output:** `testing-plan-iter2.md` with five steps: ① coverage tools and baseline, ② repository
  unit tests, ③ screen integration tests and an emulator CI job, ④ backend unit/integration split,
  ⑤ the wiki page
- **Decided by the team:** decided to run the emulator job on every PR, then
  started each step in turn
- **Output, per step:** `927cfd9`; `b7b519c`; `73859f8` + `945715a`; `ee1cda8` + `11a8081`; wiki
  `b5b868c`. Later: device coverage (`44ecd5e`, 10-20) and the E2E fixes (`5b215c2` … `7080e51`)

## 4. [10-18 17:38] Requirements & Specifications and Design v2.0

The message began with the assignment text and the team's done and remaining lists (about 50 lines,
not reproduced here). It closed with:

> 기존 wiki 페이지에서 version 2.0으로 새롭게 진행된 내용 추가하거나 수정할 거야. 현재 iteration2고, 직접 위키에 올리기 전에 어떻게 뭘 수정할 건지 계획 먼저 하자. 코드 기반으로 확인한 후 계획하자.

(On the existing wiki pages, add or change what is new in version 2.0. Before uploading, check the
code, then plan what to change and how.)

- **Output:** `wiki-iter2-reqspec-design-plan.md`. It noted that the LLM report we listed as
  remaining was already in `main`
- **Decided by the team (17:56):** "진행 완료된 것 확인했다. 반영하라."
  (Confirmed it is done. Apply the changes.)
- **Output:** both pages at v2.0 (wiki `9202f8e`) and the Figma board image (`fc5d7a3`)

## 5. [10-21 14:01] Silent alarm on a real phone

> 실제 기기로 테스트해봤는데 알람도 안 울리고 이동할 때 초록색으로 뜨는 게 아니라 '이동 기록 없음' 이렇게 떠. 와이파이가 연결 안 돼서 그럴 수도 있는데, 원인을 알려줘

(On a real phone the alarm didn't ring, and while moving it shows "no travel record" instead of
green. It may be because Wi-Fi isn't connected, but tell me the cause.)

Follow-ups, in order:

> 서버 세팅의 문제일 수도 있을 것 같기도 하고..

> 이게 gps는 잡히거든? 경로 쪽에 현위치 누르면 내 위치를 잘 잡고 있어. 근데 개인 진행률에만 반영이 안 되는 거야 계속.

> 잘 설정해뒀고 켜져있는데 안 울린 거야. 알람은 이틀 전쯤에 설정해뒀어.

> 지금 알람 새로 설정할 때 종류 선택도 '불러오는 중'이라고 떠. 기존에 설정했던 알람은 (account email) 로그인 계정의 10월 21일 오전 11시 도착 컴융응 관련 알람이었어.

(Server settings, maybe. GPS works on the map, only the progress doesn't. It was set and on, two
days ago. The event-type list is stuck loading too; the alarm was for the 11:00 class on 10-21.)

- **Output:** progress needs tracking, which only starts from the alarm, so both symptoms had one
  cause. The AI then named three causes in turn; a read-only check showed the server plan was fine
  (alarm 09:18). It did find a real bug: a failed route refresh in the morning blanked the alarm
  time, and the app cancelled the alarm
- **Decided by the team (14:35):** "…이거 진행해 / 그때는 다시 계산 눌렀어" (go ahead with the fix;
  I pressed "recalculate" at 10:36)
- **Output:** PR #4, merged (`4733124`). Why 09:18 did not ring is still open

## 6. Kim Jinho

_To be added by Kim Jinho: tool and model, two to four prompts quoted verbatim with date and time,
and what came of each (commit or document)._

## 7. Park Junha

_To be added by Park Junha: tool and model, two to four prompts quoted verbatim with date and time,
and what came of each (commit or document)._

---

## 8. Prompt revisions, full text

### LLM summary: 10-18 17:47 → 17:51

Before:

> LLM summary 기능이 백엔드 프론트엔드 모두 구현돼있어? 실제 화면에서는 어떤 페이지로 확인할 수 있어?

(Is the LLM summary implemented in both the backend and the frontend? Which screen shows it?) Output: an answer from
reading the code: yes, the "주간 요약" card on the weekly report (⑧), with a fixed sentence when the
server has no LLM key.

After:

> 실제로 요약이 오는지 확인해봐.

(Check that a summary actually comes back.) Output: the AI ran `probe_report_summary` on the PC.
Model `openai/gpt-4.1-mini` via OpenRouter, 1.8 s, the server's number check passed, and the
summary was written by the LLM rather than the fixed sentence.

### Silent alarm: 10-21 14:01 → 14:06

Before, symptoms only:

> 실제 기기로 테스트해봤는데 알람도 안 울리고 이동할 때 초록색으로 뜨는 게 아니라 '이동 기록 없음' 이렇게 떠. 와이파이가 연결 안 돼서 그럴 수도 있는데, 원인을 알려줘

(On a real phone the alarm didn't ring, and while moving it shows "no travel record" instead of
green. It may be because Wi-Fi isn't connected, but tell me the cause.) Output: a list of possible
causes (registration skipped, notification permission, battery saving) and questions.

After:

> 잘 설정해뒀고 켜져있는데 안 울린 거야. 알람은 이틀 전쯤에 설정해뒀어.

(It was set and on, and still didn't ring. I set it about two days ago.) Output: that ruled out a
late registration and pointed at what changes in between, the route refresh every 15 minutes from
three hours before the alarm, where the bug fixed in PR #4 was found.
