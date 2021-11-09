## Functionality

### New functionality
Added new constraints on events in the schedule 
- AvailabilityConstraint - checks that in the given schedule for all events all participants have this time free  
- AllInConstraint - checks that all these events are in the calendar
- PreferConstraint - for each time interval sets the penalty if the event takes place at that time and counts the total penalty in the schedule
- SlotsConstraint - checks that in the given time intervals there is not more than one event in the interval
- TimeTableConstraint - similar to the SlotsConstraint, but now intervals of fixed length

Added new solvers to find the optimal schedule

- Initial solver, MatchingSolver, supporting SlotsConstraint, AllInConstraint