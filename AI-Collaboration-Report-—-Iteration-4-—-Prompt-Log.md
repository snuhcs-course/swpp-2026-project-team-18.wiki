# AI Collaboration Report — Iteration 4 — Prompt Log

Prompts for [AI Collaboration Report — Iteration 4](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-4),
quoted verbatim as Kim Jinho sent them to Claude Code (sections 1–4c), with an English gloss.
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

## 4a. [11-16 17:40 → 11-17 19:45] The TA meeting deck, the UAT APKs and cycle 2

> 여기에 보면 템플릿으로 올라온 피피티가 있어. 템플릿에선 페이지 순서랑 페이지별로 들어가야할 정보만 참고해서, 우리의 …\ta-meeting\JustInTime-iter4.pptx 를 수정하자.
>
> 스케쥴을 […] 여기서 iter4의 내용을 그대로 스크린샷 떠서 오면 되는데, 컬럼은 Iteration No. ~ Actual End Date 까지의 컬럼들을 넣어줘.
>
> 슬라이드별로 필요한 정보가 있으면 물어봐

(The template deck is here. Use it only for the page order and what each page should hold, and
revise our JustInTime-iter4.pptx. Take a screenshot of the iteration-4 rows of the schedule sheet,
columns Iteration No. to Actual End Date. Ask if a slide needs information.)

> 16일에도 커밋한게 있을텐데? 그때의 커밋으로 apk를 만들어야하는거 아니야?

(There were commits on the 16th too. Shouldn't the APK be built from one of those?)

> 이게 우리 UAT cycle 2의 시트야. […] UAT 사이클2에서의 내용을 쭉 작성해주고, 어떤 식으로 바꿨는지를 정리해서 ppt에 담아줘

(This is our UAT cycle-2 sheet. […] Write the cycle-2 content, and put how we changed it into the
deck.)

- **Handed to AI:** the deck (python-pptx on the Iteration 3 theme; every slide rendered with
  PowerPoint and looked at); the sheet screenshot (Playwright, without signing in); response times
  on a throwaway local 0.21.0 server with real Kakao calls; two debug APKs; the cycle-2 rows
- **Asked back:** the AI asked about the demo video, the cycle-1 difficulties, the cycle-2 scope,
  the alpha resources and the cycle-2 build before writing those slides
- **Output and check:** to the question about the 16th, the AI showed that the app code of the
  11-16 commits (`a52d9b2`, `a175b4d`) is the same as `d296ce4`, so the cycle-1 APK stayed on the
  submitted code. The cycle-2 APK is 0.15.0 from `main` `fffab60`. The cycle-2 sheet replaces
  "Detect Movement and Arrival" with "Alarm Control" and fits 21 steps into about 40 minutes; every
  expected text was looked up in the `fffab60` code. The Google Sheets were only read, never edited

## 4b. [11-18 09:20 → 19:21] Slides fixed, and the TA's questions on the learning

> 이 슬라이드는 이걸 물어보는게 맞아? feature testing이라 하면, 우리 앱의 기능들을 테스트했냐 물어보는거 아니야?

(Is this what the slide asks for? Doesn't "feature testing" ask whether we tested our app's
features?)

> 저번 평가때 조교님이 하셨던 질문이야: […] 관련해서 대답이 있어? 나한테만 일단 알려줘봐

(These are the TA's questions from the last evaluation [accuracy of the pre-departure route
suggestion; more on the learning, with metrics and the gain over a baseline; a dataset to compare
results in the same situation]. Do we have answers? Tell only me for now.)

- **Output:** the Feature Testing slide redrawn as a feature × test-type table from the test files;
  an answer, from the code and the testing pages, that the metrics and baselines (N13, N14, AT-21)
  were declared in Iteration 3 but never measured, with too few real trips (5 usable on 11-05); a
  proposal for a frozen set of constructed mornings run with and without learning. Kept in the
  chat, as asked

## 4c. [11-19 10:23 → ] The Iteration 4 final merge and documents

> 새로운 커밋들은 다 main으로 넣어주고, 이거에 맞춰서 문서들도 다 업데이트해줘. 처리할 수 있는건 너가 다 처리하고 알려줘

(Put all the new commits into main, and update all the documents to match. Do everything you can
and tell me.)

- **Handed to AI:** merging `back-iter4` `82e044e` and `front-iter4` `e598e97`, `4ecf9bc` onto
  `main` `fffab60`; the version 0.15.1 / 16; the four suites locally (the device tests on a second
  emulator, so the one the PM was using stayed untouched); moving `main`; the wiki pages and the
  demo README
- **Output and check:** local lint failed on the new `AlarmNotifications.kt:177`
  (`MissingPermission`); fixed with the inline permission check the codebase already uses, then
  all suites were run again. The pull request couldn't be opened (the GitHub connector needed a new
  sign-in), so `main` was fast-forwarded to the verified branch: `16b232e`. One sub-agent rechecked the Requirements and Design statuses against
  the merged code; its edits were read before the push. Not done by the AI: the members' own
  sections of this report, the cycle-2 results (the sheet is still empty), and the hours in the
  schedule sheet

---

## 5. Kim Sooyeon (app)

_To be added by Kim Sooyeon: the prompts behind `4ae1b27`, `47ee685` and `d296ce4`, verbatim, with
a gloss and the output of each._

## 6. Park Junha (server)

_To be added by Park Junha: the prompts behind `back-iter4` (BE-A2, A3, H3, H4, H4b, H9, R1, RESET,
route history and the review rounds), verbatim, with a gloss and the output of each._
