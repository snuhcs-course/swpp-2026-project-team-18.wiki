# AI Collaboration Report: Iteration 2 (2026-10-12 ~ 2026-10-23)

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-10-21 | Iteration 2 |
| 1.1 | 2026-10-22 | Kim Jinho's part: review method, sections 1–5 and 7; prompt log 6–8 and 10 |
| 1.2 | 2026-10-22 | Park Junha's verification questions and evidence; prompt log 9–12, revisions moved to 13 |
| 1.3 | 2026-10-22 | How Kim Sooyeon's history was reviewed, as done |

Written by: Kim Sooyeon (PM, QA) · Contributors: Kim Sooyeon, Kim Jinho, Park Junha<br>
Tools used: Claude (Opus), Kiro (Opus, Fable), Codex Desktop (`gpt-6.1-sol`)<br>
Full prompt log: [AI Collaboration Report — Iteration 2 — Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-2-%E2%80%94-Prompt-Log)

**How we reviewed the history.** Kim Sooyeon's eleven Claude threads (10-12 ~ 10-21) were read in
full, agent replies included; the sessions that ran on her PC were checked through their reports
in those threads and the commits they made. The threads are not attached. Kim Jinho's Kiro history was read from the session files
Kiro keeps on his PC: the 34 prompts he typed in the main session (10-13 ~ 10-22) with the agent's
replies, and the 19 workflow-step sessions they started on 10-13, whose reports were checked
against the commits they named. For Park Junha, selected exchanges in the local Codex message
records were reviewed alongside timestamps and model metadata, Git commits, verification
documents and saved test/E2E results. Four prompts are retained
in prompt log 9–12, with UTC timestamps converted to KST. Raw Codex session files are not attached.

---

## 1. Where AI Was Used

| Work | Who · tool | Where to check |
| --- | --- | --- |
| Testing plan, coverage tooling, repository and device tests, emulator CI job, backend unit/integration split | Kim Sooyeon · Claude | `927cfd9`, `b7b519c`, `945715a`, `ee1cda8`, `11a8081`, `44ecd5e`; [Testing](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/team18%E2%80%90iter2%E2%80%90testing) |
| End-to-end runner fixes (Windows, API 37) | Kim Sooyeon · Claude | `5b215c2`, `17d65a1`, `83b8eaa`, `7080e51` |
| Bug diagnosis: infinite loading, arrival flow, silent alarm | Kim Sooyeon · Claude | PR #4 (`4733124`); prompt log 1, 2, 5 |
| Req & Spec and Design v2.0, Oct 12 and 17 meeting logs, Testing page | Kim Sooyeon · Claude | Wiki `9202f8e`, `cc386cb`, `e5a93c9`, `b5b868c`, `34a1c97` |
| Screens, reports and data logging from the PM's frontend list: one-route map for walk and bike, a clock dial for prep time, wording fixes; weekly (⑧) and detail (⑨) reports with a server-written summary; plan history, alarm and API logs | Kim Jinho · Kiro workflow (design, review and gate steps in separate sessions) | `ac29183` … `6c3caad` (21 commits); `docs/iter2/`; prompt log 6 |
| Map accuracy and previews for every mode, calendar link (⑱) and switches (⑯), Google and Kakao calendar notes, the "still preparing" fix | Kim Jinho · Kiro | `e8339ea`, `798d300`, `b844e80`, `aa0b9d1`, `ef584bf`; prompt log 7, 8 |
| Figma frames F-0~F-17 and the board layout | Kim Jinho · Kiro (Figma MCP) | `docs/iter2/figma-changes.md`; `a153148`, `d703f21` |
| Sensor research on departure and arrival detection | Kim Jinho · Kiro | [Oct 17 log](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/Oct-17-Meeting-Log), "Follow-up research" |
| LLM key check and summary model choice | Kim Jinho · Kiro | `.env` only; prompt log 13 |
| Before/after regressions, independent rechecks and emulator evidence for backend/app changes (`back-iter2`) | Park Junha · Codex | `4939c8e`, `20e2c0a`, `d434097`, `58dbda0`; prompt log 9, 10, 12 |
| Checking local configuration and real dry-run/train results for the learning workflow | Park Junha · Codex | `440253b`, `f258194`, `0c1c360`; prompt log 11 |

**Human decisions and work:** final scope, policy and delivery approval, the hands-on QA on a
phone and its feedback list (Oct 17 log), which demo segments to keep, and the slides. Park Junha
set failing-before/passing-after checks as a condition, requested independent rechecks, questioned
what the screen evidence and local configuration actually showed, and required a final rerun.
Codex executed the tests and image inspections; these were developer-directed checks. The Claude commits counted here carry a
`Co-Authored-By: Claude` trailer (15 commits; `927cfd9` is authored as Claude). Junha's Codex work is
traced through the session records, commits and verification results in prompt log 9–12.

**Kim Jinho, not handed to AI:** what to build beyond the PM's list (the clock dial at sign-up, a
prose summary, recording what the app sends and receives), the scope cuts (Everytime and `.ics`
import left out, the multi-user frames set aside in Figma), the checks on his phone, and the LLM
key, which he entered himself. The AI-written code in his commits is marked with 255
`Partly AI-generated (Claude)` comments; the commits carry no AI trailer. `main` merges were the
PM's (`74fe59e`, `4cdba2d`).

## 2. Prompt History (excerpt)

Selected prompts from Kim Sooyeon → Claude (1–3), Kim Jinho → Kiro (4–6) and
Park Junha → Codex (7–8). Junha's full entries are in prompt log 9–12.

1. [10-14 19:07] "앱 사용해보니까 도착 관련 처리가 잘 안 되는 것 같아. 현재 도착 처리가 어떻게
   되어있는지 확인해줘. 프론트와 백 구분해서." → four suspects with `file:line`, which went into the
   Oct 12 log's backend tasks and became BE-24 (`3f8ab8d`, Park Junha)
2. [10-16 23:48] "…현재 구현된 코드들 기반으로 unit & integration testing 코드 작성하거나 실제
   git에서 CI 돌릴 건데, 현재 우리 프로젝트에서 어떻게 진행해야 할지 plan 짜줘." → a
   five-step plan, carried out step by step
3. [10-21 14:01] "실제 기기로 테스트해봤는데 알람도 안 울리고 이동할 때 초록색으로 뜨는 게 아니라
   '이동 기록 없음' 이렇게 떠. 와이파이가 연결 안 돼서 그럴 수도 있는데, 원인을 알려줘" →
   narrowed to the route-refresh path, where a bug was found and fixed in PR #4 (`4733124`); prompt
   log 5
4. [10-13 10:32] "회원가입할 때 초기 시간 설정에서 +5 등 관련해서는, 지금 우리 앱을 보면 스케줄 선택할 때
   시간 설정을 누르면 시계 형태로 dial이 나와서 시간을 설정하게 되어 있는데, 이걸 회원가입할 때 초기 시간
   설정에도 똑같이 도입하면 좋을 것 같아." → the event's clock dial, reused for prep time at sign-up and
   in settings (`ab25817`), one of the PM's items built in a Kiro workflow with separate design and
   code reviews; prompt log 6
5. [10-18 17:37, with a screenshot] "…추가로, 경로가 정확한지 봐줘. 사진1은 서울대학교 301동에서 이동하는
   걸 보여준건데, 좌표가 많이 엇나간 것 같아 … 개선해줘" → Kakao's route was right and the app placed it
   wrong: the static-map scale was half the real one. Fixed in `e8339ea`, matching Kakao's coordinate
   conversion at 7 points; prompt log 7
6. [10-18 20:41, after a survey of calendar sources] "수정할 수 있는건 일단 해놔. … 구글이랑 카카오만
   해두자" → a calendar list without calendars whose sync is off, and Google and Kakao guides
   (`aa0b9d1`); Everytime left out; prompt log 8

7. [10-17 16:41, after a completion report and independent checks] "실제 에뮬레이터 화면에서도 의도한 동작을 확인했는지 알려줘."
   → the agent reopened three screen captures and specified that the extra test event was created
   through the API, while its screen/device-alarm state was checked on the emulator; prompt log 10
8. [10-18 19:57] "학습 자동화에 필요한 DB 접속 정보가 `backend/.env`에 있는지 다시 확인해줘." → a fresh check found the configured
   Postgres `DATABASE_URL`. Junha then questioned the different `TRAINING_DATABASE_URL` name;
   it was an Actions-secret mapping, so the local key did not need renaming; prompt log 11

## 3. What AI Did Well

- **The testing plan, carried out and verified.** Five steps in five days: the app's Data layer
  went from 17.0% to 56.4% line coverage, the backend split into 702 unit and 522 integration tests,
  and `train_models` went from 0% to 100%. Every step ran on the PC before it was pushed; CI is
  green on all four jobs ([run 82](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/39523533156)).
- **Root causes from code and logs.** The infinite loading (10-12) took under five minutes: a token
  refresh deadlocked on a second 401, shown by the logcat line where the refresh never returned.
- **Separate review steps that caught problems early** (Kim Jinho; prompt log 6). In the 10-13
  workflow, each part's design and code were reviewed in separate sessions. They sent back two HIGH
  design findings (a text-color rule that contradicted its own test and would have recolored most
  transit lines; a flow change that would have broken two end-to-end QA tests) and two blocking
  code findings (the LLM key would follow redirects; no per-user cap on summary calls). All four
  were fixed before the code passed the gate (tests, lint, build).
- **Fixes checked against an outside reference** (Kim Jinho; prompt log 7, 13). The new map
  projection agreed with Kakao's coordinate conversion within 1 mm at 7 points. The summary model
  was chosen by sending 23 models from 13 vendors through the server's own summary checks: the
  previous `openai/gpt-4.1-mini` passed 24 of 30, `google/gemini-4-argon` 42 of 42 at a 4.6 s
  median. The comparison cost $1.28.

- **Rechecks with evidence** (Park Junha; prompt log 9–12). After the BE-24/25 completion
  report at 16:27, Junha asked for three independent checks at 16:28, then asked at 16:41 whether
  the screen had actually been inspected. The replies supplied a fresh emulator run and three
  captures, with the API-created fixture identified. For BE-20 he made delivery conditional on
  another final verification and document cleanup (10-19 00:22). Codex reran the checks: at
  `58dbda0`, all 13 recurrence cases and the 596.8 s local replay E2E passed, with
  [four CI jobs green](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/39141443383).
  His follow-ups made the completion claim answerable to observable results.

## 4. Hallucinations and Errors

| What the AI asserted or did | Why it was wrong | How we caught it | Cost |
| --- | --- | --- | --- |
| 10-12: mixing preparation blocks in one regression "biases the slack slope upward" | Slack already subtracts the remaining planned time | Kim Sooyeon challenged the explanation; recomputing an example showed slack is the same for every on-schedule block | Retracted after 47 min, before it became a backend request |
| 10-18: the AI-reflection slide used the Phase A contrast rule as proof that code and tests share a misunderstanding | That case was caught in design review, before any test ran | Kim Sooyeon asked when and where it happened | It corrected itself and proposed `ebd9569` |
| 10-21: three causes in turn for the silent alarm | The server plan was fine (09:18), and the app was used at 10:36 | Her facts, then a read-only account check | A real bug fixed (PR #4); the cause is still unconfirmed |
| 10-17: repository tests from `b7b519c` broke once both iter2 branches merged | Written against the pre-merge API | `main` CI went red | Fixed the same day (`73859f8`) |
| 10-19: the "still preparing" fix changed the departure rule without asking the team (`ef584bf`) | The BE-24 decision (10-17) keeps the departure rule; the 1 km fallback was the agent's own, unmeasured value, and the causes were read from code without the teammate's logs | Kim Jinho's questions about the new rule that afternoon | Held for the team, which agreed to keep it |
| 10-18: route lines drawn about twice as far from the map center as the roads (prompt log 7) | The static-map scale from Iteration 1 had been measured on a map with markers, which Kakao re-zooms to fit them, so the scale was half the real one | Kim Jinho's screenshot from Building 301 | Fixed the same day for every map screen (`e8339ea`) |
| 10-13: the LLM client's code comment said a call stays within gunicorn's 60 s, with 8 s allowed per connection stage | OpenRouter keeps the connection alive while the model writes, so no stage times out; calls of 48 s and 65 s went through | Response times in the 10-19 model comparison | Open: a 15 s overall limit is proposed; past 60 s, gunicorn drops the report request |
| 10-19: the summary check (written 10-13) rejected "세분화" as a number word | It read "세분" as "세 분" (three minutes) | Repeated summaries on one week's data | Open: a fix for number words is proposed |
| 10-17: the completion/recheck summaries left the visual review and fixture-creation method underspecified | Passing E2E counts do not show which captures were opened or which action used the API | Junha asked at 16:41; the agent reopened three captures and stated the API-fixture/emulator scope | One follow-up; no code change was needed |

The PC sessions also broke the "work only in the `swpp-coverage` worktree" rule twice: a deny rule
left on `.git` (GitHub Desktop lost the repo) and two overwritten images, which the agent reported.

## 5. Prompt Revisions

- **LLM summary** (prompt log 13). Before (10-18 17:47): "LLM summary 기능이 백엔드 프론트엔드
  모두 구현돼있어? 실제 화면에서는 어떤 페이지로 확인할 수 있어?" got an answer from reading the code:
  the feature exists, and which screen shows it. After (17:51): "실제로 요약이 오는지 확인해봐." The
  AI ran `probe_report_summary` on the PC and showed the result: a summary written by the model in
  1.8 s, with the server's number check passed. Asking it to run the feature, not describe it,
  turned a claim into evidence.
- **Silent alarm** (prompt log 13). Before (10-21 14:01): symptoms only, "알람도 안 울리고 … '이동
  기록 없음' 이렇게 떠", which got a generic list of causes (alarm never registered, notification
  permission, battery saving) and questions back. After (14:06): "잘 설정해뒀고 켜져있는데 안 울린
  거야. 알람은 이틀 전쯤에 설정해뒀어." Saying the alarm was on and set two days earlier ruled out
  a missed registration and pointed the AI at what runs in between: the route refresh every 15
  minutes in the three hours before the alarm. There it found the bug fixed in PR #4 (`4733124`): a
  failed refresh blanked the alarm time and the app cancelled the alarm. State what you already
  know works, not only the symptom.
- **LLM key** (Kim Jinho; prompt log 13). Before (10-19 14:18): ".env에 키 넣었는데, 되는지
  확인해줘" got a configuration check only. With no base URL set, the call would go to OpenAI, and
  the key did not look like OpenAI's, so the agent held it. After (15:05, 15:09): "…한 번 응답을
  받아봐", then "OpenRouter의 키래." One real call per provider showed the value was a key for
  neither; with a replaced key (15:15) a summary came back in 1.5 s. Ask for a real call, and say
  who issued the key: the agent cannot tell.

- **Ask which evidence supports "passed"** (Park Junha; prompt log 9–10). The 10-17 15:59
  request already required a failing-before/passing-after demonstration. Junha followed the
  completion report with independent rechecks (16:28), then "실제 에뮬레이터 화면에서도 의도한 동작을 확인했는지 알려줘."
  (16:41). The reply now named the home, arrival-after-reentry and report captures and the
  API-created fixture. Emulator tests had already run; the follow-up clarified the depth and
  scope of the evidence. Later requests explicitly required actual emulator UI inspection.

## 6. Manual Fixes and Why

- **Wiki text.** Kim Sooyeon cut sentences rather than re-prompting: internal notes from Testing
  (`b42e915`), claims we could not back from Req & Spec (`a08cccd`, e.g. "Without evidence it leaves
  a value blank"), a device detail from the Oct 17 log (`a2bee60`). Deleting a line was faster, and
  what the team claims is the team's call.
- **Pushes.** The cloud session could not push (403) and the PC session's rules blocked commits, so
  she applied the AI's patches and pushed them herself, and opened and merged PR #4.

- **Configuration cross-checks** (Park Junha; prompt log 11). When the agent was waiting for
  DB connection information, Junha asked it to recheck the local `.env`, then questioned whether
  `DATABASE_URL` could be used when the Actions secret was named `TRAINING_DATABASE_URL`. The
  reread found the current configuration and explained the mapping. He registered the secret
  himself. He also questioned the proposed 03:17 run and asked for a time near 23:00; it became
  23:17 KST. These were configuration checks and human operations, not manual code edits.

## 7. Takeaway for Iteration 3

- Ask the AI to run it and show the result, say what already works rather than only the symptom,
  and check where a number came from before it goes into the wiki.
- Commit or drop AI fixes left in a working tree: the token-refresh fix from 10-12
  (`AuthInterceptor.kt`) was still uncommitted on 10-21 and a suspect in the silent alarm.
- Before a change reaches the team, have the agent list the team decisions it touches: the
  departure change crossed BE-24 and came out only when Kim Jinho asked.
- Give the agent what only people know, such as who issued a key or what the teammate's
  notification said. The departure causes were read from code alone; the notification text was
  asked for only after the fix.
- Follow a completion report with checks that can disprove it: independent reviewers, the
  requested screen evidence, a fresh configuration read and a final rerun. Keep the limits of
  the result visible: R-3's cited train run was `workflow_dispatch`, not a schedule event; an
  emulator run is not phone QA or production-deployment validation.
