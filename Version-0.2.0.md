## Functionality

### New functionality
- Support for UserAvailabilityConstraint in MatchingSolver

### Renaming
- AllInConstraint renamed to EventsRequiredConstraint
- PreferConstraint renamed to UserPreferConstraints
- AvailabilityConstraint renamed to UserAvailabilityConstraint

### Improvement of work speed
- MatchingSolver performance improved by using RangeSet

### Fixed

- Remove intersecting of slots constraints because it's undefined