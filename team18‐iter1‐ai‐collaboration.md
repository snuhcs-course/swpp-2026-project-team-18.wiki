# JustInTime — AI Collaboration Report

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2026-10-07 | Iteration 1 |

How Team 18 used AI tools, one section per iteration. At the end of each iteration its
section is exported to PDF for eTL.

---

## Iteration 1 · due 2026-10-09

PM: 김진호 · Scope: planning, design and prototyping

### 1.1 Summary

The team used three AI tools in Iteration 1: Kiro, Claude and Codex. Team members wrote
the feature definitions and the app's design drafts, and made every decision. AI was used
mostly to review what the team had written and to take over repetitive work: checking
designs and documents against the code and live API responses, repetitive code, test and
document changes, and routine Git operations. Where AI misread a requirement — most
visibly, which "fastest route" to show once the user is on the way — the team corrected it.

### 1.2 AI tools

| Tool | Model | Used for |
| --- | --- | --- |
| Kiro | Claude (Anthropic), as an agent in the Kiro IDE | Work inside the repository: repetitive code and test changes, keeping documents in sync with the code, Git and Wiki operations, checking designs and documents against the code and API responses |
| Claude | Claude (Anthropic) | Reviewing team-written documents and code; repetitive code |
| Codex | OpenAI Codex | Code review and repetitive code changes |

Agent hours per task are in the project schedule. Token use was not recorded in
Iteration 1; we will log it from Iteration 2.

### 1.3 Human input and responsibility

- The team held decision authority: scope, priorities, what to merge into `main` and what
  to publish on the Wiki
- Team members made the app's design drafts in Figma and defined its features. The
  proposal, user stories and Iteration 1 task breakdown were written by the team
- AI worked on repetitive, well-specified tasks and on reviews. It did not decide product
  behavior; when its reading of a requirement differed from the team's intent, the team
  corrected it (1.6)
- Before roles were split (09/17–09/30), one member built the first versions (0.1–0.9)
  with Kiro. The member defined each feature and checked the result on the emulator; the
  agent wrote the code and tests to that definition
- Every push to `main` and every Wiki update was made or approved by a team member.
  Emulator and device checks are done by people

### 1.4 Major tasks with AI contribution

| Area | What the team did | What AI did |
| --- | --- | --- |
| Product and planning | Feature definitions, user stories, Iteration 1 task breakdown, roles and PM rotation | — |
| UI design | Figma drafts for every screen and state | Read the 39 Figma comments and listed the open threads; checked mockup values against what the APIs return (1.5, example 1) |
| Requirements and design documents | Supplied the content (proposal, user stories, decisions) and reviewed each page before publishing | Condensed the team's material into the Wiki format, checked each status against the code, updated the pages to 0.10.0 |
| Implementation | Specified each behavior, reviewed results on the emulator, decided what to merge | Code changes to the team's specifications, mostly repetitive parts: API wiring, field mapping, unit tests and fixtures |
| Code review | Kept only findings confirmed in the code, set priorities and owners | Reviewed 0.9.0 and listed issues; 5 were confirmed as bugs and 4 deferred |
| API checks | Decided what the app may show | Called the Kakao APIs to see what the responses actually contain (e.g., no slope data) |
| Repository | Chose the branch plan: `main` plus a demo snapshot per iteration | Routine Git operations on request: demo branch, merges, README updates |

### 1.5 Representative prompts and outputs

**Example 1 — Reviewing a design against the API**

- Prompt (with a screenshot of ⑬-d): "'경사도'가 현재 우리 API에서 제공되는 정보야?"
  ("Is 'slope' something our API currently provides?")
- Output (excerpt, translated): "No. The server reads only `totalTime` and
  `totalDistance` from Kakao's bicycle response. Four live calls (Sillim Station → SNU)
  returned distance, time, guidance and [x, y] points only, with no elevation. The slope
  (1.2 / 0.8 / 0.6%) and bike-lane (72 / 84 / 62%) figures on ⑬-d are mockups."
- How the team used it: confirmed with raw responses on 10/05 and dropped slope from the
  design. The bike-lane cell stays empty until the server can estimate it

**Example 2 — Keeping the README in sync**

- Prompt: "깃허브에 보이는 README.md를 최신화해서 다시 올려줘"
  ("Bring the README on GitHub up to date and upload it again")
- Output: a README for 0.9.0 with measured figures (test counts, the health response) and
  the current Figma board, pushed to a branch for review
- How the team used it: reviewed and merged as pull request #1 (09/30)

**Example 3 — Wiki documents**

- Prompt: "requirements & specifications .md랑 design documentations .md도 만들어줘.
  너무 verbose하게 두지 말고, 각 파일별로 딱 필요한 정보만 담아줘"
  ("Write the requirements and design documents too. Not verbose — only what each needs")
- Output: two pages condensed from the team's proposal, user stories and specification
  notes, with each status checked against the code
- How the team used it: the PM reviewed the drafts, removed one section and published
  them (09/30). Both were updated to 0.10.0 on 10/07

### 1.6 What needed human verification or correction

| AI output | Problem | How we found it | Correction |
| --- | --- | --- | --- |
| Fastest route on the map (0.7.0) | The AI kept showing the fastest route from the event's starting point to the destination, even after the user had left. It had misread the requirement: once the user is on the way, a route from the start point is meaningless | Team review of the 0.7.0 build | The team restated it: the fastest route from the user's current position to the destination, refreshed every minute, drawn as a purple solid line. A server endpoint (`POST routes/live`) now answers from the current position, and the tracking service calls it (0.8.0) |
| First live-route version | Refreshed only after 60 s **and** 150 m of movement, so it stopped while the user waited at a stop, though departures change there too. The request was "once a minute" | Checked against the original request | Distance condition removed; it refreshes every minute |
| Code review of 0.9.0 | Not every finding was a real problem | Each finding was checked against the code | 5 confirmed bugs got owners and 4 were deferred with reasons. The lost-arrival bug was fixed on 10/05 |
| Iteration 1 deliverables list | Said the test-results write-up wasn't needed in Iteration 1 | Checked against the team's Iteration 1 task list | Corrected: the write-up is task P13 |

### 1.7 What worked well

- Reviewing designs and documents against the code and live API responses before
  building. It kept numbers the APIs can't back, like slope, out of the app
- Repetitive changes across many files — field contracts, unit tests, document sync —
  took less time, and CI with the app–server contract check caught mismatches
- Review passes over the code surfaced real bugs, which then got owners

### 1.8 Reflection

AI saved the most time where the team had already decided what to build. It went wrong
where a requirement left room for interpretation: "fastest route" from where, and how
often. In Iteration 2 we will:

- write the acceptance criteria before handing a task to AI
- review AI changes through pull requests with CI before merging
- log agent hours and token use per task in the schedule as we go
