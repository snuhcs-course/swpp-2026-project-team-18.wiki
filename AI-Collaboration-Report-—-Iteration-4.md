# AI Collaboration Report: Iteration 4 (2026-11-07 ~ 2026-11-20)

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 (draft) | 2026-11-16 | Structure; Kim Jinho's part (PM), sections 1–7 and prompt log 1–4; repository facts on `front-iter4` `a52d9b2` |
| 0.2 (draft) | 2026-11-16 | One more error in section 4 (the first wiki drafts, caught by reviewer agents) and a takeaway; route history was not reviewed |
| 0.3 | 2026-11-19 | Kim Jinho's part from 11-16 to 11-19: the TA meeting deck, the UAT APKs and cycle 2, answers to the TA's questions on the learning, and the Iteration 4 final merge (`main` `16b232e`); prompt log 4a–4c |

Written by: Kim Jinho (PM) · Contributors: Kim Jinho, Kim Sooyeon (app), Park Junha (server)<br>
Tools used: Claude Code (Opus 5.5) in VS Code with the Figma MCP server and multi-agent workflows (Kim Jinho); _Kim Sooyeon's and Park Junha's tools to be added by them_<br>
Full prompt log: [AI Collaboration Report — Iteration 4 — Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-4-%E2%80%94-Prompt-Log)

**How we reviewed the history.** Kim Jinho: his three Claude Code sessions on the project
(11-08 app check and HE sheet; 11-08 Figma redesign and bug fixes; 11-16 – 11-19 this iteration's
demo and wiki, the TA meeting deck, UAT cycle 2 and the final merge), prompts and replies, checked against the Figma section `535:9`, the local worktree
`front-iter4` and the commits on GitHub. His other sessions in this period were about a personal
tool outside the project and are left out. _Kim Sooyeon (app, `47ee685`, `d296ce4`) and Park Junha
(server, `back-iter4`) add their review here._ Raw sessions are not attached.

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
| _Kim Sooyeon · tool_ | _App: tabs, Home, trip, report and me tabs, intro, help, wheels, alarm-time sheet, nickname, learning reset, contact, Sunday reminder_ | `4ae1b27`, `47ee685`, `d296ce4` |
| _Park Junha · tool_ | _Server: BE-A2, A3, H3, H4, H4b, H9, R1, RESET (each with a review round) and route history_ | `back-iter4` (`285495d` … `86a1293`) |

**Not handed to AI:** which HE themes go first and the frontend/backend split (the PM), the team
decisions listed on the Figma overview board (stored on the account vs the device, no direct-input
mode for the wheel, the add sheet for every new event), Render deploys and the UAT sessions. A push
to `main` is done only when the PM asks for it (the final merge of 11-19). Deleting test accounts from
the shared database was asked on 11-18 and refused by Claude Code's permission check; the PM got a
list-first snippet to run in the Render shell instead. In Figma, the existing 80 frames were not to be touched (prompt log 2); the AI
checked their positions and sizes afterwards. AI-written code is marked by
`Partly AI-generated (Claude)` comments: 639 in `APP` and `backend` at `5dc51ef`, 977 at
`a52d9b2`. `4ae1b27` (own event types) carries Claude as its git author.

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

_Kim Sooyeon's and Park Junha's prompts: to be added (prompt log 5 onwards)._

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

## 5. Prompt Revisions

- **The bug fixes** (Kim Jinho; prompt log 3). "버그들은 일단 다 개선해줘" was enough because the AI had
  already listed three confirmed bugs (K1–K3) with their causes; it then hunted for the same kinds
  of bug first and fixed only the confirmed ones, test first. The prompt was not revised, but the
  scope it produced (90 files, +7,687 lines) was larger than one review could hold, and it overlapped
  with the app owner's work on `main` (section 6). Next time: name the scope and the branch owner.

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
- _Kim Sooyeon, Park Junha: to be added._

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
