## Agenda : Catchup on progress and discuss details on implementations.
---
* Decided on major roles to rotate round for each iteration
  * Figma UI Design + UI Implementation
  * Overall Engineering + QA
  * PM

* Review of current implementation
  * Review focus on Figma UI Designs + Implementation; Currently the APP is developed until registering each events. 
  * Throughout the process, the users can decide upon the category of event(eg. school lecture, exam, etc), and can also decide on origin and destination location. Kakao API is used for actual location data, as well as their maps and transportation information. 
  * When a user selects a currently-processing event, they can check on their current location on their pre-decided path and is also given a new route based on their current location.
  * Upon registration, users will be asked for their home location and their total morning routine preparation time. This will be stored as data and will be used as basis for computations.

* Discussion on details and guidelines on future app development
  * Fixed focus of APP as a wake-up alarm; APP will ring only for set first-event of the day, instead of all the events. This does not mean that the user can only register single events for unique days of the week. They can register multiple events, but the alarm will ring only for the first event. The user can decide to toggle on/off on events, and if the first event toggles off, then the subsequent follow-up event will be the basis event for alarm ring.
  * For readability and usage, decided to implement sub-tabs in route-selection page. Instead of a single page showing all the possible routes, sub-tabs will now allow user to select between car / public-transport / walk / bicycle, and only the routes respective to the selection will be displayed.




