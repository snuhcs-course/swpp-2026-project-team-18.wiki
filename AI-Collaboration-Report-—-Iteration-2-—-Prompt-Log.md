# AI Collaboration Report — Iteration 2 — Prompt Log

Prompts for [AI Collaboration Report — Iteration 2](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-2),
quoted verbatim as Kim Sooyeon sent them to Claude Code (sections 1–5, 8) and as Kim Jinho sent
them to Kiro (section 6 and "LLM key" in section 8), with an English gloss. The main page shows
versions the PM edited for readability; where the wording differs, this page is the record.
Outputs are summarized with their commits.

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

Kiro (agentic IDE) on Claude Opus 5.5: one main session for the workspace and, on 10-13, Kiro
workflows whose steps ran as separate sessions. Quoted verbatim; cuts are marked "…".

### 6.1 [10-13 10:32] The PM's frontend list, handed to a workflow

Attached: the Iteration 2 schedule. The message began with the PM's frontend tasks from the Oct 12
log (not reproduced here) and went on:

> 대체적으로 수정할 내용들인데, 우리는 figma에 UI랑 실제 화면에 보이는 프론트 작업까지가 작업 범위인거야.<br>
> 회원가입할 때 초기 시간 설정에서 +5 등 관련해서는, 지금 우리 앱을 보면 스케줄 선택할 때 시간 설정을 누르면 시계 형태로 dial이 나와서 시간을 설정하게 되어 있는데, 이걸 회원가입할 때 초기 시간 설정에도 똑같이 도입하면 좋을 것 같아.<br>
> DB 작업도 좀 해야할 것 같아. … 앱을 사용하면서 입력되는 데이터들, 앱을 사용하면서 오가는 데이터는 전부 DB 어딘가에 기록이 되었으면 좋겠어.<br>
> … API코드는 학교에서 아직 미제공인데, .env에 자리만 만들어두면 내가 나중에 채워줄게.<br>
> 지금 레포트는 단순 수치랑 분석만 보여주는데, 실제 레포트처럼 줄글로 분석한 내용을 요약해줬으면 좋겠어.<br>
> …<br>
> 이건 다 워크플로우로 넘겨서 작업시켜둬. 그러면서 너는 직접할게 따로 있어. …

(These are mostly changes; our scope runs to the UI in Figma and the screens. For the "+5"
controls in the sign-up time setting: picking an event's time already opens a clock dial, so use
the same dial at sign-up. We need DB work too. … Everything entered or exchanged while using the
app should be recorded somewhere in the DB. … The school hasn't issued the API key yet; leave a
slot in .env and I'll fill it in. The report shows only numbers and analysis; summarize the
analysis in prose, like a real report. … Hand all of this to a workflow. Meanwhile there's
something for you to do directly. …) The message closed with a research request: arriving at
Building 302 is not arriving at the classroom, so which phone sensors could detect departure and
arrival?

- **Decided by Kim Jinho:** the scope; the clock dial at sign-up; a prose summary, with the key
  left to him; recording what the app sends and receives; the research question
- **Handed to AI:** a Kiro workflow in three parts: A (the PM's screen items), B (reports), C (data
  logging). Each part's design and code were reviewed in separate sessions and passed tests, lint
  and a build before commit
- **Output:** A `ac29183` … `5a41095`; B `4e693e6` … `7a0c920`; C `71c9f0d` … `5d0416f`, then
  three review fixes (`3bc5a88`, `8390e8c`, `6c3caad`). The reviews' two HIGH design findings (A)
  and two blocking code findings (B) were fixed before commit (main page, section 3). Figma
  F-0~F-13 (`a153148`). The sensor research, presented in the
  [Oct 17 log](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Oct-17-Meeting-Log)
- **Next decision:** at 19:23, answering the agent's question whether to push: "지금까지 내용을
  안전하게 front-iter2 브랜치에 커밋해줘" (commit everything so far to front-iter2, safely). On
  10-16 he had the research rewritten short: "해당 .md를 핵심 내용만 잘 정리해서 간력하게 다시
  작성해줘", "말투는 ~다를 써" (keep only the core points; write in the plain -da style). The PM
  merged `front-iter2` into `main` on 10-17 (`74fe59e`)

### 6.2 [10-18 17:37] Map previews and accuracy, from a screenshot

Attached: a route drawn from SNU Building 301.

> 전에 우리가 도보랑 자전거에 대해선 경로 선택하면 지도에 경로가 나오게 했는데, 이걸 다른 방법을(자동차 등)에도 적용해줘.<br>
> 추가로, 경로가 정확한지 봐줘. 사진1은 서울대학교 301동에서 이동하는 걸 보여준건데, 좌표가 많이 엇나간 것 같아.. 지도는 정확성이 생명이야. 개선해줘

(Choosing a walking or cycling route already shows it on the map; do the same for the other modes,
such as car. Also check that the route is accurate. Picture 1 shows a trip from SNU Building 301,
and the coordinates look far off. A map lives or dies by accuracy. Fix it.)

- **Decided by Kim Jinho:** map previews for every mode, and the screenshot as the standard to meet
- **Handed to AI:** why the line was off, the fix, the server change for car and transit paths,
  Figma
- **Output:** Kakao's route data was right; the app placed it wrong. The static-map scale had been
  measured on a map with markers, which Kakao re-zooms to fit them, so lines landed about twice as
  far from the center. Scale and coordinate system fixed (`e8339ea`), matching Kakao's coordinate
  conversion within 1 mm at 7 points. Car and transit previews, with the server now sending their
  paths (`798d300`, request R-10); records (`8aa5341`); Figma F-14. Kim Jinho then checked it on
  his phone

### 6.3 [10-18 20:30] Calendar sources, then the scope

> 캘린더 연동 종류는 뭐가 있어? 에브리타임 연동 되는지, google calender 연동 되는지, 카카오 캘린더 연동 되는지 쭉 봐봐

(What kinds of calendar integration are there? Check whether Everytime, Google Calendar and Kakao
Calendar can be linked.)

- **Handed to AI:** a survey, with sources
- **Output (summarized):** Google works through the phone's calendar, which the app already reads,
  with two caveats: a Google Calendar setting can block other apps, and calendars with sync off
  appeared in the list but held no events. Kakao's TalkCalendar API returns only the time for
  events our app didn't create, so they can't be imported. Everytime has no official export, only
  unofficial `.ics` converters. It proposed four items, an `.ics` import among them

Follow-up, 12 minutes later:

> 수정할 수 있는건 일단 해놔. 에브리타임 관련해선 일단 하지 말고, 구글이랑 카카오만 해두자

(Do what can be fixed for now. Leave Everytime alone; just Google and Kakao.)

- **Decided by Kim Jinho:** Google and Kakao only; no Everytime and no `.ics` import yet
- **Output:** calendars with sync off dropped from the list, an "if a calendar is missing" guide,
  and a note that TalkCalendar can't be imported (`aa0b9d1`); records and Figma F-16 (`5d485c6`).
  Kim Jinho then checked it on his phone

### 6.4 [10-19 12:24] A teammate's "still preparing" report

> 집에서 벗어난 지 한참됐는데 계속 준비중이라고 떠서요ㅠ<br>
> 라고 팀원이 말했는데, 처리해줘

> github에서 최신 버전을 쭉 가져온 다음에, 한 번 확인해봐

(A teammate said: "I left home a while ago, but it keeps saying 'preparing'." Handle it. Pull the
latest from GitHub first, then check.)

- **Handed to AI:** merging the latest `main`, finding the cause, the fix and its tests
- **Output:** `main` merged into `front-iter2` (`67fb0a1`). Three causes: before departure the app
  reads Wi-Fi and cell locations to save battery, and once home Wi-Fi dropped, every fix was over
  the 50 m limit and discarded; the stage stayed at the last "home" state when fixes stopped;
  events without tracking showed "preparing" from the alarm time alone. Fix (`ef584bf`): two coarse
  fixes more than 1 km from home, after subtracting their error, count as on the way, with no
  departure time recorded; GPS after 2 minutes without a usable fix; "preparing" only with a fix
  from the last 2 minutes; gray "알람 꺼짐" (alarm off) and "출발 확인 안 됨" (departure not
  confirmed) states. 21 new unit tests and an emulator test with mock locations
  (`TripCoarseFixTest`); records and Figma F-17 (`54acde8`)

Follow-ups, 14:00 and 14:06:

> 그러면 제일 최신을 main에 통합해줘.<br>
> 출발, 도착 관련해서 팀원이랑 상의 전에 이미 새로운걸 다 푸시한거야? 대답만. 어떻게 했는지까지

> 와이파이를 안쓰는 유저는? 데이터만 쓰는 유저.<br>
> 집에서 1km를 넘어야 이동중 판정이라고?

(Then merge the latest into main. Did you already push the new departure and arrival behavior
before the team discussed it? Just answer, and say how. What about users who don't use Wi-Fi, only
mobile data? Does it really take 1 km from home to count as on the way?)

- **Output:** yes, to `front-iter2` only. The agent named the conflict: the BE-24 decision (10-17)
  keeps the departure rule, and 1 km was its own, unmeasured value, chosen from the code without
  asking the teammate for logs. It held the `main` merge and offered three options. On the second
  question: the normal rule is unchanged (150 m out twice, or 80 m in 60 s); 1 km applies only to
  fixes that used to be discarded
- **Decided by the team:** keep the change. Kim Jinho checked it on his phone, and Kim Sooyeon
  merged `front-iter2` into `main` on 10-20 (`4cdba2d`)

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

### LLM key: 10-19 14:18 → 15:15 (Kim Jinho)

Before:

> .env에 키 넣었는데, 되는지 확인해줘

(I put the key in .env; check that it works.) Output: a configuration check only. With no base URL
set, the call would go to OpenAI, and the key did not look like an OpenAI key, so the agent did not
send it.

After, in two steps:

> OpenAI 키가 맞긴 할건데, 한 번 응답을 받아봐

> OpenRouter의 키래.

(It should be an OpenAI key; get an actual response. / I'm told it's an OpenRouter key.) Output:
one real call per provider. OpenAI answered 401 `invalid_api_key` in 0.7 s. OpenRouter's key check
answered "Missing Authentication header" rather than "User not found", so the value was not an
OpenRouter key either. Kim Jinho replaced it ("openai_api_key 수정했는데, OpenAI나 OpenRouter에
닿는지 봐봐", 15:15), and a summary came back through OpenRouter in 1.5 s, passing the server's
checks.

Then, at 15:30:

> openai/gpt-4.1-mini 말고 다른 회사의(claude등)의 다른 모델들까지 다 테스트해보고, 제일 좋은 모델로 해줘

(Test models from other companies too, Claude and the rest, not just openai/gpt-4.1-mini, and use
the best one.) Output: 23 models from 13 vendors through the server's own summary checks;
`google/gemini-4-argon` passed 42 of 42 (median 4.6 s, $0.0027 a call) and was set in `.env`. The
shared server needs the same three values in Render.
