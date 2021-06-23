# Conditions


## Non-Physics

These do not rely on Physics.

#### `isCenteredOn` condition
#### `isCloseTo` condition

## Touches

These require Physics and Touches.

* center-to-center (c2c) -- The two agents' centers are within a short distance of each other (currently set to 5 to accommodate jitter).  This is generally used for predation when you want one agent on top of another before triggering an action.
* center-to-bounds (c2b) -- The first agent's center touches the physics body rectangle of the second agent.  This is typically used for "landing" on another larger object.  You can't use center-to-center because the larger objects' center might be far away.
* bounds-to-bounds (b2b) -- The physics body rectangle of both agents are touching each other.  This is typically used for collision tests.  It can be deceptive because physics bodies are typically larger than the sprite costume if there is extra transparent space in the sprite costume.

To use these, you need to:
  1. You have to register the type of touch you want to monitor.
  2. Use the corresponding condition test

Example:
```
        useFeature Physics
        useFeature Touches
        featCall Touch monitor Algae c2c

        when Fish centerTouchesCenter Algae [[ ... ]]
```

### Is Touching

This will continually fire if the two agents are currently touching.

* `centerTouchesCenter` condition -- monitor `c2c`
* `centerTouches` condition -- monitor `c2b`
* `touches` condition -- monitor `b2b`

### First Touches

This will fire once when the two agents first touch each other.  They were not touching in the last frame, and are now currently touching.

* `centerFirstTouchesCenter` condition -- monitor `c2c`
* `centerFirstTouches` condition -- monitor `c2b`
* `firstTouches` condition -- monitor `b2b`

### Last Touches

This will fire once when the two agents stop touching each other.  They were touching in the last frame and are not currently touching.

* `centerLastTouchesCenter` condition -- monitor `c2c`
* `centerLastTouches` condition -- monitor `c2b`
* `lastTouches` condition -- monitor `b2b`

---

## `touchesCenterOf` condition

Like `touches` except that we test for the intersection of the physics body bounds of agent A against the center of agent B.  We use a 5 x 5 box around the center of B as the test to deal with jitter.

#### Syntax
`when <blueprintA> touchesCenterOf <blueprintB> [[ ... ]]`

---

## `isCenteredOn` condition

Like `touches` except that we test whether the distance between the centers of the physics bodies are within a distance of 5.  We probably need to adjust this based on jitter.

This works better for sprites (such as bees) that have a rather large bounding box.

#### Syntax
`when <blueprintA> isCenteredOn <blueprintB> [[ ... ]]`

