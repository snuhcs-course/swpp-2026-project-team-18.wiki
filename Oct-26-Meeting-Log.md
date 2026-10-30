## Agenda: Iteration 3 planning: scope, open issues, and the training data check

* Scope for Iteration 3
  * Let users register more than one home, to cover days spent at another home (e.g., their parents').
  * Setting an origin other than home: on hold for now.
  * Keep improving the learning features.
  * Sensors: no new sensors are needed.
  * Server: Render's free plan may cut out. If needed, move to Google Cloud on its free credits.
  * Make an app logo.

* Issues from using the app
  * An alarm can't be edited once it is set, which is inconvenient. Make it editable.
    * Decide how the edit page is laid out.
  * When departure is detected automatically, the "출발" (departed) button should be disabled. It currently stays on screen.

* Manual arrival button (may be needed)
  * When arrival is detected automatically, the "도착" (arrived) button should be disabled.
  * It helps collect data. Consider removing it for the demo.
  * A user may never leave, or a GPS error may leave a trip open with no arrival. Close such open records with a daily scheduled job (DB cleanup).

* Follow-ups
  * The LLM summary is implemented (김진호). Test it and share feedback.
  * Training data doesn't seem to be accumulating: events and data are stored on the Render server, but the GitHub Actions job reports no new records. Find out why (박준하).
