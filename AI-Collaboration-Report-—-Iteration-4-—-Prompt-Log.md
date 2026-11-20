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

## 4d. [11-20] The pages and the submission files for the final `main`

> 준하님한텐 작성해달라 할게, 일단 다 업데이트하고, 제출 파일들도 만들어줘. 데모 영상은 브렌치에 커밋하고 eTL에 올려야하면 거기도 올리는걸로

(I'll ask Junha to write his part. For now update everything and make the submission files. Commit
the demo video to the branch, and if it has to go to eTL, put it there too.)

- **Context:** after 4c, `main` moved to `9496202` on 11-19 at 22:00 (Kim Sooyeon merged
  `front-iter4`: Park Junha's token-refresh fix `0a15bc5`, "fix: he feedback" `17816cd` and
  "fix: ui related issues" `0b3d308`; CI passed all four jobs), so the 4.1 pages and the demo
  README described one commit too early
- **Handed to AI:** running the app suites again on `9496202` (the backend had not changed); a
  sub-agent rechecking the Requirements and Design statuses for the three commits; the Testing
  page, the demo README and this report; the demo video committed to `iteration-4-demo`; the wiki
  PDFs printed again, the schedule sheet exported again and the APK rebuilt for the eTL folder
- **Not done by the AI:** the eTL upload, the hours and tokens in the schedule sheet, Park
  Junha's part of this report, and the cycle-2 results (the course sheet still has none)

---

## 5. Kim Sooyeon (app)

Prompts verbatim, with an English gloss; times are KST. Pasted to-do text is shortened to `(…)`,
and reconnect messages ("다시 켜짐", "재개하라") are left out.

### 5a. [11-10 16:55 → 11-12 11:47] Tabs, Home, trip, help and the wheel → `47ee685`

> 일단 현재 앱 형태에서 추가 가능하게끔 코드 작성해줘. 전반적인 UI는 확인한 다음에 진행할 거야.

(Write the code so it can be added in the current app; the overall UI comes after I check it.)

> 추가로 수정된 게 있어서 figma 수정사항 다시 한 번 확인해
>
> H2-2. 첫 화면이 한눈에 들어오지 않는다 (심각도 3) — 하단 탭 이 파트에서 홈 프레임, 이동 프레임 구현 시작.

(Figma changed again, check it. Start the Home and trip frames of H2-2.)

> 리포트 기존 게 좀 남아있는 것 같은데? figma에 해둔 거랑 좀 달라
>
> 첫 실행 안내에서도 알람 시각은 직접 바꿀 수 있어요 파트에서 알람 시각 관련 버튼 나오는 부분도 figma랑 다름. 도움말 화면 홈 화면에서 오른쪽 위에 ? 버튼 없어서 그 화면에 들어갈 방법이 없음.
>
> 적용하고 빌드해

(The report still has old parts and differs from Figma; the intro's alarm button differs; there is no ? on Home to reach help. Apply and build.)

> 직접 입력 모드는 구현 안 할 거니 todo에서 제외하라
>
> 알람 설정 화면에서 기존에 시계 다이얼로 시간 고르던걸 휠 컴포넌트(아이폰처럼) 변경하는 것 구현하라.

(Drop manual entry from the to-do. Replace the clock dial with an iPhone-style wheel.)

- **Handed to AI:** the Compose code for each frame, reading Figma `535:9` through the MCP server, unit and device tests
- **Output:** four tabs, Home and trip, the report tab, intro, help and the on-time sheet, the Sunday reminder, the time wheel (`47ee685`). Not committed by the AI

### 5b. [11-12 15:07 → 11-13 12:27] Prep-time wheel, nickname, reset, contact, alarm-time sheet → `d296ce4`

> 내 정보에 "기록 초기화" 메뉴 구현하고 백엔드 요청 항목에 추가해줘
>
> 준비 시간 구현한 화면에서 '누르면 휠로' 라고 나와있는 문구 삭제해줘. 도움말 화면에서 문의하기 버튼도 구현해주고. 관련해 백엔드에 요청할 항목도 있을테니 작성해줘.

(Add "reset history" to the me tab and a backend request. Remove the "tap for the wheel" hint, add a contact button in help, and write its backend request.)

> 홈 화면에서 정시 도착 확률 nn% 맨 위 알람에 뜨는 것 구현 안 된 것 같아. 이동 탭에서도 마찬가지고.
>
> 홈 화면 맨 위 다음 알람 칸에 위치 뒤에 제목만 나오게 해줘 시간 말고

(The on-time % is missing on Home and the trip tab. Show only the title after the place on the top card, not the time.)

- **Handed to AI:** the screens, and moving its own backend edits into backend requests
- **Output:** prep-time wheel, nickname field, learning reset, contact, the alarm-time sheet (`d296ce4`)

### 5c. [11-16 12:07 → 11-17 22:31] Alarm detail, add sheet, route switch, real-phone bugs → `76e7799`, `e598e97`

> 회원가입 시 비밀번호 확인 칸의 UI가 별로야. 입력할 때부터 안 맞으면 빨간색으로 표시되고, 완전 일치했을 때 체크 표시가 떠야돼.
>
> figma HE 2-8 화면들 참고해서 일정 추가 화면 수정해줘.
>
> 이 화면을 홈 위 바텀시트로 띄우는 것과, 그 뒤의 "알람 정하는 중" · "알람 확인" 시트도 진행해야지. 2-8 사진 관련된 건 다 구현하라.

(Live mismatch and a check mark on password confirm. Rework Add Event per HE 2-8, as a sheet over Home with the "deciding" and "confirm" sheets.)

> 소개원실 오프라인 시 눌러서 다시 시도 버튼 수정하는 거 진행하자. figma 2-6에 나온 사진처럼
>
> 소개원실 시각 바꾸기 눌렀을 때 예시로 뜬 3개 시각 말고 다른 시각을 휠로 설정하려고 하면 세팅이 불가하게 세팅되어있어. 가능해야 해. 그리고 3가지 시각 뜬 게 다 100%로 뜨는 게 이상해.

(Redo the offline retry button as in Figma 2-6. A wheel time other than the three options can't be saved; it must be. All three options showing 100% is odd.)

> 지금 시각 전에 울리는 알람 세팅 시 생성은 안 되는데 생성이 됐다는 문구가 밑에 뜨게 돼. 이 문제 해결하라
>
> 알람 상세 페이지 이런 화면으로 수정하자. figma 참조.
>
> 개발자 말투 나오는 건 전부 수정됐어?

(A past-time alarm shows "created". Redo alarm detail per Figma. Is all developer tone fixed?)

> 더 빠른 경로가 있으면 지도에 표시하는 것에서 그치지 않고 그 경로를 선택할 수 있게 버튼을 만들어야 하는 것 아니야? (…) 알람 울리는 시각이 현재보다 전이면 알람 세팅 자체가 안 돼야 해.

(A faster route needs a button to pick it. An alarm before now must not be set at all.)

> 오늘 울렸던 죽과이 알람이 출발 처리가 안 됐어. 왜 그랬는지 확인하고, (…)
>
> 앱이 왜 꺼져 근데? 꺼져도 다시 이어야지

(Today's alarm never recorded a departure; find out why. Why did the app stop? It must resume.)

> 경로 바꾸기 했는데 이동탭에서 여전히 이전 경로가 보이는 문제 존재. (…)
>
> 이 경로로 바꾸기 버튼이 홈 화면에서는 굳이 안 떠도 될 것 같아. (…) 알람 상세 페이지에 경로 지도가 도보로 이동하는 건 반영이 안 된 경로를 보여주는 것 같아. (…)

(A switched route still shows the old one in the trip tab. Drop the switch button from Home; the map leaves out the walking legs.)

- **Handed to AI:** the screens from Figma `545:920` and HE 2-8, the causes of each phone bug from the code and the device log
- **Output:** alarm detail, add and edit sheets, offline retry, the tone sweep (`76e7799`); route switching, the past-time rule, tracking resumed after a force stop (Android cannot run a force-stopped app until it is opened), walking legs on the map. The 90% cap from this section was withdrawn in 5d

### 5d. [11-18] Late alarms and a real-trip bug report → `4ecf9bc`

> 일정 시작보다 늦은 알람 시각을 저장 자체를 막아줘. 알람 울릴 때 뜨는 시각이 뭘 의미해?

(Block saving an alarm later than the event start; what does the time on the ringing screen mean?)

> 오늘 센터필드 갔던 거 보니까 잘 가고 있는데 갑자기 경로 이탈이라고 뜨기도 했고(지하철 다 이동 끝나고 걸어가는 도중), 처음에 이동 중인 건 트래킹이 되는데 위치를 아직 받지 못했다고 오랜 시간 동안 떴어(오프라인임) 그리고 알람 상세 페이지에 '알람이 맞춰져 있어요' '직접 정한 시각' 이런 문구 필요 없을 것 같아.

(On today's trip: "off route" while walking after the subway, and "no location yet" for a long time while offline. Drop two labels from alarm detail.)

- **Handed to AI:** the alarm save path and the ringing screen code; the off-route check and the location-freshness text, with the user's account of the trip
- **Output:** late alarms can no longer be saved, and the three times on the ringing screen were explained (set ring time, event start, arrival); the off-route check now covers the walking legs, the stale-location text was fixed, and the two labels were removed from alarm detail (`4ecf9bc`)

## 6. Park Junha (server)` with:

```markdown
## 6. Park Junha (server)

Prompts verbatim, with an English gloss; times are KST. Pasted teammate messages are shortened to
`(…)`, background-task notices are left out, and an email address is elided as `[…]`.

### 6a. [11-10 17:24 → 19:54] Is the password-reset mail really sent?

> Iteration 4가 시작됐고 이번 내 역할은 백엔드 개발이야.
>
> 먼저 PM이 이렇게 나한테 요청했는데, 지금 상황 파악 후 이 이슈 관련해서 상황이 어떤지, 무엇을 해볼 수 있는지 간결하게 보고해. (…)

(Iteration 4 has started and my role is backend. The PM asked me this; find out where things
stand on these issues and what can be done, and report briefly.)

> "비밀번호 수정할 때 비밀번호 초기화 메일이 실제로 발송 되는지 " -> 이거 실제로 emulator 돌려서 지금 가는지 실험해볼 수 있어?
>
> 없으면 그냥 네가 가상기기 만들어서 테스트해봐.

(Can you run an emulator and test whether the reset mail is really sent? If there is no device,
make a virtual one and test.)

> […] 이메일로 계정 하나 가입하고, 이거로 확인 코드 받기 까지 해줘.
>
> 이거 초기화 메일 발송하는 로직 자체는 언제 개발된건지 봐줄 수 있어? 날짜랑 iter-x 몇에 된건지

(Sign up an account with this email and request the code. When was the reset-mail logic built —
the date and which iteration?)

- **Handed to AI:** making the emulator `JIT_API_34`, building the app against Render, the sign-up and the reset request, timing it from the device log, finding the commit
- **Output:** 202 in 165 ms and no mail; the server did not try to send it. Render's free plan blocks SMTP; recommended an HTTPS mail API. The logic came in Iteration 3 (`377825e`, 11-03, server 0.18.0). The fix itself was done by another teammate

### 6b. [11-15 20:52 → 23:27] The backend scope and eight features → `285495d` … `86a1293`

> 이번 iteration backend 작업자로 작업하고 있는 중이야.
>
> 각종 문서 읽어서 문맥 파악하고, github wiki에도 문서 있으니까 필요하면 적절히 참고해. (…) PM이랑 다른 팀원들이 이렇게 요청했는데, 이거 고려해서 백엔드에서 해야할 작업 TODO 생각해보고 뭐 해야할지 작업 범위 알려줘. 그리고 figma는 이 레포 등에 있는 문서 참고해서 접근할 수 있는지 아닌지 알아보고 보고해. (…)

(I'm the backend developer this iteration. Read the documents and the wiki for context. Given
what the PM and teammates asked, work out the backend to-do and the scope, and find out whether
Figma can be reached from what is in the repository.)

> 비밀번호 재설정 메일 발송 고치기: -> 이건 다른 팀원이 이미 해서 해결됐어.
> 나머지 P0, P1, P2들에 대해서 작업 계획 각각 세우고, subagent 띄워서 worktree에서 작업 후, 제대로 동작한다는걸 가능한 선에서 (emulator 띄우는 등) 끝까지 검증하고 완료되면 각각 back-iter4브랜치에 머지해놓고 나한테 결과 보고해.

(The reset mail is already fixed by another teammate. Plan each of the remaining P0–P2 items,
build each with a sub-agent in a worktree, verify it works as far as possible (an emulator and so
on), merge each into back-iter4 when done, and report.)

> 안쓰는 로컬 브랜치 다 지우고, 피처 하나마다 subagent 하나씩 띄워서 코드리뷰/기능구현완료여뷰 리뷰 다시 받아
>
> 모든 이슈를 다 고치고 고친 후 브랜치 정리해.

(Delete the unused local branches, and have one sub-agent per feature review the code and whether
the feature is complete. Fix every issue, then clean up the branches.)

> 그럼 다시, 간략하게 구현된 기능 리스트 (요청 source 말고) "제목: 간단한 설명" 이렇게 프론트에 이미 구현된 거, 백에서 먼저 구현한거 나눠서 표로 작성해주고 그 다음 별도로 프론트에 요청할 사항 모아줘.
>
> 프론트에 이미 구현돼 있던 것 (이번에 서버를 붙임), 백엔드에서 먼저 구현한 것 (앱 연결이 필요함)
> 이것들, subagent 하나 띄워서 맨 처음 내가 줬던 팀원 요청사항 메시지랑 todo 문서들에서 요청한거랑 실제로 다 맞는지 검사 한번 해봐.

(List the features as "title: short description", split into those the app already had and those
the server built first, then collect what to ask the app for. Have a sub-agent check both lists
against the teammates' first message and the to-do documents.)

- **Handed to AI:** the scope, the eight features and their tests, the reviews, the contract pages for the app, the route-history API ("그래 만들어")
- **Kept:** which items to build, the decision that the reset mail was not ours, the push
- **Output:** `285495d` … `2dc772b` (features and review fixes), `86a1293` (route history), `APP_VERSION` 0.21.0, `docs/iter4/server-*.md`; pushed to `back-iter4`

### 6c. [11-16 15:44 → 15:55] Merge into main and the endless loading on Home → `a175b4d`

> 지금 main에 back-iter4 merge할수있는지 확인해보고 가능하면 merge 해줘.
>
> 지금 Render에 푸쉬는 됐는데 안드로이드 폰 연결했는데 main기준으로 안드로이드 폰에 앱 다시 빌드해줘. 지금 다른 컴에서 했을때 첫 화면에 데이터가 안 와서 빈 화면에 무한로딩 뜨는데 확인해봐

(Check whether back-iter4 can be merged into main and merge it. Render is deployed; build the app
from main on the connected phone — on another computer Home stays empty with endless loading.)

- **Output:** `a175b4d` deployed (0.21.0); the app from `main` installed on the phone. The loading was not reproduced that day (see 6f)

### 6d. [11-17 23:02 → 23:08] Where does an inquiry go?

> 최근 backend iter4에서 구현한거중에 "문의하기"에 관련된 거 있어? (…)
>
> 지금은 staff 계정이 없어? 우리가 만들 권한은 있어?
>
> 너가 해봐

(Is the inquiry feature in the iter4 backend? A teammate asks where it goes. Is there a staff
account, and can we make one? — Check it yourself.)

- **Output:** inquiries are stored in the database and shown in the Django admin; the team mail needs `SUPPORT_INBOX_EMAILS`. A read-only check found one superuser and three staff accounts; nothing was written

### 6e. [11-18 13:52 → 14:16] No probability on the quick picks → `82e044e`

> PM이 이런 피드백 줬는데 이거 이번 iteration에서 backend에서 할 일이야 frontend에서 할 일이야? (…)
>
> 1번 고치는거 작업 진행하고 에뮬레이터 테스트까지 진행해. 별도 코드 리뷰는 받을 필요 없어.
>
> 이번 작업을 문제 현상: 원인: 해결한 방법: 한계점: 이렇게 한줄씩 간략히 설명

(Is the PM's feedback on the alarm-time sheet backend or frontend work? Fix item 1 and test it on
the emulator; no separate review needed. Then explain it as symptom, cause, fix, limit.)

- **Output:** the server had sent null for the three options when one variance was unknown; now the unknown side is fixed at its expected value (Kakao's travel time, or the entered prep time, else 30 minutes). Limit: the probability can come out too high

### 6f. [11-18 19:28 → 20:25] The endless loading, reproduced and fixed → `0a15bc5`

> PM 피드백: 저희 앱 뭔가 살짝 꼬인 것 같은데.. (…)
>
> 최근에 무한로딩 고쳤던 것 같은데, 지금도 비슷한 상황이 생기나봐. 에뮬레이터로 시나리오별로 재현해보고 root cause가 뭔지 파악해봐.
>
> 이거 별도 브랜치로 만들고 front-iter4로 머지할게. 작업도 여기서 하고.
>
> 무한로딩 시나리오 만들어서 수정 후 고쳐졌다는게 검증되는지 봐. 새 브랜치 하나 만들어서 작업해

(The PM reports endless loading after reopening the app or logging in again. Reproduce it by
scenario on the emulator and find the root cause. Make a separate branch to merge into
front-iter4; check the scenarios pass after the fix.)

- **Handed to AI:** the scenarios, the thread dump, the fix and a regression test
- **Output:** five 401s at once with an expired token filled OkHttp's five slots per host, so the token refresh could never run. The refresh now has its own dispatcher; all three failing scenarios pass, and `TokenRefreshDeadlockTest` (eight requests at once) fails without the fix. `0a15bc5` on `fix/iter4-token-refresh-deadlock`, merged into `front-iter4` by the app owner
