# AI Collaboration Report — Iteration 4 — Prompt Log

Prompts for [AI Collaboration Report — Iteration 4](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-4),
quoted verbatim as Kim Jinho sent them to Claude Code (sections 1–4), with an English gloss.
Times are KST. Outputs are summarized with where to check them. Two things are elided and marked
`[…]`: a link to the shared evaluation sheet, and a sentence about a personal project outside the
course; local paths are shortened to the team folder. Kim Sooyeon's and Park Junha's prompts
follow from section 5.

---

## 1. [11-08 10:43 → 11:03] The app's state, then the heuristic evaluation sheets

> 현재의 앱 상태를 파악해봐

(Look into the current state of the app.)

> https://docs.google.com/spreadsheets/d/[…]
>
> 여기를 보면, 지난 수업 heuristic evaluation 후 우리 앱에 대한 피드백이 시트별로 작성이 되어 있어.
>
> SWPP-PJ-iter4 아래에 HE-feedback파일을 만들었는데, 이걸 .md파일로 변환한 다음 각 피드백을 정리해서 기록해줘

(Here, the feedback on our app from last class's heuristic evaluation is written per sheet. I made
a HE-feedback file under SWPP-PJ-iter4; convert it to .md, organize each piece of feedback and
record it.)

- **Handed to AI:** reading the sheet (downloaded as xlsx without signing in and parsed with the
  standard library), grouping, and finding where each finding is in the code
- **Output:** `HE-feedback.md`: who filled in which sheet (three of seven), the severity matrix (four
  ratings of 3, consistency 0 from everyone), eleven themes ordered by severity and reach, each with
  the code location on `main` `86ba415`, what evaluators liked, and each evaluator's text verbatim.
  It became section 7 of the Testing page

## 2. [11-08 11:33 → 13:25] The Figma section "피드백 적용"

> SWPP-PJ-iter4는 지금까지 우리 앱에 대해 다른 유저들이 사용해보고 남긴 피드백이 HE-feedback.md에 있어.
>
> 지금 figma에 보면 우리 JustInTime 앱의 화면 모음집이 있을거야. 피드백들을 전부 참고해서, 오른쪽에 새 섹션을 만들어줘, "피드백 적용"등의 이름으로.
>
> 그런 뒤, 기존 화면들을 다시 디자인하거나, 새 화면을 추가하는 식으로 피드백을 수용해서 해당 섹션에 넣어줘. 기존 화면들은 일단 건드리지 말고

(In SWPP-PJ-iter4, HE-feedback.md has the feedback other users left after trying our app. Figma
has the collection of JustInTime's screens. Using all of the feedback, make a new section to the
right, named something like "피드백 적용" (feedback applied). Then take in the feedback by
redesigning existing screens or adding new ones in that section. Don't touch the existing screens
for now.)

- **Handed to AI:** the redesign of every theme, the frame layout and captions, a shared component
  board bound to the existing color variables
- **Kept:** the existing 80 frames untouched (the AI compared their positions and sizes before and
  after, and sampled eight texts)
- **Output:** section `535:9` with 35 frames in nine bands by severity, the components board `536:9`
  and the overview board `560:1897` ("지적 → 고친 화면", issue → redrawn screen) with 13 decisions
  for the team or the backend. The new Home was drawn first, the rest by nine agents, then checked
  by five reviewers who had not drawn them. The report pointed out the missing `BackHandler` on
  the sign-up screen as the likely real cause of "back only by the button"

## 3. [11-08 16:18 → 22:33] Fix the bugs behind the feedback

> 버그들은 일단 다 개선해줘

(For now, fix all the bugs.)

The AI had just listed three confirmed bugs with their causes: no `BackHandler` on sign-up (K1), back
disabled while a request runs on the social-terms and reset screens (K2), and no error line or
20-character check on the nickname (K3).

- **Handed to AI:** a hunt for the same kinds of bug, test-first fixes in two parallel worktrees,
  an independent review, emulator checks
- **Output:** 57 candidates, 51 fixed (48 distinct) in sign-in and sign-up, the alarm screen, back
  and navigation, event add and routes, homes, the decision screen, time labels, calendar and
  routines; 6 left as design decisions for the team (for example a second home within 50 m only
  renames, both origin and destination may be home). Eight reviewers, each with a verifier trying
  to refute every finding, confirmed 28 problems in the fixes, all fixed. Unit tests 1,041 → 1,253,
  lint without new warnings, 67 device tests, and the local replay E2E from sign-up to the weekly
  report passed twice. 90 files, +7,687 −444, all in `APP/app/src`
- **Afterwards:** the change stayed staged in the local worktree until 11-16, when it was pushed
  as the branch `fix/iter4-he-bugs` (`656c280`); it is not merged into `main` yet (report
  section 6)

## 4. [11-16 14:13 → ] The Iteration 4 demo branch and wiki

> https://github.com/snuhcs-course/swpp-2026-project-team-18
>
> 현재 우리 앱 JustInTime 관련 Repo야. 이제 SWPP-PJ-iter4에 도달했어.
>
> 일단 깃허브에 내용을 파악해줘. […]
>
> …\SWPP-PJ-iter4\iter4-todo.md <- 이건 우리 프론트 작업자가 백엔드 작업자게에 요청한거고,
>
> …\SWPP-PJ-iter4\front-requests-iter4.md <- 이건 답변으로 돌아온거야.
>
> 난 이번 프로젝트 PM이야.
>
> 깃허브에는 iteration-4-demo를 넣어서, 이번 iteration-4-demo에 들어가야할 내용을 LectureNotes를 쭉 참고하고, 이전에 올라가있는 내용들도 전반적으로 쭉 참고해서 작성해둬.
>
> iteration-4 전용 wiki도 작성해야할 것 같은데, 쭉 작성해둬

(This is our JustInTime repo; we are now at iteration 4. First get to know what is on GitHub. […]
iter4-todo.md is what our frontend developer asked the backend developer, and
front-requests-iter4.md is the answer. I'm the PM this iteration. Put iteration-4-demo on GitHub and
write what it should contain, going through the lecture notes and what was published before. I
think we also need the iteration-4 wiki; write it all.)

- **Handed to AI:** reading the lecture notes (the Iteration 4 slides, the testing and AI-report
  guidelines, the UAT lecture), the earlier demo branches and wiki pages, and the code; running the
  four test suites on the merged snapshot; drafting the pages
- **Output:** the `iteration-4-demo` branch from `front-iter4` `a52d9b2` with a new README; the
  wiki pages Testing (Iteration 4), this report and its prompt log, the v4.0 drafts of the
  Requirements and Design pages, and the sidebar. Local results: backend 2,298 passed, app JVM
  1,221 passed, contract 241 passed and 34 skipped, device 55 of 56 passed (`SignupScreenTest`
  fails, which likely explains CI run 94)
- **Left for the team:** the UAT results, the demo video, Kim Sooyeon's and Park Junha's sections

---

## 5. Kim Sooyeon (app)

_To be added by Kim Sooyeon: the prompts behind `4ae1b27`, `47ee685` and `d296ce4`, verbatim, with
a gloss and the output of each._

## 6. Park Junha (server)

_To be added by Park Junha: the prompts behind `back-iter4` (BE-A2, A3, H3, H4, H4b, H9, R1, RESET,
route history and the review rounds), verbatim, with a gloss and the output of each._
