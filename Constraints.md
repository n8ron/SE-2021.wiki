This page describes all of the constraints on the schedule

* `ru.hse.plameet.core.constraints.EventsRequiredConstraint`

  Constraint for marking mandatory events

  Constructor signature: `EventsRequiredConstraint(events: Collection<Event>)`

* `ru.hse.plameet.core.constraints.TimeSlotsConstraint`

  Constraint marking that each event must be places in one of time slots and only one event per slot

  Constructor signatures: 

  * `TimeSlotsConstraint(slots: List<TimeRange>)`

  * `TimeSlotsConstraint(slots: List<TimeStamp>, duration: Duration`

* `ru.hse.plameet.core.constraints.UserAvailabilityConstraint`

  Constraint marks that user can participate in events only in provided time ranges

  Constructor signature: `UserAvailabilityConstraint(av: Map<User, List<TimeRange>>)` 

* `ru.hse.plameet.core.constraints.UserPreferConstraints`

  Constraint marking time during which user prefer to be free. Penalty is the sum of all dissatisfied ranges.

  Constructor signature: `UserPreferConstraints(av: Map<User, List<Pair<TimeRange, Double>>>)` 