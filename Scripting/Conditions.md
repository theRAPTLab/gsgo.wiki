# Conditions

## `touchesCenterOf` condition

Like `touches` except that we test for the intersection of the physics body bounds of agent A against the center of agent B.  We use a 5 x 5 box around the center of B as the test to deal with jitter.

#### Syntax
`when <blueprintA> touchesCenterOf <blueprintB> [[ ... ]]`


## `isCenteredOn` condition

Like `touches` except that we test whether the distance between the centers of the physics bodies are within a distance of 5.  We probably need to adjust this based on jitter.

This works better for sprites (such as bees) that have a rather large bounding box.

#### Syntax
`when <blueprintA> isCenteredOn <blueprintB> [[ ... ]]`



## `firstTouches` condition
See [Conditions](Scripting/Conditions#firsttouches-condition)

## `lastTouches` condition
See [Conditions](Scripting/Conditions#lasttouches-condition)
