Here is an example of how we find the optimal schedule for several events

We will consider one hour as the unit of time.

Let's first create a user

```
val user = User(0)
```

Let's say we are free on Monday from 3 to 5 p.m. We also have a lecture on Monday from 9 to 12, which we can skip.

Mark it by creating two slots for the event, from 9 to 12 and from 5 to 7 p.m.

```
val slots = TimeSlotsConstraint(
    listOf(
        TimeStamp(9).during(Duration(3)),
        TimeStamp(15).during(Duration(2))
    )
)
```

Since we do not want to skip the lecture, we will mark it with `UserPreferConstraints`

```
val prefer = UserPreferConstraints(
    mapOf(user to listOf(slots.sortedSlots[1] to 1.0))
)
```

We want to insert one 2-hour event into our schedule

```
var events = listOf(
    Event(0, Duration(2), listOf(user))
)
```

Let's see if we can do this with WeighedMatchingSolver

```
var schedule = WeighedMatchingSolver.solve(events, listOf(slots, prefer))
```

We can check that we were not returned null, so the solver has found a solution

We can check that we don't have any penalty with Constraint.calcPenalty()

```
prefer.calcPenalty(schedule) == 0.0
```

If we try to build in 2 events, we will have a penalty of 1.0

```
events = listOf(
    Event(0, Duration(2), listOf(user)),
    Event(1, Duration(2), listOf(user))
)
schedule = WeighedMatchingSolver.solve(events, listOf(slots, prefer))
prefer.calcPenalty(schedule) == 1.0
```

We can verify that we will not be able to fit 3 events into our schedule


```
events = listOf(
    Event(0, Duration(2), listOf(user)),
    Event(1, Duration(2), listOf(user)),
    Event(2, Duration(2), listOf(user))
)
schedule = WeighedMatchingSolver.solve(events, listOf(slots, prefer))
schedule == null
```

Before using the solver, be sure to check what conditions it can fulfill