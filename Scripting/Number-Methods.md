# `addRnd` and `subRnd`
These are convenience methods for adding and subtracting random values to GVarNumbers.  This makes it a little easier to do quick calculations without resorting to fancy expressions and stack operations.

## Syntax
`addRnd` and `subRnd` can take 0, 1, or 2 values.

* 0 values -- returns a value between 0 and 1.  e.g. `prop energyLevel addRnd` would add a random number between 0 and 1 to energyLevel.
* 1 value -- returns a value between 0 and the value.  e.g. `prop energyLevel addRnd 10` would add a random number between 0 and 10 to energyLevel.
* 2 values -- returns a value between the first (minimum) and second (maximum) values.  e.g. `prop energyLevel addRnd -50 50` would add a number between -50 and 50 to energyLevel.

