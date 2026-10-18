## Agenda: Iteration 2 progress check: backend and frontend status, QA feedback, and sensor research

* Backend progress (박준하, `back-iter2`)
  * Done
    * Follow-up work after merging `front-iter2`.
    * Additional requests
      * BE-24: Arrival is recorded as soon as a GPS fix lands within 100 m of the destination, without the 2-minute wait.
      * BE-25: Adding an event manually clears that day's manual alarm on/off choices and re-applies the automatic first-alarm rule.
    * Existing TODOs
      * BE-7: Route candidates are grouped into car / public transport / walk / bicycle, and the fastest candidate is selected by default.
      * BE-12: The selected route shows a guide sentence with its origin, destination, distance and travel time.
      * BE-16: Alarm time, on-time probability and distribution can be looked up for each risk level. The choice is saved and the device alarm is updated.
      * BE-18: The destination can be set to the current home, and a change of home address is reflected in events.
    * Requested document items
      * R-1: The number of trips used for the travel-time correction is stored, and the app shows "이동 기록 N회로 보정" (corrected with N trips).
      * R-2: Same request as BE-16. The risk API and its screen are connected.
      * R-6: The server also validates preparation time (5–240 min) and rejects requests outside that range.
      * R-8: Sign-up is limited to 10 per hour per IP. Going over shows a Korean 429 error.
    * Documentation refreshed.
  * Remaining
    * Support more calendar sources (Android's built-in calendar app, Google Calendar, etc.).
    * Run `train_models` automatically every day at 03:00.
    * R-3: Check the learning criteria (G1/G2) and run travel-time learning automatically.
    * BE-8: Query four car candidates and remove duplicates.
    * BE-11: Provide routes that reflect the target arrival time and whether services are actually running.
    * BE-20: Recurring events: generate 7 days of occurrences, with alarms and exceptions per occurrence.
    * BE-14: Estimate the bike-lane ratio (optional).
    * BE-21: User-defined event types (low priority).
    * BE-22: Store bedtime and compute sleep duration (low priority).
    * R-5: Leave steps and kcal out of the alarm summary (optional).
    * R-7: Fix the error codes for an origin and destination that are too close (optional).
    * Deploy the latest code to the shared server and apply migrations.
    * Re-verify the live Kakao E2E flow on the shared server.
    * Verify alarms, GPS and power-saving conditions on a real device.
    * R-9: When running the deletion tool, make sure it runs code that includes the latest models (operations).

* Frontend progress (김진호, `front-iter2`)
  * Walking and bicycle show a single route, and tapping it opens the map screen.
  * Checked and updated the frontend for the backend changes.
  * Preparation time input page: replaced the "+5 min" style controls, which showed too much information, with a clock dial.
  * Changed the "travel variability appears after traveling the same route several times" message to match actual behavior: "이동 기록이 쌓이면 변동성이 생김" (variability appears as travel records accumulate).
  * Removed the "learning in progress" (학습 중) message.
  * Checked where learned values are available and display them.

* Report feature (LLM integration)
  * The report feature with an LLM-written weekly summary is implemented.

* QA (김수연)
  * Tested the app built from the coder's work, and ran the unit & integration tests directly.
  * Issues passed on for further fixes
    * Upcoming events (다가오는 일정)
      * Time of day is not taken into account: alarms that already passed earlier the same day stay on the list.
      * Loading is slow.
    * Route selection page
      * Change the default selection from the fastest candidate to the transport mode the user chose last time.
    * Alarm decision page
      * The alarm can't be changed after it is decided, which is inconvenient.
      * Changing the lateness risk does not work properly.
      * Is the "recalculate" (다시 계산) button needed at all?
    * The 10-minute safety buffer seems too long.

* Sensor research (김수연)
  * Wake-up: the step counter (`TYPE_STEP_COUNTER`) starts rising after dismissal, or the screen gets unlocked (`ACTION_USER_PRESENT`).
  * Preparation: microphone, ruled out as too heavy on privacy and battery.
  * Departure
    * The phone dropping off the home Wi-Fi network.
    * A switch from STILL to WALKING or IN_VEHICLE in the Activity Recognition Transition API.
  * Arrival: a switch from WALKING or IN_VEHICLE to STILL near the destination, or the Geofencing API.

* Follow-up research on departure and arrival detection (김진호; Iteration 2 P2, P3; target devices Galaxy S23/S24 base models)
  * Conclusion
    * GPS and geofences can only tell "arrived near the building". Detecting arrival at the classroom needs several signals stacked in stages.
    * Usable now without extra hardware: activity recognition, barometer and Wi-Fi.
    * Beacons, UWB and Wi-Fi RTT are excluded, because the campus has no infrastructure for them or the devices don't support them.
    * Which combination works best has to be judged against ground-truth data. P12 will collect "arrived at the classroom" ground truth and compare.
  * Problems with the rule in `TripGeofence.kt` at the time of the research (`front-iter2` `6c3caad`)
    * The rule: departure when 150 m out of home twice in a row or 80 m moved within 60 s; arrival when within 50 m of the destination twice in a row and staying 120 s or more; fixes with accuracy worse than 50 m are discarded; location is read every 30 s before departure and every 10 s while traveling.
    1. It watches the building, not the classroom. The destination is a single point on the building. The Android guide recommends a geofence radius of at least 100–150 m, and location error is usually 20–50 m even with Wi-Fi.
    2. Arrival is recorded at least 2 minutes late, because it takes the time the 120 s stay completes instead of the first entry. Learning (travel time) and reports (slack) use this value as is. (BE-24 has since changed arrival to 100 m with no stay.)
    3. It gets later indoors. Fixes inside buildings are often discarded, and in the worst case arrival is confirmed only at the tracking cutoff (1 hour after the event starts). How often this happens can be checked from the share of arrival observations with `dwell_seconds < 120`.
    4. There is no ground truth. The actual time of entering the classroom is not recorded, so the current error in minutes is unknown.
  * Candidates
    * Priority 1: activity recognition (Transition API) + step detection. Detects walking/still/vehicle transitions for both departure and arrival. Needs the `ACTIVITY_RECOGNITION` runtime permission.
    * Priority 1: barometer. Detects floor changes (about 0.3–0.4 hPa per floor) and elevator descent. No permission needed, and both S23 and S24 have one. Pressure also changes with the weather, so only the short-term change since entering the building is used, not the absolute value.
    * Priority 1: connected home Wi-Fi. The moment it disconnects marks departure. Needs the location permission and `ACCESS_WIFI_STATE`.
    * Priority 2: Wi-Fi scan fingerprint. Compares with the AP list of the same classroom from the last visit (from the 2nd visit on). Needs the precise location permission and is limited by scan throttling: 4 scans per 2 min in the foreground, 1 per 30 min in the background. Which limit applies during tracking (foreground service, screen off) needs a real-device check.
    * Priority 2: GNSS signal status. Weaker satellite signals suggest entering indoors. Uses the existing location permission.
    * Required: the user's "arrived" tap, as ground truth.
    * Excluded: light/proximity (useless in a pocket), Wi-Fi RTT (campus AP support unknown), BLE beacons (no infrastructure), UWB (not on the base models).
  * Recommended design
    * Departure
      * When home Wi-Fi disconnects, or "starts walking + pressure drops" is seen, take it as a departure candidate and confirm it with the current GPS rule.
      * Record the candidate time. It is closer to the time of leaving the front door, which makes preparation-time learning more accurate.
      * Cancel if the phone reconnects to home Wi-Fi before confirmation.
    * Arrival, in stages
      1. Building arrival: entering the 50 m building radius (current rule).
      2. Indoor entry: the GNSS signal weakens or many campus APs appear.
      3. Floor reached: pressure changes from the entry value (target floor taken from the room number).
      4. Classroom arrival (default): walking turns to still, then no steps for 1–2 minutes.
      5. Stronger confirmation: the Wi-Fi fingerprint matches, from the 2nd visit on.
    * If stage 4 is missed, estimate arrival as "building entry + that place's usual building-to-seat time (e.g., 3 min for Building 302)". This helps a lot even without new sensors.
    * Related work in the same direction: SensLoc (detects place entry and exit with Wi-Fi and turns on GPS only while moving) and PlaceWalker (detects arrival and departure times from changes in activity intensity).
  * Validation plan (P12)
    * Ground truth: tap "arrived" once on entering the classroom. For departure, tap at the front door during the first week only.
    * Keep only each method's candidate time and decision value. No coordinate traces are kept (N19).
    * Metrics: error against ground truth (median, 90th percentile), miss and false-detection rates, and battery per trip.
    * Sample: 3 team members traveling 1–2 times a day for 2 weeks, for 40–80 trips.
    * Caution: if the ground-truth tap is stored as a normal arrival (`arrive`), learning and reports take the earliest arrival without looking at which detector produced it, so it gets mixed with GPS values. Store it as a separate kind (e.g., `arrive_truth`) (`front-iter2` `docs/iter2/db-schema.md` §5-5).
  * Permissions, privacy and battery
    * New permissions: `ACTIVITY_RECOGNITION` and `ACCESS_WIFI_STATE` (`CHANGE_WIFI_STATE` for active scans). An onboarding explanation screen is needed.
    * Android treats Wi-Fi scans and SSIDs as location data. They must be added to the privacy policy and consent text. AP lists and pressure records are processed on the device only, and only the decision and its time go to the server (N19).
    * GPS is already read every 10 s, so the barometer and activity recognition add little battery cost. Wi-Fi scans run only inside the building radius.
  * Status
    * Done: arrival observations also store the radius entry time `entered_at` (Phase C). The existing arrival time and the learning and report calculations are unchanged.
  * Decisions for the team
    1. Arrival criterion: building arrival vs. seated in the classroom.
    2. Departure criterion: front door vs. complex entrance.
    3. When to add the permissions: Iteration 2 vs. Iteration 3.
    4. Ground-truth collection: where the "arrived" tap goes, how long to collect, and how to store it.
    5. Arrival-time correction: for now, only accumulate entry times (O1). After seeing the P12 results, switching to entry time (O2) or entry time + per-place seating time (O3) is recommended. Switching means past learned values and reports must be recalculated (`db-schema.md` §5-4).
  * Sources: Android documentation (Geofencing, Activity Recognition Transition API, Android 10 physical activity permission, Wi-Fi scanning, NetworkCallback, Wi-Fi RTT); barometer (FizziQ; Xia et al., Sensors 2015); GNSS smartphone positioning review; SensLoc (SenSys 2010); PlaceWalker (PMC 2015); device specs from GSMArena (S23, S24, S24 FE vs S24+). Source content was summarized to respect license limits.
