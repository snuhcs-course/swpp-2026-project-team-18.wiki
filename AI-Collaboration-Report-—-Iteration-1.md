# AI Collaboration Report: Iteration 1 (2026-09-23 ~ 2026-10-09)

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-10-07 | Iteration 1 |
| 1.1 | 2026-10-09 | Rewritten along the course guideline; full prompt log moved to a sub-page; the team's implementation notes added |

Written by: Kim Jinho (PM) · Contributors: Kim Jinho, Kim Sooyeon, Park Junha<br>
Tools used: Kiro (agentic IDE on Claude models), Claude<br>
Full prompt log: [AI Collaboration Report — Iteration 1 — Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-1-%E2%80%94-Prompt-Log)

---

## 1. Where AI Was Used

| Work | Tool | Where to check |
| --- | --- | --- |
| Backend and app code to the team's specs: API wiring, fields, unit tests | Kiro, Claude | `backend/apps/`, `APP/app/src/`; e.g., `e72d2ae` |
| Front-end screens from the Figma drafts | Claude | Branch `front-iter1` (`d72c176`–`0ab39af`) |
| QA scripts and end-to-end tests | Claude | `qa/demo/`, `APP/app/src/androidTest/` |
| Review of the 0.9.0 code | AI reviewer (tool not recorded) | Section 4 |
| Checks against live APIs; README and Wiki pages | Kiro | PR #1; Wiki `c4bb132`, `fe8cf76`, `3c2c9a5` |

**Not used, on purpose:** product scope (features, user stories, the Iteration 1 task list and
priorities; section 4 shows why), the Figma drafts, merges into `main`, device checks and the demo video.
The team made or approved every change on `main` and the Wiki. AI-generated code isn't marked in
the code yet (section 7).

## 2. Prompt History (excerpt)

1. [Kim Jinho → Kiro, 09-30, with a screenshot of ⑬-d] "'경사도'가 현재 우리 API에서 제공되는
   정보야?" (Does our API provide "slope"?)
2. [Kim Jinho → Kiro, 09-30] "requirements & specifications .md랑 design documentations .md도
   만들어줘. 너무 verbose하게 두지 말고, 각 파일별로 딱 필요한 정보만 담아줘" (Write the
   requirements and design documents. Not verbose; only what each needs.)
3. [Kim Jinho → Kiro, 10-08] "추가로 SWPP LectureNotes에 requirements & Specifications랑
   Design Document 템플릿 비슷하게 있는데, 가능하면 이걸 따라서 작성해주면 좋겠어." (The lecture
   notes have templates; follow them if possible.)

Full log with outputs: the sub-page above. Other members' notes: sections 4–5.

## 3. What AI Did Well

- **Design checked against the API before building (prompt 1).** Kakao's bicycle route has no
  elevation, so the slope figures on ⑬-d were mockups. Slope was dropped, not faked (Design 2.2.8).
- **Specified, repetitive changes came with tests.** The live route (`e72d2ae`) came with five new test
  files, app and server. CI passed 54 of 58 runs, and its contract check flagged a field the server didn't send
  yet (`9a07472` → `a21861d`).
- **Documents built from the code.** The Testing page re-ran every suite before reporting
  (`3c2c9a5`); the Design schema came from the model definitions (`fe8cf76`).

## 4. Hallucinations and Errors

| What the AI asserted or did | Why it was wrong | How we caught it | Cost |
| --- | --- | --- | --- |
| An implementation task breakdown added unrequested work and new features | Drifted from the app's intent and novelty | The member's review | Fixed by hand |
| Live route (0.7.0) drawn from the event's origin even after leaving | Meaningless once on the way | Team review of 0.7.0 | New endpoint from the current position (`e72d2ae`) |
| Its refresh waited for 60 s **and** 150 m of movement | We asked for once a minute | Checked against the request | Condition removed (`9619903`) |
| The 0.9.0 review called "the fastest route isn't the fastest across modes" a bug | Intended behavior | Team review, 10-08 | Dropped from the known bugs (`d20b620`); its other four bugs were real (one fixed, `4362c51`) |

## 5. Prompt Revisions

- **Documents: prompt 2 → 3.** "Not verbose" gave a length but no structure; reviewers found gaps
  (library usage, alternatives, concurrency rules, class and DB diagrams). Naming the template
  fixed the sections.
- **Live route** (paraphrased). Before: a request for the fastest route. After: from my current
  position to the destination, refreshed every minute, drawn as a purple solid line. Naming the
  origin, refresh rule and line style left nothing to interpret.
- **UI changes** (team note). Before: changes described in text, without updating Figma, took
  several requests to match. After: show them as a picture, which pins down layout that words
  leave open.

## 6. Manual Fixes and Why

- **Task breakdown:** corrected by hand rather than re-prompted, because scope and novelty are the
  team's call.
- **Facts only the team knew** were edited on the Wiki directly: customers and competitors (Kim
  Sooyeon, `f5c7ae9`) and how this report describes the team's work (Kim Jinho, `2fde32c`).
- **Demo video:** an AI-driven recording through adb was stopped after its first rehearsal needed
  fixes on several screens; the PM recorded the video by hand.

## 7. Takeaway for Iteration 2

- Write acceptance criteria first, ask AI for a plan limited to them, and show UI changes as a
  Figma frame or screenshot.
- Merge AI changes through pull requests with CI, mark AI-generated code (tool, date, reviewer),
  and have every member log their prompts verbatim, with agent hours and tokens per task.
