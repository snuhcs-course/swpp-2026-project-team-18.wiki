# AI Collaboration Report — Iteration 1 — Prompt Log

Full prompt log for [AI Collaboration Report — Iteration 1](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-1).
Prompts are quoted as sent, with an English gloss in parentheses. Outputs are summarized.

---

## Prompts

### 1. [Kim Jinho → Kiro, 09-30] Slope in the bicycle route

> "'경사도'가 현재 우리 API에서 제공되는 정보야?" — with a screenshot of ⑬-d<br>
> (Is "slope" something our API currently provides?)

- **Output** (excerpt, translated): "No. The server reads only `totalTime` and `totalDistance`
  from Kakao's bicycle response. Four live calls (Sillim Station → SNU) returned distance, time,
  guidance and [x, y] points only, with no elevation. The slope (1.2 / 0.8 / 0.6%) and bike-lane
  (72 / 84 / 62%) figures on ⑬-d are mockups."
- **Used:** confirmed with raw responses on 10/05 and dropped slope from the design. The
  bike-lane cell stays empty until the server can estimate it

### 2. [Kim Jinho → Kiro, 09-30] README

> "깃허브에 보이는 README.md를 최신화해서 다시 올려줘"<br>
> (Bring the README on GitHub up to date and upload it again)

- **Output:** a README draft for 0.9.0 with measured figures (test counts, the health response)
  and the current Figma board
- **Used:** reviewed and merged as pull request #1

### 3. [Kim Jinho → Kiro, 09-30] Requirements and design pages

> "requirements & specifications .md랑 design documentations .md도 만들어줘. 너무 verbose하게
> 두지 말고, 각 파일별로 딱 필요한 정보만 담아줘"<br>
> (Write the requirements and design documents too. Not verbose; only what each needs)

- **Output:** two pages condensed from the team's proposal, user stories and specification notes,
  with each status checked against the code
- **Used:** the PM reviewed the drafts, removed one section and published them (Wiki `3653c9b`,
  `497852c`, `a9ec453`). Both were updated to 0.10.0 on 10-07 (`acf64da`, `4eb26de`)

### 4. [Kim Jinho → Kiro, 10-08] The team's review comments on the documents (excerpts)

> "APP/README.md, docs/device-setup.md 이것들 영어로 쓰거나 아니면 이 내용들 iteration-1-demo
> 브랜치 README.md만 보고도 처음 본 사람도 실행 무리 없이 할 수 있게 써야할 것 같습니다!"<br>
> (Translate these two guides, or write the demo README so a newcomer can run the app from it
> alone)
>
> On the "fastest route" known bug: "이거는 버그라고 볼 필요 없을 듯함"<br>
> (This doesn't need to count as a bug)
>
> "https://github.com/snuhcs-course/swpp-2025-project-team-16/wiki/Design-Documentation
> 여기처럼 class diagram이나 DB 스키마 그림 그려야 할 수도"<br>
> (We may need class diagrams and a DB schema, like this example)
>
> "문서 정확하게 업데이트 후, 위키에도 올려줘"<br>
> (Update the documents accurately, then upload them to the Wiki)

- **Output:** US-7, US-8 and US-10 re-checked against the code and tests; non-functional
  requirements grouped by quality attribute; UI failure cases per screen; the design rewritten
  with where each library is used, alternatives, class and ER diagrams, and sync and concurrency
  rules; a self-contained demo README
- **Used:** the comments were the checklist. Requirements `c4bb132`, Design `fe8cf76`, demo
  README `d20b620`

### 5. [Kim Jinho → Kiro, 10-08] Course templates

> "추가로 SWPP LectureNotes에 requirements & Specifications랑 Design Document 템플릿 비슷하게
> 있는데, 가능하면 이걸 따라서 작성해주면 좋겠어."<br>
> (The lecture notes also have templates for the requirements and design documents; please follow
> them if possible)

- **Output:** both pages reorganized along the templates. Requirements: every story with
  Given–When–Then tests, non-functional requirements by attribute, inputs and failures per screen.
  Design: system architecture, design details, a design-patterns placeholder
- **Used:** published (`c4bb132`, `fe8cf76`); a wording fix to the departure rule followed after
  re-checking the code (`ae549e3`)

### 6. [Kim Jinho → Kiro, 10-08] Demo video

> "demo 영상도 찍어야하는 것 같은데, 가능해? 지금까지 있는 기능들을 최대한 피처링하는 방식으로
> 해줘"<br>
> (We seem to need a demo video too. Can you do it, featuring as many of the current features as
> possible?)
>
> Then: "아니다, 영상은 그냥 내가 찍을게. 9일까지 제출할게 뭐라고?"<br>
> (Never mind, I'll record the video myself. What do we submit by the 9th?)

- **Output:** a script that drove the app on the emulator through adb and recorded the screen. Its
  first rehearsal needed fixes at sign-up (the password field), the permission dialog and the
  address search. Then a list of the Iteration 1 deliverables from the course slides
- **Used:** the scripted recording was dropped; the PM recorded the video by hand on 10-09

### 7. [Kim Jinho → Kiro, 10-08] Testing documentation

> "testing documentation은 없지? 우리가 진행한거랑, 다른 작업자가 진행한 QA 등 종합해서 문서를
> 올려줘. 내용은 LectureNotes Week6의 내용들을 참고해서, 형식을 맞춰서 작성하고, 이미 위키에
> 올라가 있는 문서들의 형식이랑 일관되게 작성해서 올려줘"<br>
> (We have no testing documentation, right? Combine our tests with the QA the other members ran.
> Follow the Week 6 lecture notes and keep the format consistent with the pages already on the
> Wiki)

- **Output:** a Testing Documentation page. The backend (795) and app (528) tests and the HTTP
  suites (228 checks) were re-run on `8583f6f` before the numbers went in; the team's QA came from
  the demo checklist and the end-to-end runs
- **Used:** published (`3c2c9a5`)

### 8. [Kim Jinho → Kiro, 10-09] This report

> "LectureNotes의 5 - AI collaboration report guideline.pdf 도 참고해서 로컬이랑 github wiki에
> 올라가있는 우리 AI collaboration report의 형식을 개선해줘."<br>
> (Follow the AI collaboration report guideline in the lecture notes and improve the format of our
> report, locally and on the Wiki)

- **Output:** the report rewritten to the guideline's six items with commit references, this
  prompt log, and the team's implementation notes below
- **Used:** version 1.1 of the report

---

## Implementation notes from the team

Summarized from a member's notes; the prompts themselves were not included.

- **Hallucination in a task breakdown.** When AI broke implementation work into tasks, it inferred
  parts nobody had mentioned, created tasks for them and proposed new features. That drifted from
  the app's overall intent and weakened its novelty, so the member corrected the breakdown by hand
- **UI changes in words.** Describing a UI change in text, without updating Figma, took several
  requests before the code matched what the member had in mind. Showing it as a picture is
  clearer than describing it

## Other corrections

- An AI-made list of the Iteration 1 deliverables said the test write-up wasn't needed this
  iteration. The team's task list has it as P13, so the list was corrected before planning
