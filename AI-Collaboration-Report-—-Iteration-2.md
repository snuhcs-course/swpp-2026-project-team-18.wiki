# AI Collaboration Report: Iteration 2 (2026-10-12 ~ 2026-10-23)

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-10-21 | Iteration 2 |

Written by: Kim Sooyeon (PM, QA) · Contributors: Kim Sooyeon, Kim Jinho, Park Junha<br>
Tools used: Claude (Opus), Kiro<br>
Full prompt log: [AI Collaboration Report — Iteration 2 — Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-2-%E2%80%94-Prompt-Log)

**How we reviewed the history.** Kim Sooyeon's eleven Claude threads (10-12 ~ 10-21) were read in
full, agent replies included. Her local Claude Code sessions were exported with the course Session
Exporter, with the API key, the demo password and names redacted, and read as source material
_(export pending)_. Neither is attached. _Kim Jinho, Park Junha: add how you reviewed yours._

---

## 1. Where AI Was Used

| Work | Who · tool | Where to check |
| --- | --- | --- |
| Testing plan, coverage tooling, repository and device tests, emulator CI job, backend unit/integration split | Kim Sooyeon · Claude | `927cfd9`, `b7b519c`, `945715a`, `ee1cda8`, `11a8081`, `44ecd5e`; [Testing](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter2%E2%80%90testing) |
| End-to-end runner fixes (Windows, API 37) | Kim Sooyeon · Claude | `5b215c2`, `17d65a1`, `83b8eaa`, `7080e51` |
| Bug diagnosis: infinite loading, arrival flow, silent alarm | Kim Sooyeon · Claude | PR #4 (`4733124`); prompt log 1, 2, 5 |
| Req & Spec and Design v2.0, Oct 12 and 17 meeting logs, Testing page | Kim Sooyeon · Claude | Wiki `9202f8e`, `cc386cb`, `e5a93c9`, `b5b868c`, `34a1c97` |
| Frontend (`front-iter2`) | Kim Jinho · _tool_ | _to be filled in_ |
| Backend (`back-iter2`) | Park Junha · _tool_ | _to be filled in_ |

**Not used, on purpose:** what to test and when it is done, the hands-on QA on a phone and its
feedback list (Oct 17 log), which demo segments to keep, and the slides. AI-written commits carry a
`Co-Authored-By: Claude` trailer (15 commits; `927cfd9` is authored as Claude).

## 2. Prompt History (excerpt)

Kim Sooyeon → Claude, verbatim. Other members: prompt log, sections 6–7.

1. [10-14 19:07] "앱 사용해보니까 도착 관련 처리가 잘 안 되는 것 같아. 현재 도착 처리가 어떻게
   되어있는지 확인해줘. 프론트와 백 구분해서." → four suspects with `file:line`, which went into the
   Oct 12 log's backend tasks and became BE-24 (`3f8ab8d`, Park Junha)
2. [10-16 23:48] "…현재 구현된 코드들 기반으로 unit & integration testing 코드 작성하거나 실제
   git에서 CI 돌릴 건데, 현재 우리 프로젝트에서 어떻게 진행해야 할지 plan 짜줘." → a
   five-step plan, carried out step by step
3. [10-21 14:01] "실제 기기로 테스트해봤는데 알람도 안 울리고 이동할 때 초록색으로 뜨는 게 아니라
   '이동 기록 없음' 이렇게 떠. 와이파이가 연결 안 돼서 그럴 수도 있는데, 원인을 알려줘" →
   narrowed to the route-refresh path, where a bug was found and fixed in PR #4 (`4733124`); prompt
   log 7

## 3. What AI Did Well

- **The testing plan, carried out and verified.** Five steps in five days: the app's Data layer
  went from 17.0% to 56.4% line coverage, the backend split into 702 unit and 522 integration tests,
  and `train_models` went from 0% to 100%. Every step ran on the PC before it was pushed; CI is
  green on all four jobs ([run 82](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/39523533156)).
- **Root causes from code and logs.** The infinite loading (10-12) took under five minutes: a token
  refresh deadlocked on a second 401, shown by the logcat line where the refresh never returned.

## 4. Hallucinations and Errors

| What the AI asserted or did | Why it was wrong | How we caught it | Cost |
| --- | --- | --- | --- |
| 10-12: mixing preparation blocks in one regression "biases the slack slope upward" | Slack already subtracts the remaining planned time | Kim Sooyeon challenged the explanation; recomputing an example showed slack is the same for every on-schedule block | Retracted after 47 min, before it became a backend request |
| 10-18: the AI-reflection slide used the Phase A contrast rule as proof that code and tests share a misunderstanding | That case was caught in design review, before any test ran | Kim Sooyeon asked when and where it happened | It corrected itself and proposed `ebd9569` |
| 10-21: three causes in turn for the silent alarm | The server plan was fine (09:18), and the app was used at 10:36 | Her facts, then a read-only account check | A real bug fixed (PR #4); the cause is still unconfirmed |
| 10-17: repository tests from `b7b519c` broke once both iter2 branches merged | Written against the pre-merge API | `main` CI went red | Fixed the same day (`73859f8`) |

The PC sessions also broke the "work only in the `swpp-coverage` worktree" rule twice: a deny rule
left on `.git` (GitHub Desktop lost the repo) and two overwritten images, which the agent reported.

## 5. Prompt Revisions

- **LLM summary** (prompt log 8). Before (10-18 17:47): "LLM summary 기능이 백엔드 프론트엔드
  모두 구현돼있어? 실제 화면에서는 어떤 페이지로 확인할 수 있어?" got an answer from reading the code:
  the feature exists, and which screen shows it. After (17:51): "실제로 요약이 오는지 확인해봐." The
  AI ran `probe_report_summary` on the PC and showed the result: a summary written by the model in
  1.8 s, with the server's number check passed. Asking it to run the feature, not describe it,
  turned a claim into evidence.
- **Silent alarm** (prompt log 8). Before (10-21 14:01): symptoms only, "알람도 안 울리고 … '이동
  기록 없음' 이렇게 떠", which got a generic list of causes (alarm never registered, notification
  permission, battery saving) and questions back. After (14:06): "잘 설정해뒀고 켜져있는데 안 울린
  거야. 알람은 이틀 전쯤에 설정해뒀어." Saying the alarm was on and set two days earlier ruled out
  a missed registration and pointed the AI at what runs in between: the route refresh every 15
  minutes in the three hours before the alarm. There it found the bug fixed in PR #4 (`4733124`): a
  failed refresh blanked the alarm time and the app cancelled the alarm. State what you already
  know works, not only the symptom.

## 6. Manual Fixes and Why

- **Wiki text.** Kim Sooyeon cut sentences rather than re-prompting: internal notes from Testing
  (`b42e915`), claims we could not back from Req & Spec (`a08cccd`, e.g. "Without evidence it leaves
  a value blank"), a device detail from the Oct 17 log (`a2bee60`). Deleting a line was faster, and
  what the team claims is the team's call.
- **Pushes.** The cloud session could not push (403) and the PC session's rules blocked commits, so
  she applied the AI's patches and pushed them herself, and opened and merged PR #4.

## 7. Takeaway for Iteration 3

- Ask the AI to run it and show the result, say what already works rather than only the symptom,
  and check where a number came from before it goes into the wiki.
- Commit or drop AI fixes left in a working tree: the token-refresh fix from 10-12
  (`AuthInterceptor.kt`) was still uncommitted on 10-21 and a suspect in the silent alarm.
