# AI Collaboration Report: Iteration 4 (2026-11-07 ~ 2026-11-20)

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 (draft) | 2026-11-16 | Structure; Kim Jinho's part (PM), sections 1–7 and prompt log 1–4; repository facts on `front-iter4` `a52d9b2` |
| 0.2 (draft) | 2026-11-16 | One more error in section 4 (the first wiki drafts, caught by reviewer agents) and a takeaway; route history was not reviewed |
| 0.3 | 2026-11-19 | Kim Jinho's part from 11-16 to 11-19: the TA meeting deck, the UAT APKs and cycle 2, answers to the TA's questions on the learning, and the Iteration 4 final merge (`main` `16b232e`); prompt log 4a–4c |
| 0.4 | 2026-11-19 | Kim Sooyeon's part (app): sections 1–6 and prompt log 5a–5d |
| 0.5 | 2026-11-20 | Kim Jinho's part for 11-20: the pages and the submission files brought to the final `main` `9496202` (the app's three fixes of 11-19 evening), the demo video on `iteration-4-demo`; prompt log 4d |
| 0.6 | 2026-11-20 | Park Junha's part (server): sections 1–7 and prompt log 6a–6f; in section 1, `0a15bc5` is Park Junha's token-refresh fix of 11-18, not one of the app's fixes of 11-19 evening |

Written by: Kim Jinho (PM) · Contributors: Kim Jinho, Kim Sooyeon (app), Park Junha (server)<br>
Tools used: Claude Code (Opus 5.5) in VS Code with the Figma MCP server and multi-agent workflows (Kim Jinho); Claude Code with the Figma MCP server, the GitHub MCP server for CI logs, and an Android emulator for the device tests (Kim Sooyeon); Claude Code (Opus 5.5) in the Claude desktop app with the Figma connector, sub-agents in their own git worktrees for building and reviewing, and an Android emulator (`JIT_API_34`) and a USB phone for the device checks (Park Junha)<br>
Full prompt log: [AI Collaboration Report — Iteration 4 — Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-4-%E2%80%94-Prompt-Log)

**How we reviewed the history.** Kim Jinho: his three Claude Code sessions on the project
(11-08 app check and HE sheet; 11-08 Figma redesign and bug fixes; 11-16 – 11-19 this iteration's
demo and wiki, the TA meeting deck, UAT cycle 2 and the final merge), prompts and replies, checked against the Figma section `535:9`, the local worktree
`front-iter4` and the commits on GitHub. His other sessions in this period were about a personal
tool outside the project and are left out. Kim Sooyeon: Claude Code sessions on the app from 11-10 to 11-18 (the tab skeleton and HE screens behind `47ee685` and `d296ce4`; the alarm detail, add sheet and route screens behind `76e7799` and `e598e97`; the 11-18 work after `e598e97`), prompts and replies, checked against the Figma section `535:9`, the local worktree and the commits. Sessions outside this PC are not included. Park Junha: two Claude Code sessions on the server (11-10 the reset-mail check; 11-15 – 11-18 the backend scope, the 0.21.0 features and their reviews, the merge and deploy, the quick-pick probability fix and the endless loading), prompts and replies, checked against the commits on `back-iter4` and `fix/iter4-token-refresh-deadlock`. A second copy of the 11-15 session file is the same session and is counted once. Raw sessions are not attached.

---

## 1. Where AI Was Used

| Who · tool | Work | Where to check |
| --- | --- | --- |
| Kim Jinho · Claude Code | HE follow-up: the evaluator sheets turned into eleven themes, each with the code location of the finding on `main` `86ba415` | `HE-feedback.md` (team folder); Testing, Iteration 4, section 7; prompt log 1 |
| Kim Jinho · Claude Code + Figma MCP, multi-agent | The Figma section "피드백 적용": 35 redesigned frames, a shared components board (44 icons, `fb/*` components), an overview board with 13 open decisions. One agent drew the new Home, nine drew the rest, five other agents reviewed at real size | Figma `535:9`, overview `560:1897`; prompt log 2 |
| Kim Jinho · Claude Code, multi-agent | A bug hunt behind the HE findings: 57 candidates, 51 fixed (48 distinct), then 8 reviewers with one adversarial verifier each found 28 problems in the fixes, all fixed. Unit tests 1,041 → 1,253, 67 device tests and the local replay E2E passed | Branch `fix/iter4-he-bugs` (`656c280`, pushed 11-16, not merged — section 6); prompt log 3 |
| Kim Jinho · Claude Code | This iteration's `iteration-4-demo` README, the Testing page for Iteration 4, this report, and the v4.0 drafts of the Requirements and Design pages; all four test suites run locally on the merged snapshot | `iteration-4-demo`; wiki commit of 11-16; prompt log 4 |
| Kim Jinho · Claude Code | The Iteration 4 TA meeting deck in the course template's page order (python-pptx on the Iteration 3 theme, rendered with PowerPoint to check every slide); a screenshot of the schedule sheet; local response-time measurements on a throwaway 0.21.0 server | Team folder `ta-meeting`; prompt log 4a |
| Kim Jinho · Claude Code | UAT: the APK for cycle-1 stragglers (0.14.0, `d296ce4`), the cycle-2 sheet rewritten as one 21-step flow of about 40 minutes with the UI strings checked in the code, and the cycle-2 APK (0.15.0, `fffab60`) | Team folder `uat/cycle2`; Testing, Iteration 4, sections 6.2–6.3; prompt log 4a |
| Kim Jinho · Claude Code, one sub-agent | The Iteration 4 final merge: `back-iter4` `82e044e` and `front-iter4` `e598e97`, `4ecf9bc` into `main` (a fast-forward after all four suites passed locally; the pull request could not be opened from the PM's tools), the version 0.15.1; the wiki pages and the demo README updated to the merged code (a sub-agent rechecked the Requirements and Design statuses against it) | `main` `16b232e`; prompt log 4c |
| Kim Jinho · Claude Code, one sub-agent | 11-20: the pages, the demo README and the submission files (wiki PDFs, the schedule sheet export, the APK) brought to the final `main` `9496202`, after the token-refresh fix of 11-18 (`0a15bc5`, Park Junha, merged into `front-iter4` on 11-19 in `8595842`) and the app's two fixes of 11-19 evening (`17816cd`, `0b3d308`); the app suites run again locally; the demo video committed to `iteration-4-demo` | wiki 4.2; prompt log 4d |
| Kim Sooyeon · Claude Code + Figma MCP | The HE redesign in code: four tabs, Home, trip, report and me tabs, first-run intro, help and the on-time sheet, the time wheel, the nickname field, learning reset, contact, the Sunday reminder | `4ae1b27`, `47ee685`, `d296ce4`; prompt log 5a–5b |
| Kim Sooyeon · Claude Code + Figma MCP | Alarm detail (Figma `545:920`), the alarm-add sheet and the event edit page in the same layout, the offline retry button (HE 2-6), the developer-tone sweep (HE 2-1), the route choice screen | `76e7799`, `e598e97`; prompt log 5c |
| Kim Sooyeon · Claude Code | Server 0.21.0 connected in the app: custom alarm time, revert to recommended, confirm, the "change alarm?" proposal card with heads-up and deadline (C1); login lock countdown and remaining attempts (C2); saved-home name clash in the name field with the server's normalization (C3); learning reset queue cleanup (C4); 254-character reply email (C5); route field filled from the last chosen route (C8) | `4ecf9bc` (after `e598e97`); prompt log 5d |
| Kim Sooyeon · Claude Code | Bugs found on real trips and fixed: tracking resumed after a force stop, walking legs on the route map, a false "off route" on the final walk, a stale "no location yet" underground, the weekly summary that was fetched but never drawn, one 12-hour clock format across the app | `4ecf9bc`; prompt log 5c–5d |
| Park Junha · Claude Code + Android emulator | 11-10: does the deployed server send the password-reset mail? The AI made an emulator, installed the app against Render, signed up a test account and timed the request: 202 in 165 ms and no mail, so the server never tried to send it. Cause found in the repository: Render's free plan blocks outbound SMTP, and the API answers 202 even when sending fails. Fixed later by another teammate | No commit; prompt log 6a |
| Park Junha · Claude Code + Figma connector | 11-15: the backend scope for Iteration 4 from the HE sheet, the meeting to-do file, the Figma section `535:9` and the teammates' messages, as a P0–P2 list | `todos/iter4-todo.md` (git-excluded); prompt log 6b |
| Park Junha · Claude Code, sub-agents in worktrees | 11-15: eight server features, one sub-agent per feature in its own worktree, then one fresh reviewer per feature (code and "does it do what was asked"): recurrence scope "this / following" (BE-A2), login lock after 5 wrong passwords (BE-A3), user-set alarm time, confirmation and change proposals (BE-H3a/b/d/e), first-run guide (BE-H4), in-app inquiry (BE-H4b), saved-place name clash (BE-H9), haeyo-style server sentences (BE-R1), learning reset (BE-RESET). `APP_VERSION` 0.21.0, a contract page per feature for the app | `back-iter4` `285495d` … `2dc772b`; `docs/iter4/server-*.md`; prompt log 6b |
| Park Junha · Claude Code | 11-15: the "recent route / most-used route" API that the PM asked to prepare before the design | `86a1293`, `docs/iter4/server-route-history.md`; prompt log 6b |
| Park Junha · Claude Code | 11-16: `back-iter4` merged into `main` and deployed (0.21.0, six migrations on the shared database); the app built from `main` on a phone to check the endless loading on Home | `a175b4d`; prompt log 6c |
| Park Junha · Claude Code | 11-17: where an in-app inquiry goes, what a staff account is, and whether one exists (read-only check of the shared database) | No commit; prompt log 6d |
| Park Junha · Claude Code + phone | 11-18: the quick-pick options of the alarm-time sheet showed no probability; the server sent null when one of the two variances was unknown | `82e044e`; prompt log 6e |
| Park Junha · Claude Code + emulator | 11-18: the PM's endless loading after reopening the app or logging in again, reproduced by scenario; the cause was in the app (a token-refresh deadlock), fixed on its own branch and checked on the emulator | `0a15bc5` on `fix/iter4-token-refresh-deadlock` (merged into `front-iter4` in `8595842`); prompt log 6f |

**Not handed to AI:** which HE themes go first and the frontend/backend split (the PM), the team
decisions listed on the Figma overview board (stored on the account vs the device, no direct-input
mode for the wheel, the add sheet for every new event), Render deploys and the UAT sessions. A push
to `main` is done only when the PM asks for it (the final merge of 11-19). Deleting test accounts from
the shared database was asked on 11-18 and refused by Claude Code's permission check; the PM got a
list-first snippet to run in the Render shell instead. In Figma, the existing 80 frames were not to be touched (prompt log 2); the AI
checked their positions and sizes afterwards. AI-written code is marked by
`Partly AI-generated (Claude)` comments: 639 in `APP` and `backend` at `5dc51ef`, 977 at
`a52d9b2`. `4ae1b27` (own event types) carries Claude as its git author. On the server, the AI did
not write to the shared database (creating or changing the staff account was left to the team), and
the pushes to `back-iter4` and the merge into `main` were done only when Park Junha asked.

## 2. Prompt History (excerpt)

1. [11-08 11:03] Kim Jinho: "SWPP-PJ-iter4 아래에 HE-feedback파일을 만들었는데, 이걸 .md파일로 변환한
   다음 각 피드백을 정리해서 기록해줘" → eleven themes with a severity matrix and code locations
2. [11-08 11:33] Kim Jinho: "피드백들을 전부 참고해서, 오른쪽에 새 섹션을 만들어줘, "피드백 적용"등의
   이름으로. … 기존 화면들은 일단 건드리지 말고" → Figma `535:9`, 35 frames
3. [11-08 16:18] Kim Jinho: "버그들은 일단 다 개선해줘" → 51 fixes and 28 review fixes, pushed on 11-16 as `fix/iter4-he-bugs`
4. [11-16 14:13] Kim Jinho: "깃허브에는 iteration-4-demo를 넣어서, 이번 iteration-4-demo에 들어가야할
   내용을 LectureNotes를 쭉 참고하고, 이전에 올라가있는 내용들도 전반적으로 쭉 참고해서 작성해둬." →
   this report, the demo README and the Testing page

5. [11-17 18:29] Kim Jinho: "UAT 사이클2에서의 내용을 쭉 작성해주고, 어떤 식으로 바꿨는지를 정리해서 ppt에
   담아줘" → the cycle-2 rows (21 steps), the cycle-2 APK and four UAT slides
6. [11-19 10:23] Kim Jinho: "새로운 커밋들은 다 main으로 넣어주고, 이거에 맞춰서 문서들도 다 업데이트해줘." →
   the final merge and this iteration's pages at 4.1

7. [11-11 11:03] Kim Sooyeon: "(하단 탭 todo) 골격 구현 시작. commit하지 말고 로컬로 유지." → the four-tab skeleton, kept local; this became the rule for the whole iteration
8. [11-18 19:28] Kim Sooyeon: "상한을 풀어 99/96/82를 그대로 보여줘. 그리고 너가 임의로 숫자를 만들어서 넣는 일은 튜토리얼 말고 절대 해서는 안 돼." → the cap removed, and every number on screen checked for where it comes from
9. [11-18 22:00] Kim Sooyeon: "오늘 센터필드 갔던 거 보니까 잘 가고 있는데 갑자기 경로 이탈이라고 뜨기도 했고(지하철 다 이동 끝나고 걸어가는 도중) …" → off-route measured on the whole journey, not only the transit line

10. [11-10 17:32] Park Junha: "… -> 이거 실제로 emulator 돌려서 지금 가는지 실험해볼 수 있어?" (on the reset mail) → an emulator test against Render: 202 in 165 ms, no mail
11. [11-15 21:21] Park Junha: "나머지 P0, P1, P2들에 대해서 작업 계획 각각 세우고, subagent 띄워서 worktree에서 작업 후, 제대로 동작한다는걸 가능한 선에서 (emulator 띄우는 등) 끝까지 검증하고 완료되면 각각 back-iter4브랜치에 머지해놓고 나한테 결과 보고해." → eight features on `back-iter4`
12. [11-15 22:16] Park Junha: "피처 하나마다 subagent 하나씩 띄워서 코드리뷰/기능구현완료여뷰 리뷰 다시 받아" → one reviewer per feature; the findings fixed in `088a852` … `2fb26cf`
13. [11-18 19:28] Park Junha: "에뮬레이터로 시나리오별로 재현해보고 root cause가 뭔지 파악해봐." → the token-refresh deadlock (`0a15bc5`)

## 3. What AI Did Well

- **Finding the cause behind a usability complaint** (Kim Jinho). Team 1 wrote "back only by the
  on-screen button". While drawing the redesign, the AI read the code and found that the sign-up
  screen has no `BackHandler`, so a back swipe there closes the app. It became a bug, not only a
  design item (Figma overview board; Testing, Iteration 4, H2-7).
- **Separate makers and checkers** (Kim Jinho). In Figma, five reviewers who had not drawn the
  frames checked them at real size (numbers consistent across frames, one orange button per screen,
  clipped text, captions). In the bug fixes, eight reviewers each had a verifier who tried to
  refute every finding; 28 of the findings held, including one root cause behind three endless
  loading reports on the decision screen.
- **Reproducing a CI failure it couldn't read** (Kim Jinho, 11-16). CI run 94 failed its device
  job, and the log needs a sign-in. The AI started a second emulator so as not to touch the one
  already running another app on the PM's computer, ran the same `integration` package on the merged
  snapshot, and found the single failing test (`SignupScreenTest.kt:202`) in about four minutes.
- **Checking a merged snapshot before it is merged** (Kim Jinho, 11-16). Running all four suites on
  `front-iter4` showed that the 8 contract suites don't cover any 0.21.0 endpoint yet, and that the
  repository has no frozen evaluation set for the AI modules — both now open items in the Testing
  page.
- **Checking the cause in the code instead of guessing** (Kim Sooyeon). "The three quick options all show the same probability" was not an app bug: the server computes `cdf(quantile(τ) + buffer)` (`estimators.compute_alarm_math`), so a narrow duration distribution puts all three near 100. It went to the backend as BE-P100 instead of being patched in the app. "The weekly report only says 거의 맞았어요" turned out to be the app never drawing the server's summary: the summary card was dropped in `47ee685` and the text was fetched but shown nowhere.
- **Asking "is it already done?" before building** (Kim Sooyeon, 11-18). Each backend item was checked in the code before work started. For C8 (route history) the AI found that the server already returns a `preferred_key` from the last route chosen to the same destination, so the app filled the route field from it instead of building a second copy of the rule; the differences (origin, 90 days, the route actually taken) went to the backend as BE-PREF.
- **Real trips found what tests could not** (Kim Sooyeon). After a trip to Centerfield: the route line from the server ends at the last station, so walking from the station to the destination crossed the 300 m off-route limit; and the "no location yet" line only looked at fixes from the last two minutes, so it stayed on in the subway after many fixes. Both were fixed with tests that reproduce them (`JourneyProgressTest`).
- **Timing instead of trusting the screen** (Park Junha, 11-10). The app showed "sent" and no mail came. The AI compared the reset request (165 ms) with a health request at the same moment (about 100 ms): about 70 ms is too short to open an SMTP connection, so the server never tried. With Render's free-plan SMTP block from `render.yaml`, that put the cause in the server's mail settings, not the app.
- **One reviewer per feature, not one for all** (Park Junha, 11-15). Each of the eight features got a reviewer with fresh context that checked both the code and the original request. They found problems the first pass had missed, for example a "this occurrence" edit that could undo a racing "following" split (A2-1), an over-long email that made the login lock fail with a database error (A3-1), and an inquiry mail sent inside the request so a slow mail server held the response (I-1). All were fixed before the push (`088a852` … `2fb26cf`).
- **Reproducing a bug by scenario before fixing it** (Park Junha, 11-18). The endless loading only happened sometimes. The AI listed scenarios and ran each on the emulator: it froze only with an expired token and five requests at once. A thread dump showed one request waiting for the token refresh and four waiting for its lock; OkHttp runs at most five requests per host, so the refresh never started. The fix gives the refresh its own dispatcher, and a test with eight requests at once fails without it (`TokenRefreshDeadlockTest`).

## 4. Hallucinations and Errors

| What the AI asserted or did | How we caught it | Cost |
| --- | --- | --- |
| 11-16: the first demo README said that on server 0.20.0 a recurring event's weekday chips "show but are disabled". That was the frontend's 11-13 note about a local change; on `main` the row is hidden | The AI's own check of `AddEventScreen.kt` before the push | One sentence, fixed before the push |
| 11-16: a first Testing draft credited the tab skeleton to commit `1b37160`, because `git log --diff-filter=A` returned the commit that first created `AppRoute.kt`, months earlier | The AI's own check: `AppTab` appears in `47ee685` | One sentence, fixed before the push |
| 11-16: the frontend's to-do file describes an offline route cache for the trip tab (Room `cached_route`) as done; it is not on `main` | `git grep` on the snapshot | Left out of the README's feature list |
| 11-16: the first pushed drafts of this iteration's wiki pages had twenty wrong or misleading claims (6 on the Design page, 5 on Requirements, 9 on the Testing page, this report and the demo README). Examples: the Design page said only the automatic triggers raise a change proposal (the own-time check runs on every recompute, `alarm_control.py:327–345`); the Testing page credited the duration wheel to `47ee685` (it came in `d296ce4`) and counted the new `reminder` package as Platform code (the coverage script counts it as "Other") | Three reviewer agents with fresh context, each given only the pages and the code, not the drafts' reasoning | A second wiki push the same day; every finding was checked in the code before it was fixed |
| 11-18: the deck's Feature Testing slide showed only coverage by layer, which doesn't say which features were tested | The PM, against the template's "features tested, remaining tests" | The slide redrawn as a feature × test-type table, from the test files on `fffab60` |
| 11-18: after the cycle-1 sheet changed, the AI wrote "11/17 추가 진행" (run again on 11-17) next to three cases; the sheet has only the date 11-16 | The AI's own render of the slide | Removed before the PM saw it |
| 11-19: the new app code on `front-iter4` failed lint (`MissingPermission`, `AlarmNotifications.kt:177`, a `Partly AI-generated` function); CI would have failed on `main` | Running the CI app command locally before the merge | A permission check in the codebase's own pattern, committed with the merge (`491d60b`) |
| 11-08: the Figma redesign included a direct-input mode for the time wheel (`546:607`) | The team decided on 11-12 not to build it | The frame stays as a record; the app has only the wheel |
| 11-16: the AI said both failing device tests on `main` were timing problems (a missing `waitForIdle`). The nickname test actually re-typed the same text "수연", so no change was signalled | Running the test after the "fix" still failed; the real cause was found in the test | The test now types "수연이"; the other test needed `performScrollTo()` |
| 11-16/17: asked why the three options all show 100%, the AI explained the server cause and, when Kim Sooyeon said to unify anyway, capped the display at 90% without saying that this hides the difference: server values 100/98/88 showed as 90/90/88 | Kim Sooyeon saw the three options still look the same on 11-18 | The cap removed; numbers on screen are now the server's own. Rule set: the app never makes up a number outside the tutorial |
| 11-18: the alarm-time sheet showed 90% for an alarm set after the event start. `availableMinutes` treated any alarm later than the start as "the night before" and added a day (9:30 for a 9:00 event → 23.5 hours left) | Kim Sooyeon set such an alarm on the phone | Alarms up to 12 hours after the start are now "after the start": 0%, a warning, and saving is blocked. The same bug had been sending the previous day's 9:30 to the server |
| 11-18: the AI said aligning the AI-summary threshold and the "too few records" verdict needed nothing in the app. The two count differently (arrivals in the week vs arrivals per probability bucket), and the app computes "N more trips" from the bucket | The AI's own check of `services.py` and `ReportMapping.kt:216` | Corrected the same evening; logged with the backend request BE-LLM1 |
| 11-15: the first build of the eight server features had one high and about thirteen medium problems (races in the recurrence split, the login lock failing on long emails, the inquiry mail blocking the response, gaps in the learning reset such as offline uploads re-learning erased mornings) | One fresh reviewer per feature (prompt log 6b) | One round of fixes the same evening, before the push |
| 11-15: the AI's report said the new features were "연결돼 있어요" (connected), while only the server APIs existed; the app did not call the alarm-control endpoints yet | Park Junha's follow-up questions ("화면이랑 연결도 한거야?") | The report rewritten as two tables (already used by the app vs server first) with a request list for the app |
| 11-18: explaining why the options showed 90%, the AI wrote "11월 16일 결정" as if the team had decided the cap; it had copied a code comment in the app | Park Junha asked whether that decision was made in this session | Corrected in the reply: the cap came from `76e7799`, and no team record of the decision exists |

## 5. Prompt Revisions

- **The bug fixes** (Kim Jinho; prompt log 3). "버그들은 일단 다 개선해줘" was enough because the AI had
  already listed three confirmed bugs (K1–K3) with their causes; it then hunted for the same kinds
  of bug first and fixed only the confirmed ones, test first. The prompt was not revised, but the
  scope it produced (90 files, +7,687 lines) was larger than one review could hold, and it overlapped
  with the app owner's work on `main` (section 6). Next time: name the scope and the branch owner.
- **"Don't make up numbers"** (Kim Sooyeon; prompt log 5d). The first prompt, "그래도 통일해" (unify anyway), asked for a look and got a number that was not true. The revised prompt named the rule instead of the look: "너가 임의로 숫자를 만들어서 넣는 일은 튜토리얼 말고 절대 해서는 안 돼". With it the AI listed every number the app computes itself (the departure time on the route card, the probability between the three options, the trip ETA) for a decision.
- **"Skip what is already built"** (Kim Sooyeon; prompt log 5d). "C3도 진행해. 이미 구현됐으면 빼고" made the AI check the code before each item. It saved the C8 work above, and it reported "nothing was done yet" for C3–C5 instead of rewriting existing code.
- **"Split by who uses it"** (Park Junha; prompt log 6b). "이번에 구현한 feature 하나당 bulletpoint 하나씩" gave a list in which "connected" could mean the server API, an app call or a screen. The revised prompt asked for two tables, "프론트에 이미 구현된 거, 백에서 먼저 구현한거 나눠서", and then for a sub-agent to check both against the teammates' first message and the to-do documents; the result became the request list for the app.

## 6. Manual Fixes and Why

- **Left unmerged for eight days** (Kim Jinho): the 11-08 bug fixes stayed staged in a local
  worktree on `86ba415` until 11-16, when they were pushed as `fix/iter4-he-bugs` (`656c280`, the
  1,253 unit tests passing again). The app owner built the HE screens on `main` in the meantime
  (`47ee685`, `d296ce4`); a trial merge shows 16 conflicting files (sign-up, `HomeViewModel`,
  `EventRepository`, the removed risk-choice screen), so the merge is done by hand with her.
- **Wiki and demo branch** (Kim Jinho): every page was read before the push; the UAT results, the
  demo video and the members' own sections are left for the people who have them.
- **The TA meeting deck** (Kim Jinho): the PM reordered and removed slides by hand and recorded the
  demo video; the AI then fixed only what he named (two testing slides, the cycle-2 colors, the
  embedded video) and renumbered the pages.
- **The 90% cap withdrawn** (Kim Sooyeon): a nicer-looking number that is not true is worse than an odd one.
- **Past-time alarms** (Kim Sooyeon): the AI's first fix kept the event and showed a message. Kim Sooyeon judged that the alarm must not exist at all; now the just-created event is deleted and the inputs stay.
- **Alarms after the event start** (Kim Sooyeon): first shown as 0% with a warning, then blocked on save.
- **The route choice screen** (Kim Sooyeon): the first build followed the Figma frame but was too large to show two cards; the duration went from 28 sp to 20 sp and the badges moved next to it in their old colors.
- **Server rules stay on the server** (Kim Sooyeon): the AI was not allowed to edit `backend/`; when a rule had to change (BE-P100, BE-PREF, BE-LLM1), it was written as a backend request instead of being copied into the app.
- **The shared database stays with the team** (Park Junha): the AI may read it for a check, but the staff account and its password were left to the team; the AI only gave the commands.
- **Where a fix belongs** (Park Junha): the endless loading turned out to be an app bug. Park Junha put the fix on a separate `fix/` branch from `front-iter4` instead of `back-iter4`, and the app owner merged it.
- **Pushes and merges on request** (Park Junha): the sub-agents merged into the local `back-iter4` only; the push and the merge into `main` waited for Park Junha's go.

## 7. Takeaway for Iteration 5

- Give a multi-agent run a scope and a branch owner before "fix everything"; a large staged change
  that no one merges is lost work.
- Before writing that something is done, check it on the commit that will be submitted, not in a
  to-do file.
- Run all four suites on a merged branch before merging it; CI only runs on `main` and pull
  requests. On 11-19 this caught a lint error that would have failed `main`.
- Answer the TA's "does the learning work?" with numbers: a frozen set of constructed mornings,
  run with and without learning (raw Kakao, a fixed buffer), before the beta.
- Have a fresh-context reviewer check AI-written documentation against the code before it is
  pushed, not after.
- Commit the AI module's evaluation set and thresholds before the next results.
- When a number on screen looks wrong, change where it comes from, not how it is shown.
- Use the app on a real trip before calling a tracking feature done.
- Measure a "success" response before trusting it: a 202 that comes back in 165 ms cannot have sent a mail.
- When a report says a feature is "connected", ask connected to what: the server API, an app call, or a screen.
- Reproduce an intermittent bug by scenario (and a thread dump) before fixing it; the same scenarios then check the fix.

