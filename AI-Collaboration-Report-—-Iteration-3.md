# AI Collaboration Report: Iteration 3 (2026-10-26 ~ 2026-11-06)

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 (draft) | 2026-10-30 | Structure; commit facts on `main` `af9f8c7` |
| 0.2 | 2026-11-05 | Kim Sooyeon's part (backend), sections 1–7 |
| 0.3 | 2026-11-06 | Park Junha's part (PM), sections 1–7 and prompt log 3–4; counts on `main` `5dc51ef` |

Written by: Kim Sooyeon (backend), Park Junha (PM) · Contributors: Kim Sooyeon, Kim Jinho, Park Junha<br>
Tools used: Claude (Opus 5.5) in Claude threads and Claude Code; _Kim Jinho's tools to be added_<br>
Full prompt log: [AI Collaboration Report — Iteration 3 — Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-3-%E2%80%94-Prompt-Log)

**How we reviewed the history.** Kim Sooyeon: all seven backend Claude threads (10-26 ~ 11-04),
agent replies included. They were checked against the progress log in the iteration 3 todo
(entries 4-1 ~ 4-33) and the commits on `main`. Park Junha: his one Claude Code session in the
desktop app (10-30 ~ 11-06), prompts and replies, checked against the wiki commits and the files
it produced. Kim Jinho: _to be added_. Raw sessions are not attached.

---

## 1. Where AI Was Used

| Who · tool | Work | Where to check |
| --- | --- | --- |
| Kim Sooyeon · Claude | Learning: prep time from GPS departures, alarms recomputed after learning without a route lookup, safety buffer from lateness history, walking-speed and time-of-day factors | `51dc964`, `df7101a`, `9e49bae`, `6e2caec`, `3d39fc8` |
| Kim Sooyeon · Claude | Routes: default route from past choices, varied transit candidates (3 → 5 → 7), bus-number variants merged into one card, a switch suggestion when late in transit | `32f68e9`, `4039c68`, `6144d7e`, `3d39fc8` |
| Kim Sooyeon · Claude | Accounts and events: manual arrival, event edits, Kakao/Google sign-in, token revocation, "not attended", the frontend's requests R3-1 ~ R3-11, event-create errors | `036b6e0` … `c4c8a61`, `7a8ee13` … `99c8297`, `6fb05e9` |
| Kim Sooyeon · Claude | Checks: read-only queries on the production DB, the nightly training logs, the phone over adb | todo 4-17, 4-18 |
| Park Junha · Claude Code | PM checks: the remaining-work list against the code (it became the TODO section of the 11-02 meeting log), which docs were stale (`b6a001b`), who made which commits, and the training failure of 10-29; the wiki's Iteration 3 structure (10-30) and its v3.0 update, test counts and coverage, and the submission files (11-06) | wiki `76d8980` and the 11-06 commit; prompt log 3–4 |
| Kim Jinho · _tool to be added_ | App: everything in `front-iter3` (24 commits, 11-02 ~ 11-03), from the edit screen to social sign-in and the logo; Figma F-18 ~ F-45 | `12ba612` … `d79fb67`; [`docs/iter3/front-iter3.md`](https://github.com/snuhcs-course/swpp-2026-project-team-18/blob/main/docs/iter3/front-iter3.md); _his part to be added_ |

**Not handed to AI:** the policy numbers (buffer floor 4 min and default 5 min, the prep-learning
window, grouping only on identical stop names, no in-transit alert when not late), pushes to `main`,
Render deploys and environment variables, the Kakao and Google console setup, and every command that
writes to the production DB. From 10-31, Kim Sooyeon made all commits herself (`a62269a`, `3d39fc8`);
the 24 earlier ones carry Claude as the author. Park Junha kept for himself the decision to keep
Iteration 3 in the same requirements and design pages, leaving the `dev` branch out of the
submission, the in-class heuristic evaluation, the hours in the schedule, and the approval of each
wiki push. AI-written code is also marked by `Partly AI-generated (Claude)` comments (394 in `APP`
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

## 4. Hallucinations and Errors

| What the AI asserted or did | How we caught it | Cost |
| --- | --- | --- |
| 10-30: walking-speed learning looked for walk trips by the value `"walk"`; the tests used `"walk"` too, but the stored value is `"도보"` | Claude, the next day, while working on rerouting | Walking speed would never have been learned; the bundle sent on 10-30 was dropped before deploy |
| 10-26: past events stay on the home list "because the server sends no arrival status"; a 200-event limit made P0 | Kim Sooyeon: it clears after any action, so the app does not reload | Priorities reworked; three backend P0 items became one |
| 10-30: the Iteration 3 testing draft said the work "went on `back-iter3`" | Claude's own check of the merge parents, before the draft was shown | One sentence; the server commits had gone straight to `main` |
| 10-30: asked who did which work, it could only report the git author (Claude) and GitHub's push events, which listed no push for 13 of the 17 commits | Park Junha; the schedule's role table (backend: Kim Sooyeon) settled it on 11-06 | Authorship left "unconfirmed" in one report |
| 11-06: a first draft marked the pre-departure check (AT-55) as seen on the emulator | Re-reading `front-iter3.md`, which says unit tests only | Corrected before the wiki push |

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

## 7. Takeaway for Iteration 4

- Have test data come from stored values or real API responses, not from values the AI makes up.
- Give a real case (origin, destination, my set value) instead of "more varied" or "some percent".
- Before an AI-made threshold ships, ask where the number came from.
- Ask for the commit or the file and line behind every "done", and check authorship against the
  team's role table, not the git author.
