## Agenda: Mid iteration feedback

* Catchup on development progress

* Feedback on implementation capabilities
  * Implementation of incline degree marked infeasible as it is not provided by the primary API server that our app intends to use.
  * Path by walk or bicycle will only show fastest path(no alternative paths), parallel to the primary API server that our app intends to use.
  * Made adjustments to the address search engine. 

* Discussion on implementation features
  * Decision on which alarms will ring - if an event prior to the primary event(the event due to ring), originally both events will ring. We've decided to change this such that only the newly added event(prior to the primary event) rings the alarm.
  * Need to add the SNS login feature.