## Agenda: Iteration 3 check: training failure, TODO progress, heuristic evaluation and backend status

* Training failure
  * The latest daily training run failed ([run 40942112315](https://github.com/snuhcs-course/swpp-2026-project-team-18/actions/runs/40942112315)). It clears once `main` is deployed to Render, which applies the migrations.

* TODO progress since Iteration 2, checked against the code
  * Done: the safety buffer is learned from lateness (`9e49bae`). The report already falls back to a fixed sentence when the LLM fails.
  * Server only, not in the app yet: default route from past choices, editing after the alarm is set, manual arrival, prep time from an origin other than home, social sign-in, "not attended", revoking tokens on logout, and part of the travel learning.
  * Not done: arrival and trip state lost after a restart; past alarms staying on the upcoming list; cleaning up the alarm decision screen; email account features; the app logo; encrypted token storage; the map gesture bugs; the partial items (on-time probability, replanning while moving, report panels for sleep and snoozes, automatic calendar sync).

* Heuristic evaluation preparation
  * A dev mode for the demo: move the GPS and fast-forward time.
  * Check which workflows we must show still fail, and whether dummy data is needed to show the concept and the main flows.
  * Laptop, phone, APK and server ready by 11/3.
  * Heuristics to check the app against: dialogues without irrelevant information; error messages in plain language that suggest a fix; help and documentation; keeping users informed of what is going on; the user's own words and real-world conventions.

* Backend done (김수연)
  * Manual arrival, and editing after the alarm is set.
  * Recompute: adding, editing or deleting a routine block recomputes that user's upcoming events (the nearest 50); after the nightly training, every user's next 7 days are recomputed.
  * Default route from the mode chosen before.
  * Learning, applied after the nightly training without calling Kakao:
    * Prep: learned from GPS departure times. Mornings outside 0.25–4× of the user's prep time are left out. Block and onboarding estimates are the prior, shrunk by w = n/(n+3) over the latest 30 mornings.
    * Travel: (Kakao minutes + walking minutes × (walking speed − 1)) × time-of-day factor × route correction. Walking speed is per user (walking events only, 0.7–1.5); the time-of-day factor is shared (rush hour, day, evening rush, night × weekday and weekend, per mode); the route correction is shared (per route, mode and weekday, from 3 samples, with a global correction always there).
    * Buffer: adjusted from lateness history.
  * Failed or unfinished records: records and observations left in progress are closed periodically, and prep blocks logged after departure are left out.
  * Prep time counts even when the origin isn't home.
  * Transit routes that differ only by bus number are one card listing every bus.
  * Social sign-in: backend part done.
  * Suggest switching to a faster route while moving.

* Open questions
  * Should users be able to set more than one home?
  * Replan the route before departure?
