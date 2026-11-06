# AI Collaboration Report — Iteration 3 — Prompt Log

Prompts for [AI Collaboration Report — Iteration 3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-3),
quoted verbatim as Kim Sooyeon sent them to Claude (sections 1–2) and Park Junha to Claude Code
(sections 3–4), with an English gloss. Kim Jinho's prompts to Kiro (sections 5–16) are reworded; see the note above section 5. Times are KST; Park
Junha's are given by date. Outputs are summarized with their commits.

---

## 1. [10-28 15:58 → 16:29] Safety buffer from lateness history

The first message quoted the todo item:

> 버퍼 10분 관련된 학습도 진행하고 있어? 추가(10-26): 지각 이력으로 버퍼 조정. 최근 N건 도착 관측에서 지각 횟수·평균 여유(도착 시각 − 일정 시작)를 구해, 지각이 거의 없고 여유가 크면 줄이고 지각이 잦으면 늘린다(상·하한 예: 0~15분). 표본이 적으면 기본값 유지. 이미 확률 모델(τ)이 지각 위험을 다루므로 버퍼와 이중 반영되지 않게 정리 필요. 리포트에도 "버퍼 n분 → m분으로 조정한 이유"를 남긴다. 이것 관련 구현 진행하자.

(Is the 10-minute buffer learned too? The todo item: adjust the buffer from lateness history, lower
it when there is hardly any lateness and raise it when lateness is frequent, 0–15 minutes; keep the
default with few samples; don't double-count what τ already covers; write the reason in the report.
Let's implement it.)

- **Handed to AI:** the rule and its implementation
- **Output:** the buffer was not learned (always `fixed`). Claude proposed: raise it when there are
  two or more late arrivals and at least one more than τ's promised on-time rate predicts; lower it
  by 2 minutes when no morning was late and every arrival came before the planned arrival time;
  range 0–15 minutes, at least five mornings

Follow-ups, in order:

> • 줄임: 지각 없이 모든 아침이 계획한 도착 시각보다 먼저 왔으면 2분 줄여. 범위는 0~15분이고, 아침이 5번 안 되면 기본 10분 그대로야.<br>
> <br>
> 한 번이라도 지각 했으면 안 줄여?<br>
> <br>
> 아침 3번 정도 돼도 조정 가능하게 해줘. 늘림 로직도 구체적으로 설명해주고

> 줄이는 거는 몇 분 늦었는지 기반으로 조정하는 거야?

> 그러면 1, 2분 차이로 지각 안 했는데 2분이 줄어드는 상황이 발생할 수 있어 위험하지 않나?

> 그럼 하한을 4분으로 하자

(Quoting the "lower" rule: so one late morning blocks lowering? Let it adjust from three mornings,
and explain the raise rule. Is lowering based on how late I was? Then couldn't it lower by 2 minutes
after mornings that only just made it? Then make the floor 4 minutes.)

- **Output:** one late morning blocks lowering; the minimum went to three mornings. The raise is the
  median minutes late (1–5 per step). Lowering is always 2 minutes, because early arrivals are mostly
  τ's margin. A morning that only just made it used part of the buffer, so it blocks lowering too.
  Claude noted the risk near the floor and suggested raising it to 3–5 minutes. Range 4–15 minutes,
  1361 tests (`9e49bae`)
- **Decided by Kim Sooyeon:** no manual buffer setting (10-28); later the default went from 10 to 5
  minutes (11-02, `5dc51ef`), against Claude's suggestion to keep 10

## 2. [10-29 21:32 → 10-31 15:09] Varied transit routes

The first message quoted Claude's current selection rule:

> \* 가장 빠른 것<br>
> \* 환승이 가장 적은 것 (같으면 빠른 것)<br>
> \* 요금이 가장 싼 것 (요금을 모르는 경로는 빼고)<br>
> \* 지하철이 들어간 것 중 가장 빠른 것<br>
> \* 자리가 남으면 빠른 순으로 채워요. 앞의 세 개가 모두 다르면 지하철 몫은 못 들어가요.<br>
> <br>
> 최대한 다양한 옵션 나오게 추가하자.

(Fastest, fewest transfers, cheapest, fastest with the subway, then fill by speed. Let's add more so
the options are as varied as possible.)

- **Output:** up to five transit routes, with new criteria (least walking, subway only, bus only,
  mixed). Leftover slots go to routes with the most lines not yet shown, skipping those 1.5× or 20
  minutes slower than the fastest. 1565 tests (`4039c68`). Claude said it could not check against real
  Kakao responses (no key in the cloud)

Two days later, from a real search:

> 현재 내 위치에서 홍대입구역으로 찍었을 때 5519 -> 152 -> 2호선 이렇게 뜨는데, 152 -> 2호선 이렇게 가는 걸 선택하려고 했거든. 근데 그게 안 뜨는 이유가 뭘까?

> 커밋은 이거까지 진행한 다음에 내가 할게. 지금처럼 PC에도 수정사항 반영되게 해주고, 보이는 경로 옵션도 최대 7개로 늘려줘.

(From here to Hongik Univ. Station it shows 5519 → 152 → line 2, but I wanted 152 → line 2; why isn't
it there? I'll commit after this; put the changes in the PC folder, and show
up to seven routes.)

- **Handed to AI:** fetching Kakao's raw routes on the PC and comparing them with the server's selection
- **Output:** Kakao did return 152 → line 2 (35 min, 2 min slower than the fastest). The server had
  filled all five slots with per-criterion picks, two of them over an hour (least walking 64 min, bus
  only 61 min), because the slowness cutoff applied only to leftover slots. Fix: the cutoff now
  applies to every pick except fewest transfers. Leftover slots go first to routes whose first
  vehicle is new, and the limit is seven in the server and the app. The real response became a test
  (1684 backend tests, 10 of 10 mutants caught, 739 app unit tests on the PC); committed by Kim Sooyeon
  (`3d39fc8`)

## 3. [10-30] Remaining work, checked against the code

The first message pasted the team's remaining-work list (the 10-22 and 10-26 items, and the
"Partial" and "Known bugs" lists of the README), then asked:

> 이거 이전 개발 iteration에서 아직 끝내지 못한 작업 기준으로 정리한건데, 여기서 실제로 지금 해결된거 / 안된거 나눠서 간략하게 보고해줘.

> 그리고 추가로 레포에서 TODO나 할일 tracking하고 있는지도 알아보고 알려줘.

(This is the list of what the previous iteration left unfinished. Split it into what is solved now
and what isn't, briefly. Also find out whether the repository tracks TODOs.)

- **Handed to AI:** reading the commits since Iteration 2, the docs and the code
- **Output:** 2 items done, 8 done on the server but not in the app, the rest not done, each with
  a commit or a file and line. The app had changed in only two commits since 10-19. TODOs lived in
  `task.md`, the "앱이 할 일" sections of `docs/iter3/` and the README; GitHub Issues were unused
- **Next decision:** the split became the TODO section of the 11-02 meeting log, and the app items
  went to `front-iter3`

## 4. [10-30] Who did which work

> "해결됨"과 "서버만 되고 앱에는 연결 안됨"과 관련된 커밋들을 작업 단위로 묶어서 각각 commit author 뽑아서 누가 한 작업인지 표로 간략하게 보고해.

(Group the commits behind "solved" and "server only, not in the app" by work item, pull each one's
author, and show who did what in a short table.)

- **Output:** the server commits carried Claude as the git author; GitHub's push events showed
  Kim Sooyeon's account for 4 of them and nothing for the other 13, so the table said
  "unconfirmed". On the way it found the deployed server at 0.12.0 while `main` was 0.14.0, and the
  10-29 training run stopped at `migrate --check`
- **Next decision:** the deploy lag went to the 11-02 meeting

---

Kim Jinho handed his items to Kiro in two long messages: the backend's todo with the team's Notion
page on 11-01, and the Notion leftovers on 11-03. Sections 5–16 state each item as its own
instruction, mostly in the words of the Notion page; they are not the messages as sent. Times run
from the handover to the commit. One rule covered every screen (11-01 16:13, verbatim): "디자인적인 부분은
figma에 먼저 쭉 작업을 한 뒤 실제 구현까지 하도록 해줘" (work out the design in Figma first, then implement it).

## 5. [11-01 → 11-02 15:57] Past events on the upcoming list

> 다가오는 일정에 같은 날 지난 알람이 계속 떠 있어. 도착 처리가 안 돼서 그런 건지 보고 고쳐줘. 그리고 왜 이렇게 느린지도 봐줘.

(The upcoming list keeps showing alarms that already passed today. See whether arrival handling is
the reason, and fix it. Also look at why it's so slow.)

- **Output:** it was not arrival handling: the list was filtered only when Home loaded, as the
  backend's todo had found. Home now reloads when you come back to it, at most once a minute, and
  filters again when the next event starts or its trip ends. A started event stays until it arrives,
  or until an hour after its start, and the server is asked only for events from five hours ago
  (`12ba612`). Profile and events now load at the same time; the rest of the wait was left to the
  backend. Unit tests `HomeListTest`; on the emulator the request carried `from` = now − 5 h

## 6. [11-01 → 11-02 16:11] Departure and arrival buttons

> 도착 판정을 버튼으로도 할 수 있게 해줘. 자동으로 도착이 판정되면 그 버튼은 비활성화하고. 출발로 자동 판정된 경우에도 '출발' 버튼이 계속 떠 있는데, 그것도 비활성화해줘.

(Let me mark the arrival with a button too, and disable it once an arrival is detected
automatically. The "출발" button also stays up after a departure is detected; disable that as well.)

- **Output:** the app had no "출발" button. What kept coming back after leaving was the "기록 끝내기"
  (finish the morning record) screen, so the tracking service now closes the morning record on a GPS
  departure or an arrival (`12ba612`). "도착했어요" on the trip card and the tracking notification
  records a manual arrival and disappears once any arrival exists. After a tap, GPS keeps listening
  for three more minutes, because the server prefers a GPS arrival (`b5ef865`). Unit tests
  `MorningCloseTest` and `ManualArrivalTest`; on the emulator the button showed during a trip

## 7. [11-01 → 11-02 16:41] The "다시 계산" button and the applied-alarm card

> 알람 결정 페이지에 '다시 계산' 버튼이 굳이 필요한지 봐줘. 그리고 '적용 알람' 부분은 정보가 너무 많아. 꼭 필요한 것만 남겨줘.

(See whether the decision page really needs the "recalculate" button. And the "applied alarm" part
has too much on it; keep only what's needed.)

- **Output:** the button was no longer needed, because the server now recomputes after routine
  changes and nightly learning; it is gone, and saving a routine reloads Home and the device alarms
  (`83ec171`). The applied-alarm card keeps the alarm time and the on-time probability; the route
  basis, the fallback warning and the computed time moved into the "계산 방법" card. On the emulator the
  card showed only the time and the probability line

## 8. [11-01 → 11-02 16:52] The default route

> 경로 선택 화면에서 최단 후보 말고, 전에 골랐던 이동수단이 기본으로 선택되게 바꿔줘.

(On the route choice screen, select the mode I chose before by default, not the fastest candidate.)

- **Output:** the screen opens on the server's `preferred_key`, with a caption saying which kind it
  is: the last pick for the same destination, else the most used mode. If neither exists, it opens
  on the fastest (`9b5b35d`). In the same commit, routes that differ only by bus number became one
  card listing every bus, as the backend's todo asked. Unit tests `RoutePreferenceTest`; on the
  emulator the merged card listed both buses at each stop

## 9. [11-01 → 11-02 17:05] Editing after the alarm is set

> 알람을 정하고 나면 일정을 못 고쳐서 불편해. 고칠 수 있게 해줘. 수정 페이지 구성은 추천안으로 정하고, 나중에 팀이랑 바꿀 수 있게 정리해줘.

(Once the alarm is set I can't edit the event, which is annoying. Make it editable. Lay out the edit
page as you recommend, and write it down so the team can change it later.)

- **Output:** "일정 수정" on the alarm decision screen opens the add screen in edit mode (`9616680`);
  this layout is the AI's recommendation, listed in `front-iter3.md` for the team to confirm. Only
  changed fields are sent, and clearing a field sends an explicit null. Changing the place or the
  origin re-picks the route, and a recurring occurrence says that only this one changes. After
  saving, the plan, Home and the device alarms refresh. Unit tests `EventEditPatchTest`; on the
  emulator the screen opened filled in

## 10. [11-01 → 11-02 17:05] Prep time when the origin is not home

> 출발지가 집이 아니면 준비 시간이 아예 빠져. 친구 집처럼 다른 데서 자고 바로 나가는 날은 준비 시간이 들어가게 해줘.

(When the origin isn't home, prep time is dropped altogether. On days I sleep somewhere else, like a
friend's place, and leave from there, include it.)

- **Output:** when the origin is not home, the add and edit screens show a switch "여기서 자고 출발해요 (준비
  시간 포함)" (`9616680`). On sends `include_prep: true`; off sends null, so the server's usual rule
  applies. Choosing one of the saved homes (section 14) turns it on

## 11. [11-01 → 11-02 18:14] A faster route when running late

> 이동 중에 지금 경로로 가면 늦을 것 같으면, 더 빨리 도착하는 경로로 바꾸자고 알려줘. 버스나 지하철을 타고 있을 때나 거의 다 왔을 때는 띄우지 말고.

(If the current route will make me late during a trip, tell me to switch to one that arrives
earlier. Not while I'm on a bus or subway, or when I'm nearly there.)

- **Output:** when the server's live check says another route arrives earlier, the app shows one
  heads-up notification per route and a card under the trip progress (`5f24a92`). Switching changes
  this trip only (`POST /api/events/{id}/reroute`). It stays quiet while riding (6 m/s for two
  minutes) and within 5 minutes or 400 m of arrival. Unit tests `RerouteAlertTest` and
  `RerouteRepositoryTest`; on the emulator, a trip made late showed "지금 경로로는 20분 늦어요", and switching
  returned 201

## 12. [11-01 → 11-02 18:49] Iteration 2's four known bugs

> iter2에서 남은 버그 네 개도 고쳐줘. 앱을 다시 켜면 도착 결과가 사라지고, 추적 서비스가 다시 시작되면 이동 중 상태랑 실시간 경로가 없어져. 지도는 응답이 느릴 때 연속으로 끌면 두 배로 움직이고, 살짝만 집어도 줌이 한 단계 바뀌어.

(Fix the four bugs left from Iteration 2: the arrival result is gone after the app restarts; the
moving state and the live route are lost when the tracking service restarts; the map moves twice as
far when dragged repeatedly while a response is slow; and a small pinch changes the zoom a whole
level.)

- **Output:** arrivals are kept on the phone (three days, 30 entries) and filled in from the
  server's arrival records. A restarted tracking service resumes the trip with its departure time,
  and stops if the event has already arrived (`2412ccf`). Both maps share one gesture transform: on
  release the camera moves to what was on screen, at the scale shown, and pinches under about 1.34×
  in or 0.75× out keep the zoom level (`5cad0a6`). Unit tests `ArrivalLedgerTest`, `TripResumeTest`
  and `MapCameraMathTest`; on the emulator one drag made one map request

## 13. [11-01 → 11-02 19:51] The app logo

> 앱 로고 만들어줘. 우리 앱 색으로 시안을 Figma에 몇 개 그려 보고, 추천하는 걸로 아이콘이랑 시작 화면에 넣어줘.

(Make an app logo. Draw a few concepts in Figma in the app's colors, and put the one you recommend
in the icon and the splash screen.)

- **Output:** three concepts in Figma. The AI recommended concept A (a ring, a dot and a stopwatch
  crown, in the accent color on the app's navy) and noted it for the team to change (`5206719`). It
  became the adaptive and themed launcher icons and the Android 12+ splash, checked in emulator
  screenshots

## 14. [11-01 → 11-02 20:04] Several homes

> 본가처럼 집이 바뀌는 경우도 쓸 수 있게 집을 여러 개 설정하게 해줘. 서버에 아직 집 목록이 없으면 일단 폰에 저장해서라도.

(Let me set several homes, for when home changes, like my family's place. If the server has no home
list yet, keep them on the phone for now.)

- **Output:** Settings lists other homes under the default one, with "기본으로" and delete (`44fd887`).
  They are kept on the phone per account, up to five, and shown first when choosing an origin;
  choosing one includes prep time. "기본으로" makes it the server's home and keeps the old one in the
  list. The server side became request R3-2. Unit tests `SavedHomesTest`

## 15. [11-03 01:48 → 04:27] What is left in the Notion page

> 노션의 내용에서 남은 할일을 파악해줘

(Find what is still left to do in the Notion notes.)

- **Handed to AI:** checking each item of the Notion page against the code and the commits
- **Output:** a status for every item. Four frontend items were still open: email account features,
  stops and a late cause on the trip screen, replanning before departure, and a check that "지각 위험
  바꾸기" works. Figma F-36 ~ F-45, then `1afd2ba` (email format check, password toggles, the
  remembered email, and the reset and change screens), `d536853` (stops and the late cause),
  `579ca42` (a faster route offered before the alarm) and `c3235a7` (a route check at alarm
  dismissal and before departure). The emulator check found the new stops card empty and fixed it
  (`5adfeaa`), and saw the risk change work: 3:47 → 3:45 with "안전", τ 0.97, and the device alarm
  moved. The server endpoints still missing became requests R3-9 ~ R3-11. Unit tests went from 877
  to 950, after the review fixes (`d79fb67`)
- **Decided by Kim Jinho:** frontend items only
- **Next decision:** "새 커밋도 다 합치고…" (10:51): merged into `main` as `4cf02dd`, with the four CI jobs
  green

## 16. [11-01 → 11-03 04:06] Requests for the backend, written for an agent

> 백엔드 작업자에게 요청할 건 agent-friendly하게 다듬어줘

(Polish what we ask of the backend so an agent can work from it.)

- **Handed to AI:** writing each server part the app could not do as a request the backend's agent
  can implement as written
- **Output:** `docs/iter3/backend-requests.md`, R3-1 ~ R3-11 (`96e5236`, `cd6b53f`). The requests
  name the file and line they are about, or give the exact path, the request and reply JSON, and the
  status and error codes, and each says what the app does until then. Among them: R3-9, the password
  reset and change endpoints the new screens call; R3-7, a 15-second limit on the whole LLM call,
  from the meeting's LLM feedback; R3-2, a saved-places API for several homes
- **Next decision:** Kim Sooyeon's commits for nine of them came on 11-03 at 11:51 ~ 12:04
  (`7a8ee13` … `99c8297`); the two left out were R3-4 (the console keys) and R3-5 (a setting to
  switch on later). Her password routes use the app's paths as written
