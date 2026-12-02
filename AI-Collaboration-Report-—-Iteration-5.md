# AI Collaboration Report: Iteration 5 (2026-11-21 ~ 2026-12-04)

| Version | Date | Changes |
| --- | --- | --- |
| 0.1 (draft) | 2026-12-02 | Kim Sooyeon's part (PM), sections 1–7 and prompt log 1–5 |

Written by: Kim Sooyeon (PM) · Contributors: Kim Sooyeon (PM), Kim Jinho (app), Park Junha (server); _the app and server parts are to be added_<br>
Tools used: Claude (Opus 5.5) in Claude project threads, with Claude Code sessions on the PM's PC (builds, emulator, git) and Claude's built-in browser (Google Sheets, GitHub wiki) (Kim Sooyeon); _others to be added_<br>
Full prompt log: [AI Collaboration Report — Iteration 5 — Prompt Log](https://github.com/snuhcs-course/swpp-2026-project-team-18/wiki/AI-Collaboration-Report-%E2%80%94-Iteration-5-%E2%80%94-Prompt-Log)

**How we reviewed the history.** Kim Sooyeon's eight Claude threads from 11-19 to 12-01, checked
against the commits on `main` `c96f481` and `front-iter4` and the wiki history.

---

## 1. Where AI Was Used

| Who · tool | Work | Where to check |
| --- | --- | --- |
| Kim Sooyeon · Claude | List of remaining US, AT and non-functional items with owner and priority | `docs/iter5/remaining-work.md` (`787ebf3`); log 1 |
| Kim Sooyeon · Claude + PC | E2E: a 33-step phone checklist and a script against the shared server (55 pass, 11 fail, 1 skip) | `qa/e2e-iter5/` (`10cbd5a`); log 1 |
| Kim Sooyeon · Claude + PC | Coverage: 147 new tests; Platform 13.2% → 40.8%, overall 26.0% → 30.1% | `becce81` … `c65e417` on `front-iter4`; log 1 |
| Kim Sooyeon · Claude + PC | Beta Testing Plan 1.0 → 1.3; weekly-summary evaluation set (42 weeks); alpha telemetry check | wiki `3321479` … `eaef480`; `c3ea88f`; log 4 |
| Kim Sooyeon · Claude + PC | ONE store update 0.17.0 / 0.17.1 with the terms viewable at sign-up; license PDF | `787ebf3` (`TermsDocuments.kt`); log 5 |

**Not handed to AI:** the PM decisions (not merging `fix/iter4-he-bugs`, dropping the group feature,
every beta threshold and date, the open beta); sending the ONE store inquiry and every console step;
Render settings and deploys; the help text fix (`HelpFaq.kt`, H2-4). The production database was
only read, each time after Kim Sooyeon allowed it.

## 2. Prompt History (excerpt)

1. [11-22 11:44] "Platform 로직 분리 테스트와 AuthViewModel 테스트를 시작하라"
2. [11-26 12:25] "왜 20개야?"
3. [12-01 21:50] "우리는 pm이라 코드 수정해선 안 돼. 수정햇으면 되돌려"

## 3. What AI Did Well

- **E2E from where the server was reachable** (11-22): showed the shared server was still 0.21.0
  and found two server defects the app hid (no `Retry-After` on 423, two messages not in 해요체),
  both fixed in `f81ed81`.
- **Coverage without new libraries** (11-22): decisions moved into plain functions with no behavior
  change; Platform 13.2% → 40.8%.
- **Stored vs. sent location** (11-22 – 11-23): four places where coordinates leave the phone, only
  two stored; this made the ONE store inquiry precise.
- **Build checks before upload** (11-26): signing certificate matched to the first release.
- **Telemetry on real records** (12-01): the alpha was recorded (1,133 requests, 6 users, no 5xx);
  p95 8.9 s on `POST events` led to measuring Kakao time separately.

## 4. Hallucinations and Errors

| What the AI asserted or did | How we caught it | Cost |
| --- | --- | --- |
| 11-23: "the 11-20 APK is the current `main`"; `main` had moved to `10cbd5a` | Kim Sooyeon ("이미 커밋되어 있는 거 아니야?") | APK rebuilt |
| 11-26: the minimum sample of 20 trips was the AI's own number | Kim Sooyeon ("왜 20개야?") | Set to 12 |
| 11-26: the beta plan claimed a crash rate; the course asked for a count | Kim Sooyeon, against the TA's note | Plan 1.2 corrected |
| 12-01: started editing server code when only a plan change was asked | Kim Sooyeon ("그건 멈춰") | Reverted; request sent to the backend |

## 5. Prompt Revisions

- **Real values** (log 3). Before: "6페이지 실제 값으로 채워넣고 7페이지 그래프 수정" → after: "근데 실제
  시뮬레이션 결과야? 실제 우리 코드로 확인한 결과야?" and "가상으로 시뮬레이션 하면 어떡해. 실제 우리
  db에 있는 데이터 기반으로 해야지. 6, 7페이지 모두". "Real" was read as "plausible"; naming the source
  (our DB) made the AI query production instead of inventing numbers.
- **The ONE store question** (log 2). Before: "1번 내용은 반드시 수정해야 하는 거야?" → after: "아니 1번도
  제거 안 하면 안 되냐는 걸 물어봐야지". The first asked the AI for a ruling it could not give; the
  second turned it into a question for ONE store, which the AI then wrote into the inquiry.
- **Telemetry check** (log 4). Before: "telemetry 잘 기록됐어?" → after: "운영 DB 읽기 전용 조회 해도 돼".
  The AI stopped at the first prompt because the answer needed production data; stating the scope
  (read-only) let it check without a risk of changing anything.

## 6. Manual Fixes and Why

- **Help text** (H2-4): a one-line change, faster by hand ("그건 간단하니 내가 직접 고치자").
- **Beta numbers**: every threshold was set by the PM, not the AI.
- **ONE store inquiry**: the AI drafted it; Kim Sooyeon sent it herself.
- **License PDF**: she removed the date and the AI tool's name.

## 7. Takeaway for the Final Submission

- Have the AI read the code or the commit before it describes the app, and ask where every number
  came from.
- State the role at the start of a session: as PM, the AI writes documents and requests, not code.
- Name the branch and commit that hold the current work; the AI assumed `main` was out of date.
