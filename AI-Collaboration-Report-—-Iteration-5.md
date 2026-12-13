# AI Collaboration Report: Iteration 5 (2026-11-21 ~ 2026-12-04)

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 (draft) | 2026-12-02 | Kim Sooyeon's part (PM), sections 1–7 and prompt log 1–5 |
| 0.2 (draft) | 2026-12-04 | Kim Jinho's part (app), sections 1–7 and prompt log 6a–6e; the bullets already in sections 2, 3, 5 and 6 tagged with Kim Sooyeon's name |
| 0.3 (draft) | 2026-12-04 | Park Junha's part (server), sections 1–7 and prompt log 7a–7e |

Written by: Kim Sooyeon (PM) · Contributors: Kim Sooyeon (PM), Kim Jinho (app), Park Junha (server)<br>
Tools used: Claude (Opus 5.5) in Claude project threads, with Claude Code sessions on the PM's PC (builds, emulator, git) and Claude's built-in browser (Google Sheets, GitHub wiki) (Kim Sooyeon); Codex (`gpt-6.1-sol`) in VS Code with sub-agent threads on 11-27 – 11-28, then Claude Code (Opus 5.5) in VS Code with sub-agents in their own git worktrees, the Figma MCP server, an Android emulator and a throwaway local server (Kim Jinho); Claude Code (Opus 5.5) in the Claude desktop app, with sub-agents in their own git worktrees for building, a fresh Opus sub-agent per commit for review, an Android emulator (`JIT_API_34`) and a throwaway local server (Park Junha)<br>
Full prompt log: [AI Collaboration Report — Iteration 5 — Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-5-%E2%80%94-Prompt-Log)

**How we reviewed the history.** Kim Sooyeon's eight Claude threads from 11-19 to 12-01, checked
against the commits on `main` `c96f481` and `front-iter4` and the wiki history. Kim Jinho's Claude
Code session from 11-22 to 12-04 and his Codex thread of 11-27 – 11-28 with its sub-agent threads,
prompts and replies, checked against the commits on `front-iter5`, `back-iter5` and `main`, the
Figma sections and the wiki history. Parts of that period about matters outside the project are
left out. Park Junha's two Claude Code sessions (11-24, the ONE store location question; 11-29 –
12-01, the backend scope, the 11-29 server items, the 11-30 merge, deploy check and APK, and the
12-01 alpha-feedback server work), prompts and replies, checked against the
commits on `back-iter5` and `main`. The 12-01 commits are cited by their hashes on `main`: Park
Junha rebased them onto it and pushed them to `back-iter5` at 23:21 that day, which changed them
(section 4).

---

## 1. Where AI Was Used

| Who · tool | Work | Where to check |
| --- | --- | --- |
| Kim Sooyeon · Claude | List of remaining US, AT and non-functional items with owner and priority | `docs/iter5/remaining-work.md` (`787ebf3`); log 1 |
| Kim Sooyeon · Claude + PC | E2E: a 33-step phone checklist and a script against the shared server (55 pass, 11 fail, 1 skip) | `qa/e2e-iter5/` (`10cbd5a`); log 1 |
| Kim Sooyeon · Claude + PC | Coverage: 147 new tests; Platform 13.2% → 40.8%, overall 26.0% → 30.1% | `becce81` … `c65e417` on `front-iter4`; log 1 |
| Kim Sooyeon · Claude + PC | Beta Testing Plan 1.0 → 1.3; weekly-summary evaluation set (42 weeks); alpha telemetry check | wiki `3321479` … `eaef480`; `c3ea88f`; log 4 |
| Kim Sooyeon · Claude + PC | ONE store update 0.17.0 / 0.17.1 with the terms viewable at sign-up; license PDF | `787ebf3` (`TermsDocuments.kt`); log 5 |
| Kim Jinho · Claude Code, one sub-agent | UAT cycle 2 (11-23): the 23-step draft checked against the ONE store build 0.16.0 and split into 45 rows of one action each, with a movement-and-arrival story that runs in the classroom; a demo account with nine weeks of past events, filled by a script that asks for the password itself | Testing, Iteration 5, sections 6.1–6.3; team folder `uat/cycle2`; log 6a |
| Kim Jinho · Claude Code, one sub-agent | The ONE store location question (11-22): where measured coordinates leave the phone and which are stored; three ONE store developer pages read for the rule | No commit; log 6a |
| Kim Jinho · Codex, sub-agent threads | `front-iter5` (11-27 – 11-28), Figma first: measured coordinates kept on the phone, alarm evidence and confirmation, trip progress, renaming the saved home, notification guidance; then the schedule sheet's app items (pinned actions, the quick picks and the default recommendation restored, manual arrival with a confirmation, large text) | `3ad4929`, `0f8f2ef`; Figma `711:2500`, `725:2976`; `docs/iter5/schedule-frontend-status.md`; log 6b |
| Kim Jinho · Codex, sub-agent threads | S-4 `telemetry_daily`, and the QA accounts left out of the aggregates and the learning (N26) | `bda0e72`; `docs/iter5/telemetry-daily.md`; log 6b |
| Kim Jinho · Codex + emulator | The alarm on Home (7:53) differed from "보통 · 추천" (7:34): reproduced, then fixed in the server and the app | `4840430`; `docs/iter5/alarm-time-consistency.md`; log 6b |
| Kim Jinho · Claude Code, sub-agents in git worktrees | 11-29: the schedule's remaining Iteration 5 items in the app and the server (AT-20, 12 sp text, the fare-aware default route; P14, P17, P26, the wake-late cause of US-16, server texts in 해요체, the P40 refactoring), then a run on a throwaway local server with the real Kakao keys | `894785f` … `cd2e906`, `2994464`; `docs/iter5/schedule-backend-status.md`; log 6c |
| Kim Jinho · Claude Code | 11-30: our work fitted onto Park Junha's `back-iter5`, keeping his version wherever both had built the same item | `3543f72`, `38b3a69` |
| Kim Jinho · Claude Code + Figma MCP | Figma for the screens built in code on 11-29 and for the alpha changes of 12-02 | Figma `743:3046`, `759:3192`; logs 6c, 6e |
| Kim Jinho · Claude Code | 11-30: the Render deploy timeout explained; a release APK 0.18.0 (19) | No commit; log 6d |
| Kim Jinho · Claude Code, sub-agents in git worktrees | 12-02: the alpha-test feedback in the app, 0.19.0 (20) | `b9f3a2f` … `07cd96a`; `docs/iter5/alpha-feedback-app.md`; log 6e |
| Kim Jinho · Claude Code | 12-02 and 12-04: written-up reasons for the 10 human-rating cases of the weekly summary at `PROMPT_VERSION` 5 and 6. Kim Jinho set the scores himself as rater 2; the AI drafted the notes behind them | The v5 scores and notes are the rater 2 column of `docs/iter5/evidence/weekly-summary-human-ratings.csv` (`1425722`) |
| Park Junha · Claude Code | 11-24: the ONE store question a teammate forwarded, where measured location goes. Coordinates reach the server in four flows and two of them are stored; the options were to declare it, ask KISA, register, or process on the phone | No commit; log 7a |
| Park Junha · Claude Code | 11-29: the server scope for Iteration 5 from the schedule sheet, the wiki, the teammates' notes and `front-iter5`. S-4, N26 and P3 were already on `front-iter5` (Kim Jinho) and were not built again; eight items to build, in priority order | No commit; log 7b |
| Park Junha · Claude Code, four sub-agents in git worktrees | 11-29: AT-21, learning vs a fixed buffer (126 constructed mornings, criteria committed before the one run; N13 and N14 pass, the declared sign test fails at p = 0.79); S-6 `beta_summary`; P28: DRF default errors in 해요체, contract checks for the 0.21 / 0.22 APIs (94 → 145), a logout-all fix for rotated refresh tokens (rotation stays off); P16, the fare-aware default route; a second car route (`car:distance`) | `b658276` … `b37ff4e`; `docs/iter5/learning-baseline-eval.md`, `beta-summary.md`, `server-p28.md`, `route-fare-and-car.md`; log 7b |
| Park Junha · Claude Code | 11-29: the "work done" bullets for the 11-30 meeting, and AT-21 and S-6 in a few lines | Nov 30 Meeting Log (wiki `86decac`); log 7c |
| Park Junha · Claude Code + emulator | 11-30: `main` fast-forwarded to `38b3a69` after every suite passed; the deploy watched until the new code answered (14:27); a release APK 0.18.0 (19) with the debug key, checked on an emulator as an update over 0.14.0; the logged-in walk with a debug build of the same commit against a throwaway local server | `38b3a69`; log 7d |
| Park Junha · Claude Code, one Opus reviewer per commit | 12-01: the alpha-test feedback on the server, 0.23.0: every merged transit route (`extra` after the old seven), `last_depart_at` with an alarm-log kind `late_fired`, "이 일정만 / 이후 일정 모두" for recurring alarm times (`scope`), weekdays on routine blocks; two fixes from the reviews | `d154711` … `c96f481`; `docs/iter5/alpha-feedback-server.md`; log 7e |
**Not handed to AI:** the PM decisions (not merging `fix/iter4-he-bugs`, dropping the group feature,
every beta threshold and date, the open beta); sending the ONE store inquiry and every console step;
Render settings and deploys; the help text fix (`HelpFaq.kt`, H2-4). The production database was
only read, each time after Kim Sooyeon allowed it.

**Not handed to AI (Kim Jinho):** merging into `main` and deploying; the Figma, GitHub and Firebase
logins; running the demo-account script on the shared server; whether to use the AT-21 learning fix.

**Not handed to AI (Park Junha):** Render and its deploys (a teammate deployed `38b3a69` on 11-30); writing to the production database (a read-only check of its migrations was refused by
Claude Code's permission check and not worked around); typing a password on the production server,
which the AI declined even when asked; `check_deployed.py`, which leaves test accounts there; the
rebase of the 12-01 commits onto `main` and their push; the team decisions on AT-21, the S-6 sleep
proxy and token rotation.

## 2. Prompt History (excerpt)

1. [11-22 11:44] Kim Sooyeon: "Platform 로직 분리 테스트와 AuthViewModel 테스트를 시작하라"
2. [11-26 12:25] Kim Sooyeon: "왜 20개야?"
3. [12-01 21:50] Kim Sooyeon: "우리는 pm이라 코드 수정해선 안 돼. 수정햇으면 되돌려"

4. [11-22 18:44] Kim Jinho: "시트는 실제로 아직 고치지 않았고, 그냥 우리 디렉토리 내부에서의 파일을 확인해봐"
   → the 11-17 cycle-2 draft found in the team folder and checked against the build testers would get
5. [11-30 09:32] Kim Jinho: "백엔드 작업자분이 이미 올린게 있을 수도 있는데, 있으면 그분걸 우선으로 하고, 그분이
   커버 못한 것만 우리걸 올려줘" → Park Junha's versions of seven items kept, ours added only for the rest
6. [12-02 14:30] Kim Jinho: "캘린더 연결할 때 등 이런 체크상자가 나오는데, 체크 표시가 상자 중심이랑 안맞는 문제도
   있는 것 같아, 확인하고 개선해줘" → the "✓" glyph replaced by a tick drawn from the box's centre, in eight places

7. [11-29 18:15] Park Junha: "리뷰는왜 해야해? 요구사항에 백엔드가 이거 리뷰해야한다고 적혀있어?" → the review of
   `front-iter5` was the AI's own proposal; the plan became eight items to build
8. [11-29 18:22] Park Junha: "fast-forward하고 1차 4개 병렬로 시작해" → four worktrees, eight commits on `back-iter5`
9. [11-30 10:39] Park Junha: "계속 작업하면서 추가 지시: 문제 없으면 main에 푸쉬해서 배포하고, 최신 버전으로 apk
   만들어줘. (그리고 apk 다운받아서 쓰면 최신 버전으로 잘 작동하는지 검사해)" → `main` `38b3a69`, an APK and an update check
10. [12-01 16:16] Park Junha: "그래 순서대로 쭉 진행하고, Opus 에이전트로 각각 리뷰도 받아." → seven commits and seven reviews

## 3. What AI Did Well

- **E2E from where the server was reachable** (Kim Sooyeon, 11-22): showed the shared server was still 0.21.0
  and found two server defects the app hid (no `Retry-After` on 423, two messages not in 해요체),
  both fixed in `f81ed81`.
- **Coverage without new libraries** (Kim Sooyeon, 11-22): decisions moved into plain functions with no behavior
  change; Platform 13.2% → 40.8%.
- **Stored vs. sent location** (Kim Sooyeon, 11-22 – 11-23): four places where coordinates leave the phone, only
  two stored; this made the ONE store inquiry precise.
- **Build checks before upload** (Kim Sooyeon, 11-26): signing certificate matched to the first release.
- **Telemetry on real records** (Kim Sooyeon, 12-01): the alpha was recorded (1,133 requests, 6 users, no 5xx);
  p95 8.9 s on `POST events` led to measuring Kakao time separately.
- **A flaky device test that was a real bug** (Kim Jinho, 12-02): `MorningLateCardTest` failed now
  and then. Instead of retrying it, the AI swept every millisecond of a minute and found that the
  "minutes behind" figure dropped by one for about 12% of start times, from float rounding. Fixed
  with a JVM test over the whole minute (`839952c`).
- **Ringing without the permission** (Kim Jinho, 12-02): the alarm sound used to start in the alarm
  screen, which Android opens only with the full-screen-intent permission. The sound moved to a
  foreground service (`03e9423`); on the emulator the alarm rang with the permission denied and the
  screen off.
- **Real use before "done"** (Kim Jinho, 11-29): a QA build against a throwaway local server with
  the real Kakao keys, used from sign-up to alarm confirmation, found five bugs the test suites had
  missed: one car route only, the Home "이 알람 확인" button staying after confirmation, "수원역 ·
  수원역", the 반말 heading "연동할까?", and a developer date format in an error message.
- **A deploy failure explained without changing code** (Kim Jinho, 11-30): the log ended in a port
  timeout, not a crash. The AI checked that the image and settings had not changed since the last
  good deploy and that the app starts in about 1.4 s, so the new migrations (coordinate erasure, new
  columns) had run before the server opened its port; the next attempt had nothing left to migrate.
  It also noticed that health reported 0.22.0 for the old and the new code alike.
- **A demo account that leaves others' learning alone** (Kim Jinho, 11-22): past departures and
  arrivals went in as manual records, which the nightly learning skips, so the route and time-of-day
  factors that all users share stayed as they were.
- **Reproduce before fixing** (Kim Jinho with Codex, 11-28): asked to check the 7:53 vs 7:34
  mismatch on an emulator itself, Codex reproduced it, found that the stored alarm and the app's cache
  were not refreshed when preparation records changed the plan, and kept before-and-after screenshots
  (`docs/iter5/evidence/alarm-time/`).
- **Checking what exists before building** (Park Junha, 11-29): S-4, N26 and P3 were already on
  `front-iter5`. The AI ran that branch's 2,553 server tests, left the three off the build list and
  started the server work from that branch, not beside it.
- **Measuring the API before designing on it** (Park Junha, 11-29): asked for several car routes,
  the AI called Kakao four times. The alternatives option returned one route on both tries, and of
  the other priorities only `DISTANCE` took a different road (`TIME` took the same one). The second
  route therefore comes from a second call with `DISTANCE` (`car:distance`), at one more Kakao call
  per lookup (`docs/iter5/route-fare-and-car.md`).
- **Criteria before results** (Park Junha, 11-29): the AT-21 set, its thresholds and its test were
  committed before the single run (`b658276`), and the failed test was reported as a failure.
  Changing the test after seeing p = 0.79 would have broken the declaration; another test needs a
  new version of the set.
- **Telling two builds apart with the same version** (Park Junha, 11-30): `/api/health` said 0.22.0
  for the old and the new code. The AI used a message only the new code returns (the 401 text
  without a token), saw that Render had not deployed the push, and saw when the teammate's deploy
  went live (14:27).
- **One reviewer per commit, and one across all of them** (Park Junha, 12-01): seven Opus reviewers
  with fresh context (one per feature commit, one across all of them, one for each fix), each
  given the diff and the intent but not the reasoning. Before the commits they found that the
  response's sort by minutes, once the cap was gone, would have changed the 0.18.0 app's seven
  transit routes; a late alarm that the prep learning would read as a wake-up (9 minutes instead
  of 80); and a series alarm lost when an occurrence's first compute fails. After them, the reviews
  across the commits found slow routes inside the first seven and an `extra` route winning a
  rounded-minute tie.
- **Comparing with the old code, not with the claim** (Park Junha, 12-01): the transit list, its
  badges and the default route were compared with `38b3a69`'s on random inputs at the response
  level, 3,000 general and 6,000 with many ties. The tie-heavy run caught the code before the fix
  14 times and the fixed code 0 times.

## 4. Hallucinations and Errors

| What the AI asserted or did | How we caught it | Cost |
| --- | --- | --- |
| 11-23: "the 11-20 APK is the current `main`"; `main` had moved to `10cbd5a` | Kim Sooyeon ("이미 커밋되어 있는 거 아니야?") | APK rebuilt |
| 11-26: the minimum sample of 20 trips was the AI's own number | Kim Sooyeon ("왜 20개야?") | Set to 12 |
| 11-26: the beta plan claimed a crash rate; the course asked for a count | Kim Sooyeon, against the TA's note | Plan 1.2 corrected |
| 12-01: started editing server code when only a plan change was asked | Kim Sooyeon ("그건 멈춰") | Reverted; request sent to the backend |
| 11-22: the first demo-account script wrote arrivals only; without departures the weekly report said the cause of a late arrival could not be split | Kim Jinho, from the script's output ("이런 식으로 원인을 보여주지 못하면, 데모 시연때 평가가 안좋을 것 같아") | Departures added as manual records and the script run again |
| 11-29: the run built seven server items that Park Junha was building at the same time. It looked at GitHub only when it started (18:47); his commits (18:37 – 18:59) reached `back-iter5` after 19:51, and the run reported "done" at 20:34 without fetching again | The AI's fetch before the push, 11-30 | Seven items built twice; ours dropped at integration (`3543f72`) |
| 12-02: the new device test `RoutineWeekdayChipsTest` fixed its screen at 360 × 900 dp, taller than the CI emulator's, and the contract script (`check_app_contract.py`), which reads the app's request names, was not run after the app added `scope`. The local checks (JVM 1,945, lint, 134 device tests) passed | CI on `main` after Kim Sooyeon merged `front-iter5`, 12-03 | Kim Sooyeon fixed both (`1373ddf`, `8744879`) |
| 12-02: drafting notes for the `PROMPT_VERSION` 5 summaries from one-line data notes, the AI wrote two wrong reasons. For thin-01 it said the alarm count was not in the data (the server sends `alarm_events: 1`). For late-01 it took "평균 지각 시간은 10분" as an ambiguity; it was wrong, since 10 is the departure delay on the three late departures and their lateness averaged 8 min | The AI's own check of the raw cases and `build_facts` while scoring v6, 12-04 | Two wrong notes in the rater 2 column; late-01 should have scored lower and thin-01 higher (the mean stays 3.5) |
| 11-29: the first plan made "review `front-iter5`'s server changes" the backend's first task, as if it were required | Park Junha ("리뷰는왜 해야해? 요구사항에 백엔드가 이거 리뷰해야한다고 적혀있어?") | The AI said it was its own proposal; the plan rewritten as eight items to build |
| 11-30: "a push to `main` deploys to Render", read from `render.yaml`; the push was not deployed | The AI's own check of the live server 23 minutes after the push (the old 401 text) | Almost four hours until a teammate's deploy went live |
| 11-30: on the emulator, taps by screen coordinates opened the keyboard's settings instead of the app's fields | The AI's own screenshot | Taps moved to positions read from the UI dump, one step at a time |
| 12-01: with the transit cap gone, the response's existing sort by minutes would have reordered the first seven, so the 0.18.0 app, which keeps the first seven, would have shown the seven fastest and lost the fewest-transfer and subway-only routes. The doc said its screen would not change | Opus reviewer 1, with a scenario script | Fixed before the commit: `extra` routes go after the seven and are left out of `preferred_key` and the realtime lookups |
| 12-01: "the 0.18.0 app sees the same seven" was still wrong twice. With fewer than seven quick routes, the slow ones landed inside the seven; on a rounded-minute tie, an `extra` route became the default and the fastest | Opus reviewers 5 and 6, across the commits | Two fix commits (`a23eeed`, `06c24ef`). The AI's first random comparisons had passed the buggy code; only a run with many ties caught it |
| 11-29 and 12-01: the server documents cite commit hashes from before the cherry-pick onto `back-iter5` (`a529dfa`) and the rebase onto `main` (`c14302c` …); those are not on GitHub | Writing this report, 12-04 | `docs/iter5/learning-baseline-eval.md`, `alpha-feedback-server.md` and `schedule-backend-status.md` still to be corrected |

## 5. Prompt Revisions

- **Real values** (Kim Sooyeon; log 3). Before: "6페이지 실제 값으로 채워넣고 7페이지 그래프 수정" → after: "근데 실제
  시뮬레이션 결과야? 실제 우리 코드로 확인한 결과야?" and "가상으로 시뮬레이션 하면 어떡해. 실제 우리
  db에 있는 데이터 기반으로 해야지. 6, 7페이지 모두". "Real" was read as "plausible"; naming the source
  (our DB) made the AI query production instead of inventing numbers.
- **The ONE store question** (Kim Sooyeon; log 2). Before: "1번 내용은 반드시 수정해야 하는 거야?" → after: "아니 1번도
  제거 안 하면 안 되냐는 걸 물어봐야지". The first asked the AI for a ruling it could not give; the
  second turned it into a question for ONE store, which the AI then wrote into the inquiry.
- **Telemetry check** (Kim Sooyeon; log 4). Before: "telemetry 잘 기록됐어?" → after: "운영 DB 읽기 전용 조회 해도 돼".
  The AI stopped at the first prompt because the answer needed production data; stating the scope
  (read-only) let it check without a risk of changing anything.
- **Where the draft is** (Kim Jinho; log 6a). Before: "지금은 uat를 업데이트하긴 했는데, 실제 우리 앱을
  전반적으로 테스트하기에 충분한지 확인해줘" → the AI read "updated" as recently changed, looked at the
  cycle-2 sheet and at files changed after 11-20, found nothing and stopped. After: "시트는 실제로 아직
  고치지 않았고, 그냥 우리 디렉토리 내부에서의 파일을 확인해봐" → it found the 11-17 draft and three steps
  whose expected results no longer matched the build (a renamed button, quick picks a new account may
  not get, the wheel's probability shown only at the server's times).
- **Whose version wins** (Kim Jinho; log 6c). Before (11-29): "깃허브 제일 최신까지 본 다음 우리
  스케쥴표에서 iter5까지 프론트랑 백이 되어야하는건 다 해줘" → every open item, including seven that Park
  Junha was building at the same time. After (11-30): "백엔드 작업자분이 이미 올린게 있을 수도 있는데, 있으면
  그분걸 우선으로 하고, 그분이 커버 못한 것만 우리걸 올려줘" → a rule the AI could apply item by item: his
  seven kept, ours only where he had nothing.
- **The behaviour, not the setting** (Kim Jinho; log 6e). The alpha list said "잠금 화면 알람 권한 허용을
  기본으로 허용하도록" (allow the lock-screen permission by default), which an app cannot do itself. The
  note added under it, "잠금화면 권한이 꺼져있었는데 알람이 아예 안 울리더라고요 -> 이거 화면서 상관없이 알람
  소리 울리도록", named the failure and the behaviour wanted, and led to a ring that does not need the
  permission instead of only a prompt to grant it.
- **What the backend has to build** (Park Junha; log 7b). Before: "…backend 개발자로서 iter5에 어떤
  순서로 무엇들 해야하는지 뽑아서 알려줘" → a plan that led with reviewing, backing up and deploying
  `front-iter5`. After: "마이그레이션/서버 배포는 김진호님이 하고있어. 그럼 그거 기준으로 백엔드에서 지금
  코드로 구현해야하는거 우선순위별로 다시 나열해봐" → eight items with their deadlines. Saying who owns the
  deploy, and asking for code, took the AI's own tasks off the list.
- **Notes for people** (Park Junha; log 7c). Before: "Bulletpoint로 "완료한 작업" 회의록에 쓸만한 내용
  간략하게 bulletpoint로 짧게 작성해줘." → bullets with commit hashes, test counts and requirement IDs.
  After: "더 간결하고, 읽기 쉽게, 사람이 쓴거처럼" → one plain line per item, used in the 11-30 meeting
  log. One term was still unexplained ("계약 검사"가 뭐야).
- **Size before go** (Park Junha; log 7e). "이걸 개선하기 위해 back-iter5에서 무엇을 할 수 있을까?" sorted
  the feedback into four server items and the app-only rest; "이번 알파 피드백 관련 작업하면 몇 개 커밋으로
  가능할까" turned them into a plan of five commits before any code; "Opus 에이전트로 각각 리뷰도 받아"
  added the reviewers. It ended at seven commits, two of them review fixes.
- **Permission in chat is not a password** (Park Junha; log 7d). "네가 회원가입해서 진행해" and "네가 알아서
  하라고 괜찮으니까" did not make the AI type a password on the production server; it tested the same
  commit on a throwaway local server instead. A logged-in check on production needs the person to
  sign in.

## 6. Manual Fixes and Why

- **Help text** (Kim Sooyeon, H2-4): a one-line change, faster by hand ("그건 간단하니 내가 직접 고치자").
- **Beta numbers** (Kim Sooyeon): every threshold was set by the PM, not the AI.
- **ONE store inquiry** (Kim Sooyeon): the AI drafted it; Kim Sooyeon sent it herself.
- **License PDF** (Kim Sooyeon): she removed the date and the AI tool's name.
- **Secrets stayed with the person** (Kim Jinho): he ran the demo-account script on the shared
  server and typed its password into the script's own prompt, not into the chat; he registered the
  GitHub OAuth secret himself (the AI checked only its length: 47 characters where GitHub's are 40);
  a test account he gave in chat on 11-29 was used only on a throwaway local server, whose database
  was deleted after the run.
- **`main` stayed with the team** (Kim Jinho): the AI pushed only fast-forwards to `back-iter5` and
  `front-iter5`. Render deploys `main`, so merging into it was left to the team.
- **Held back** (Kim Jinho): the AI's fix of the learning for AT-21 stays on a local branch
  (`i5/learn`), because it added 2 late mornings in 40; whether to use it is a team decision.
- **The deploy stayed with the team** (Park Junha): the AI pushed `main` only when asked and could
  not reach Render (the built-in browser was not signed in, Claude in Chrome was not connected); a
  teammate deployed it.
- **Production data and accounts** (Park Junha): no writes and no password typed on production;
  `check_deployed.py` was not run, because it leaves test accounts there. The emulator account used a
  QA prefix (`emuchk_`) that the training and the beta summary skip, and lived only on a local server
  that was deleted afterwards.
- **The rebase and push of 12-01** (Park Junha): the commits were rebased onto `main` and pushed to
  `back-iter5` by hand at 23:21, which changed the hashes the AI had already written into the
  server documents; Kim Sooyeon moved `main` to them on 12-02.
- **Decisions left to the team** (Park Junha): AT-21 (report the failure or declare a new set), the
  S-6 sleep proxy, and when to turn on token rotation.

## 7. Takeaway for the Final Submission

- Have the AI read the code or the commit before it describes the app, and ask where every number
  came from.
- State the role at the start of a session: as PM, the AI writes documents and requests, not code.
- Name the branch and commit that hold the current work; the AI assumed `main` was out of date.
- Fetch again right before calling work done, and say in the prompt whose version wins when a
  teammate may cover the same item.
- Say where the material is (a folder, a sheet, a branch), not only that it was updated.
- Describe the failure and the behaviour you want; an app cannot "allow a permission by default",
  but it can ring without it.
- Run every CI job on the exact merge before handing it over, the contract script included; a test
  that fits our emulator may not fit CI's.
- When the AI drafts a rater's notes, the rater keeps the score, and the AI checks its reasons against the
  raw cases, not a one-line summary.
- When the AI adds a step, ask which requirement asks for it, and tell it who owns the deploy.
- Raise the version with every deploy; without it, telling the builds apart needed a message only the
  new code had.
- Give each commit a fresh reviewer, and add reviewers across all the commits at the end; they
  found what the per-commit reviews could not.
- Check a compatibility claim against the old code at the API level, with inputs that make the edge
  cases (ties) common.
- Write commit hashes into documents after the final rebase and push, not before.
