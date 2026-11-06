# AI Collaboration Report: Iteration 3 (2026-10-26 ~ 2026-11-06)

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 (draft) | 2026-10-30 | Structure; commit facts on `main` `af9f8c7` |
| 0.2 | 2026-11-05 | Kim Sooyeon's part (backend), sections 1–7 |
| 0.3 | 2026-11-06 | Park Junha's part (PM), sections 1–7 and prompt log 3–4; counts on `main` `5dc51ef` |
| 0.4 | 2026-11-06 | Kim Jinho's part (frontend), sections 1–4, 6–7 and prompt log 5–16 |

Written by: Kim Sooyeon (backend), Park Junha (PM), Kim Jinho (frontend) · Contributors: Kim Sooyeon, Kim Jinho, Park Junha<br>
Tools used: Claude (Opus 5.5) in Claude threads and Claude Code; Kiro with Claude Opus 5.5 and Sonnet 5.5 and the Figma MCP server<br>
Full prompt log: [AI Collaboration Report — Iteration 3 — Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-3-%E2%80%94-Prompt-Log)

**How we reviewed the history.** Kim Sooyeon: all seven backend Claude threads (10-26 ~ 11-04),
agent replies included. They were checked against the progress log in the iteration 3 todo
(entries 4-1 ~ 4-33) and the commits on `main`. Park Junha: his one Claude Code session in the
desktop app (10-30 ~ 11-06), prompts and replies, checked against the wiki commits and the files
it produced. Kim Jinho: the local file of his Kiro main session, 34 prompts (11-01 ~ 11-04) with
the replies, and the reports of its five workflow runs (31 step sessions), checked against the 24
commits of `front-iter3` and `docs/iter3/front-iter3.md`. Raw sessions are not attached.

---

## 1. Where AI Was Used

| Who · tool | Work | Where to check |
| --- | --- | --- |
| Kim Sooyeon · Claude | Learning: prep time from GPS departures, alarms recomputed after learning without a route lookup, safety buffer from lateness history, walking-speed and time-of-day factors | `51dc964`, `df7101a`, `9e49bae`, `6e2caec`, `3d39fc8` |
| Kim Sooyeon · Claude | Routes: default route from past choices, varied transit candidates (3 → 5 → 7), bus-number variants merged into one card, a switch suggestion when late in transit | `32f68e9`, `4039c68`, `6144d7e`, `3d39fc8` |
| Kim Sooyeon · Claude | Accounts and events: manual arrival, event edits, Kakao/Google sign-in, token revocation, "not attended", the frontend's requests R3-1 ~ R3-11, event-create errors | `036b6e0` … `c4c8a61`, `7a8ee13` … `99c8297`, `6fb05e9` |
| Kim Sooyeon · Claude | Checks: read-only queries on the production DB, the nightly training logs, the phone over adb | todo 4-17, 4-18 |
| Park Junha · Claude Code | PM checks: the remaining-work list against the code (it became the TODO section of the 11-02 meeting log), which docs were stale (`b6a001b`), who made which commits, and the training failure of 10-29; the wiki's Iteration 3 structure (10-30) and its v3.0 update, test counts and coverage, and the submission files (11-06) | wiki `76d8980` and the 11-06 commit; prompt log 3–4 |
| Kim Jinho · Kiro (Opus 5.5, Sonnet 5.5) and the Figma MCP | App: every frontend item of the backend's todo and the team's Notion page in `front-iter3` (24 commits, 11-02 ~ 11-03): from the edit screen to social sign-in and the logo, then email account screens, stops and a late cause in transit, and replanning before departure; emulator checks against a local server; Figma F-18 ~ F-45; backend requests R3-1 ~ R3-11, the LLM feedback among them | `12ba612` … `d79fb67`, merged as `dbe38da` and `4cf02dd`; [`docs/iter3/front-iter3.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/front-iter3.md); prompt log 5–16 |

**Not handed to AI:** the policy numbers (buffer floor 4 min and default 5 min, the prep-learning
window, grouping only on identical stop names, no in-transit alert when not late), pushes to `main`,
Render deploys and environment variables, the Kakao and Google console setup, and every command that
writes to the production DB. From 10-31, Kim Sooyeon made all commits herself (`a62269a`, `3d39fc8`);
the 24 earlier ones carry Claude as the author. Park Junha kept for himself the decision to keep
Iteration 3 in the same requirements and design pages, leaving the `dev` branch out of the
submission, the in-class heuristic evaluation, the hours in the schedule, and the approval of each
wiki push. Kim Jinho kept the Figma-first rule, the frontend-only scope and every merge into
`main`. The logo, the edit-screen layout and the trip thresholds were the AI's recommended picks,
listed in `front-iter3.md` for the team to change. His 24 commits carry his own account as the git
author because Kiro committed in his worktree. AI-written code is also marked by
`Partly AI-generated (Claude)` comments (394 in `APP`
and `backend` at `af9f8c7`, 639 at `5dc51ef`).

## 2. Prompt History (excerpt)

1. [10-28 16:22 → 16:29] Kim Sooyeon, on the buffer rule Claude proposed: "한 번이라도 지각 했으면
   안 줄여? 아침 3번 정도 돼도 조정 가능하게 해줘." … "그럼 하한을 4분으로 하자" → `9e49bae`
2. [10-31 14:56] Kim Sooyeon: "현재 내 위치에서 홍대입구역으로 찍었을 때 5519 -> 152 -> 2호선
   이렇게 뜨는데, 152 -> 2호선 이렇게 가는 걸 선택하려고 했거든. 근데 그게 안 뜨는 이유가 뭘까?"
   → a flaw in the candidate rule, fixed with seven candidates (`3d39fc8`)
3. [10-30] Park Junha, on the team's remaining-work list: "여기서 실제로 지금 해결된거 / 안된거
   나눠서 간략하게 보고해줘." → a split into done, server only and not done, each with a commit or
   a file and line; it became the TODO section of the 11-02 meeting log
4. [11-01 → 11-02 16:11] Kim Jinho (reworded): "…출발로 자동 판정된 경우에도 '출발' 버튼이 계속 떠 있는데, 그것도 비활성화해줘." →
   the app had no such button; the screen that kept coming back after leaving was "기록 끝내기", and it
   now closes on departure (`12ba612`)

## 3. What AI Did Well

- **Evidence over a guess** (Kim Sooyeon). For the alarm that did not ring on 10-27, she guessed it had
  been set too long ago. Over USB, Claude matched the phone's `exit-info` with Android Studio's
  `idea.log`: the Re-run/Stop on 10-26 had run `am force-stop`, which deletes an app's alarms. It took
  about six minutes. This follows up the silent alarm of Iteration 2, whose cause was never confirmed.
  The fix re-arms alarms at app start and shows missed ones (`a62269a`, 738 unit tests).
- **Checking that training really runs** (Kim Sooyeon). Asked to check it, Claude read the Actions
  runs (nine nightly successes) and queried the production DB read-only. Only one trip sample in the
  whole DB was usable; nine had no raw route time. This is the Iteration 2 takeaway put to use.
- **Real data as a test** (Kim Sooyeon). For the missing "152 → 2호선" route, Claude fetched Kakao's raw
  response on the PC and traced each selection step. The response became a regression test (1684
  backend tests, all ten mutants caught).
- **Status with evidence** (Park Junha). Each item of the 10-30 check named a commit or a file and
  line. It showed, for example, that past alarms stayed on Home because the top card never checked
  whether the alarm time had passed, not because of arrival handling, as the list guessed. The same
  check traced the 10-29 training failure to the deploy lag (server 0.12.0, `main` 0.14.0), which the
  11-02 meeting confirmed.
- **Checks on the emulator before review** (Kim Jinho). The app ran against a local server with a
  throwaway database, never the shared server, and trips were driven with mock GPS. This caught two
  of the AI's own bugs before review: tokens printed in debug logs (`30284f3`) and an empty stops
  card (`5adfeaa`). It also confirmed that changing the lateness risk works.
- **Meeting notes checked against the code** (Kim Jinho; prompt log 6). The meeting asked to disable
  a "출발" button after an automatic departure. The AI found no such button, traced the complaint to
  the "기록 끝내기" screen, and made that screen close on departure.

## 4. Hallucinations and Errors

| What the AI asserted or did | How we caught it | Cost |
| --- | --- | --- |
| 10-30: walking-speed learning looked for walk trips by the value `"walk"`; the tests used `"walk"` too, but the stored value is `"도보"` | Claude, the next day, while working on rerouting | Walking speed would never have been learned; the bundle sent on 10-30 was dropped before deploy |
| 10-26: past events stay on the home list "because the server sends no arrival status"; a 200-event limit made P0 | Kim Sooyeon: it clears after any action, so the app does not reload | Priorities reworked; three backend P0 items became one |
| 10-30: the Iteration 3 testing draft said the work "went on `back-iter3`" | Claude's own check of the merge parents, before the draft was shown | One sentence; the server commits had gone straight to `main` |
| 10-30: asked who did which work, it could only report the git author (Claude) and GitHub's push events, which listed no push for 13 of the 17 commits | Park Junha; the schedule's role table (backend: Kim Sooyeon) settled it on 11-06 | Authorship left "unconfirmed" in one report |
| 11-06: a first draft marked the pre-departure check (AT-55) as seen on the emulator | Re-reading `front-iter3.md`, which says unit tests only | Corrected before the wiki push |
| 11-02: tokens moved to Keystore-encrypted storage (`cf75443`), but the debug HTTP log still printed the `Authorization` header and token bodies | The AI's own emulator check that night | Fixed before the merge (`30284f3`) |
| 11-02: two new Figma frames named "⑦ 변형" although they are login screens, and two captions copied from other frames | The AI's own Figma check against the docs (11-03) | Renamed on 11-03 |
| 11-03: the new stops card looked up stops with the live route's key, which is never among the candidates from the origin, so it stayed empty | The emulator step of the same run | Fixed before review (`5adfeaa`) |

## 5. Prompt Revisions

- **Buffer rule** (Kim Sooyeon; prompt log 1). Claude first proposed 0–15 minutes and at least five
  mornings. Her questions on edge cases ("1, 2분 차이로 지각 안 했는데 2분이 줄어드는 상황") set three
  mornings and a 4-minute floor.
- **Transit variety** (Kim Sooyeon; prompt log 2). "최대한 다양한 옵션 나오게 추가하자" only added criteria
  (five routes). Naming the origin, the destination and the missing route let Claude reproduce it
  with real data and find the flaw.

## 6. Manual Fixes and Why

- **Pushes and deploys** (Kim Sooyeon): pushes from the cloud got 403, and the PC's Claude Code blocked
  pushes to production, so she pushed `main` and redeployed Render herself. When the 10-29 deploy
  failed, Claude caught it from `/api/health` (0.12.0, not 0.14.0).
- **Production DB writes** (Kim Sooyeon): Claude wrote the demo-cleanup script and listed what it
  would delete, and she ran it. No backend code was edited by hand this iteration, so there is no
  "manually fixed" marker in the code.
- **Wiki and submission** (Park Junha): he read the wiki diff before each push and approved it in
  chat. The heuristic evaluation results and the hours and tokens in the schedule come from the
  team, not from the AI.
- **Merges and pushes** (Kim Jinho): Kiro committed and pushed `front-iter3` itself, but merged into
  `main` only when he said so (`dbe38da`, `4cf02dd`).

## 7. Takeaway for Iteration 4

- Have test data come from stored values or real API responses, not from values the AI makes up.
- Give a real case (origin, destination, my set value) instead of "more varied" or "some percent".
- Before an AI-made threshold ships, ask where the number came from.
- Ask for the commit or the file and line behind every "done", and check authorship against the
  team's role table, not the git author.
- Check each meeting note against the code before building it.
- Write requests for another team's agent with the file and line, or the exact API, JSON and error
  codes.
- Run each feature on the emulator against a local server before review.
