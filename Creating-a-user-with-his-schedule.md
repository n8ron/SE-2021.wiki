For describing users there is a class `ru.hse.plameet.core.User`. The constructor takes one parameter - the user id

The following classes describe the schedule of users
* `ru.hse.plameet.core.UserPreferConstraints`

  Constraint marking time during which user prefer to be free. Penalty is the sum of all dissatisfied ranges.

  Constructor signature: `UserPreferConstraints(av: Map<User, List<Pair<TimeRange, Double>>>)` 

  Description: for users, specify the penalty if the event will be at this time

* `ru.hse.plameet.core.UserAvailabilityConstraint`

  Constraint marks that user can participate in events only in provided time ranges

  Constructor signature: `UserAvailabilityConstraint(av: Map<User, List<TimeRange>>)` 

  Description: for users, specify the time intervals in which they are free
