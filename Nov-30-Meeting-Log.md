## Agenda: In-class alpha test feedback; work done by frontend and backend

* Alpha test feedback (4 testers, 11-30)
  * Important
    * Show as many transit options as possible, in both the backend and the frontend: everything the route API can return.
    * When the alarm time of a repeating event is changed, ask whether to change only this one or all of its alarms.
    * Allow the lock-screen (full-screen) alarm permission by default.
    * Alarm edit screen: drop the two buttons at the bottom and keep four buttons, including 일정 수정 (edit event).
    * Without the buffer, counting travel time only: if leaving now would still be late, ring the alarm again.
    * ~~Does it link with the phone's built-in alarm app?~~
      * At most, send our alarm to it.
  * Minor
    * Morning routine: choosing which weekdays an item applies to would let it be counted automatically, which is more convenient.
    * The large time on the ringing alarm screen should be the time the alarm rings.
    * The calendar-link check mark looks broken (UI fix).
    * The UI has become wider overall.
      * In "왜 오전 XX인가요?" the box size and position shift when the text gets longer → fix them.
    * ~~Choosing an alarm sound~~
    * Privacy policy: Sooyeon Kim / student / College of Liberal Studies

* Frontend: work done
  * Designed the screens in [Figma](https://www.figma.com/design/FoiB0Q7bTIjUsjhiQLefJQ?node-id=711-2500) first, then implemented them in `SWPP-PJ-front-iter5` → `front-iter5`.
  * Removed sending observation coordinates and route requests during a trip, and made sure no GPS coordinates are passed to search and the map.
  * Split the main ViewModels and improved wording and accessibility.
  * 1,743 JVM tests and 24 emulator tests pass. Coverage: ViewModel 32.8%, Platform 43.1%.
  * S-4 `telemetry_daily`: daily counts in KST, filters by version and user, CSV, counts per feature, p50 and p95, server error rate.
  * QA accounts left out of counts and learning, and personal data kept out of the output.
  * Version recorded on the existing APIs; older records are `unknown`.
  * 2,500 backend pytest tests pass.
  * [Pushed to `front-iter5`](https://github.com/snuhcs-course/swpp-2026-project-team-18/tree/front-iter5).
  * [How to run telemetry_daily](https://app.notion.com/p/telemetry_daily-4265fb23589080c88befdde87764241a?pvs=21)

* Backend: work done
  * AT-21: built and ran an experiment set comparing learning with a fixed buffer.
    * Prep and travel time errors meet their targets (N13, N14).
    * Spare time dropped by 31%, but the statistical test declared in advance did not pass.
    * [Results](https://app.notion.com/p/4275fb235890803b95c8f8336df2b5d7?pvs=21)
  * S-6: the summary command to run after the beta is done (on-time rate, snoozes, missed alarms, prediction error).
    * Usage: after the beta, run the following in `backend` against the production database. It writes metrics per tester and week to a CSV; testers appear as T1, T2, … in the order given instead of their IDs.

      ```
      python manage.py beta_summary --from 2026-12-07 --to 2026-12-11 --users <beta tester server IDs, comma-separated> --csv beta-summary.csv
      ```
  * Server error messages rewritten in 해요체 (polite form).
  * Contract checks extended to the 0.21 and 0.22 APIs.
  * Fixed a token-rotation bug (rotation not turned on yet).
  * Route recommendation considers fare: a bus that is much more expensive for a few minutes' difference is no longer the default recommendation.
  * Added a "shortest distance" car route.
  * All of the above pushed to `back-iter5` (tests pass, not deployed yet).
