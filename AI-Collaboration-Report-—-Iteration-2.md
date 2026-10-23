# AI Collaboration Report: Iteration 2 (2026-10-12 ~ 2026-10-23)

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-10-21 | Iteration 2 |
| 1.1 | 2026-10-22 | Kim Jinho's part: review method, sections 1–5 and 7; prompt log 6–8 and 10 |
| 1.2 | 2026-10-22 | Park Junha's verification questions and evidence; prompt log 9–12, revisions moved to 13 |
| 1.3 | 2026-10-22 | How Kim Sooyeon's history was reviewed, as done |
| 1.4 | 2026-10-23 | Data-layer coverage matched to the Testing page (65.3%); CI run on the current `main` |

Written by: Kim Sooyeon (PM, QA) · Contributors: Kim Sooyeon, Kim Jinho, Park Junha<br>
Tools used: Claude (Opus), Kiro (Opus, Fable), Codex Desktop (`gpt-6.1-sol`)<br>
Full prompt log: [AI Collaboration Report — Iteration 2 — Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-2-%E2%80%94-Prompt-Log)

**How we reviewed the history.** Kim Sooyeon: all eleven Claude threads (10-12 ~ 10-21), agent
replies included; the sessions on the PC were checked through their reports and commits. Kim Jinho:
Kiro's local session files, 34 main-session prompts with replies and the 19 workflow-step sessions
of 10-13, checked against the commits they named. Park Junha: selected exchanges in the local Codex
records, checked against timestamps, commits, verification documents and saved test/E2E results.
Raw sessions are not attached.

---

## 1. Where AI Was Used

| Who · tool | Work | Where to check |
| --- | --- | --- |
| Kim Sooyeon · Claude | Testing plan and tooling, repository and device tests, emulator CI, E2E runner fixes; bug diagnosis (infinite loading, arrival flow, silent alarm); Req & Spec and Design v2.0, meeting logs, Testing page | `927cfd9` … `44ecd5e`, `5b215c2` … `7080e51`, PR #4; prompt log 1–5 |
| Kim Jinho · Kiro | The PM's frontend list in a Kiro workflow (separate design, review and gate sessions): screens, weekly and detail reports with a server-written summary, data logging; map accuracy, calendar link, Figma F-0~F-17, sensor research, LLM model choice | `ac29183` … `6c3caad`, `e8339ea`, `aa0b9d1`; prompt log 6–8 |
| Park Junha · Codex | Before/after regressions, independent rechecks and emulator evidence for `back-iter2`; checks of the learning workflow's configuration and runs | `4939c8e`, `58dbda0`, `440253b`; prompt log 9–12 |

**Not handed to AI:** scope, policy and merge decisions, the phone QA and its feedback list, the
demo cut and the slides; Kim Jinho's features beyond the PM's list, scope cuts and the LLM key; Park
Junha's pass conditions, the Actions secret and the training time. AI-written code is marked by a
`Co-Authored-By: Claude` trailer (15 of Kim Sooyeon's commits) and 255
`Partly AI-generated (Claude)` comments (Kim Jinho).

## 2. Prompt History (excerpt)

1. [10-16 23:48] Kim Sooyeon: "…현재 구현된 코드들 기반으로 unit & integration testing 코드
   작성하거나 실제 git에서 CI 돌릴 건데, 현재 우리 프로젝트에서 어떻게 진행해야 할지 plan 짜줘." →
   a five-step plan, carried out step by step
2. [10-21 14:01] Kim Sooyeon: "실제 기기로 테스트해봤는데 알람도 안 울리고 … 원인을 알려줘" → a
   bug in the route refresh, fixed in PR #4 (`4733124`)
3. [10-18 17:37] Kim Jinho: "…경로가 정확한지 봐줘. 사진1은 서울대학교 301동에서 이동하는 걸
   보여준건데, 좌표가 많이 엇나간 것 같아 … 개선해줘" → the static-map scale was half the real one;
   fixed in `e8339ea`
4. [10-17 16:41] Park Junha: "실제 에뮬레이터 화면에서도 의도한 동작을 확인했는지 알려줘." → three
   captures reopened, and the API-created fixture named

## 3. What AI Did Well

- **A plan carried out and verified** (Kim Sooyeon). In two days (10-16 to 10-18) the Data layer went from 17.0%
  to 65.3% line coverage, the backend split into 702 unit and 522 integration tests, and
  `train_models` reached 100%; CI is green on `main` ([run 84](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/39552082663)).
- **Separate review sessions** (Kim Jinho). Two HIGH design findings and two blocking code
  findings were fixed before the gate; the map fix matched Kakao's own conversion at 7 points.
- **Evidence on request** (Park Junha). After rechecks and a final rerun at `58dbda0`, all 13
  recurrence cases and the 596.8 s replay E2E passed, with four CI jobs green.

## 4. Hallucinations and Errors

| What the AI asserted or did | How we caught it | Cost |
| --- | --- | --- |
| 10-12: mixing preparation blocks "biases the slack slope upward"; slack already subtracts the planned time | Kim Sooyeon challenged it; an example was recomputed | Retracted in 47 min |
| 10-21: three causes in turn for the silent alarm | Kim Sooyeon's facts, then a read-only account check | A real bug fixed (PR #4); cause unconfirmed |
| 10-19: the "still preparing" fix changed the departure rule, against the BE-24 decision (`ef584bf`) | Kim Jinho's questions about the new rule | Held until the team agreed |
| 10-18: route lines drawn twice as far from the center, from a scale measured on a re-zoomed map | Kim Jinho's screenshot from Building 301 | Fixed the same day (`e8339ea`) |
| 10-13: the LLM client "stays within 60 s"; streamed calls of 48 s and 65 s went through | Timings in the 10-19 model comparison | Open: a 15 s limit is proposed |
| 10-17: completion summaries did not say which captures were opened or how the fixture was made | Park Junha asked | One follow-up; no code change |

## 5. Prompt Revisions

- **LLM summary** (Kim Sooyeon; prompt log 13). "…구현돼있어?" got an answer from the code; "실제로
  요약이 오는지 확인해봐." got a real run: a model-written summary in 1.8 s.
- **Silent alarm** (Kim Sooyeon). Symptoms alone got a generic checklist; adding "알람은 이틀 전쯤에
  설정해뒀어." pointed the AI at the route refresh, where the PR #4 bug was.
- **LLM key** (Kim Jinho). "되는지 확인해줘" got a configuration check; "한 번 응답을 받아봐" and
  "OpenRouter의 키래." got real calls: the key was for neither provider, and a replaced one worked.
- **Evidence for "passed"** (Park Junha; prompt log 9–10). Asking what was checked on screen got the
  captures named; later requests required emulator UI inspection from the start.

## 6. Manual Fixes and Why

- **Wiki text** (Kim Sooyeon): sentences cut by hand rather than re-prompted (`b42e915`, `a08cccd`,
  `a2bee60`); what the team claims is the team's call.
- **Pushes** (Kim Sooyeon): the AI could not push, so the patches were applied and pushed by hand,
  and PR #4 opened and merged.
- **Configuration** (Park Junha): the `TRAINING_DATABASE_URL` mapping questioned, the Actions secret
  registered and the training time moved to 23:17 KST by hand. No code was edited by hand.

## 7. Takeaway for Iteration 3

- Ask the AI to run it and show the result, and say what already works, not only the symptom.
- Before a change reaches the team, have the agent list the team decisions it touches.
- Commit or drop AI fixes left in a working tree (`AuthInterceptor.kt`, uncommitted since 10-12).
