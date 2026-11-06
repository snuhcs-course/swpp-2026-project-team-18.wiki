# AI Collaboration Report — Iteration 3 — Prompt Log

Prompts for [AI Collaboration Report — Iteration 3](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-3),
quoted verbatim as Kim Sooyeon sent them to Claude (sections 1–2) and Park Junha to Claude Code
(sections 3–4), with an English gloss. Kim Jinho's prompts are to be added. Times are KST; Park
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
