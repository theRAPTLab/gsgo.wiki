See !93 !89 !106.

---
[[_TOC_]]
---


# TLDR;

If you want to use `touches`, you need to use the Physics feature:

1. Define `Costume` and set the default sprite BEFORE using Physics
2. Use Physics on both the source and target blueprints you want to monitor.
2. Use Touches on the blueprint that will be running the touch test, and register the agents you want to monitor.  (You don't need to use Touches on the target blueprint).
3. Physics will automatically define the physics body bounds based on the Costume size.
4. If you want to change the size of the character, set size / scale via Physics so the system can maintain both the visual size and the physics body size.
5. Touches are processed based on the Physics body size.  So you can potentially have a physics body and sprite costume size that are independent of each other.
6. In general, don't use the following agent props directly:
   * `scale`
   * `scaleY`


  This is a simpler and more efficient version of Touches that adds support
  for different types of touches.

  * There are three types of touches:
    1. c2c -- Center to Center
    2. c2b -- Center to Bounds
    3. b2b -- Bounds to Bounds

  * These correspond to new conditions tests:
    1. c2c --> centerTouchesCenter
    2. c2b --> centerTouches
    3. b2b --> touches

  * Each condition test also has a 'firstTouches' and 'lastTouches' variant.

  * It hooks into SIM/AGENTS_UPDATE phase instead of using a rxjs interval timer
    REVIEW: We're using AGENTS_UPDATE so it doesn't run during PRERUN
            We might need a new phase or something that only runs when
            the simulation is running and NOT during PRERUN.
            It also needs to run BEFORE CONDITIONS_UPDATE, since the
            conditions tests rely on the calculations.
  * Most calculations are done during the update loop.
  * The touch information is saved into agent.
    --  agent.lastTouch -- touch info from the previous frame
    --  agent.isTouching -- touch info from the current frame
  * lastTouch/isTouching are dictionaries, keyed to the target id whose
    values are the frame number of the detected touch types. e.g.:

        agent.lastTouched[501] = {
          c2c: 1534920,
          c2b: undefined,
          b2b: undefined
        }

  * There no feature properties.  The data is stored in agent.
  * There are essentially no methods other than 'monitor'.  Use
    conditions tests.


# To Use

  The key steps:
  1. You have to register the type of touch you want to monitor.
  2. Use the corresponding condition test

  Example:
```
        useFeature Physics
        useFeature Touches
        featCall Touch monitor Algae b2b

        when Fish touches Algae [[ ... ]]
```


#### Dependencies:
* Physics Feature


#### Example

```
# PROGRAM DEFINE
useFeature Costume
featCall Costume setCostume 'fish.json' 0

useFeature Physics
useFeature Touches
featCall Touches monitorTouchesWith Algae

# PROGRAM UPDATE
when Fish touches Algae [[
  every 1 runAtStart [[
    prop Fish.energyLevel add 10
    prop Algae.energyLevel sub 10
    featCall Fish.Costume setGlow 0.5
  ]]
]]

```


---

# Principles

* touching physics body boundaries vs touching centers


# `firstTouches` condition
See [Conditions](Scripting/Conditions#firsttouches-condition)

# `lastTouches` condition
See [Conditions](Scripting/Conditions#lasttouches-condition)

---

## `colorHueDetectionThreshold` property
## `colorSaturationDetectionThreshold` property
## `colorValueDetectionThreshold` property

Sets the threshold for color detection.  Agent colors are detectable against a background color if the difference between the agent color and the background color is greater than the threshold value.

NOTE: This uses the Agent's Costume and the target Agent's background Agent `color` property.  It does NOT detect a sprite's color by sampling the spritesheet/image.

The default value is 0, which will match any value, so detection is always possible.

The detection uses difference `<=` threshold.  So if the difference is 0.2 and the threshold is set to 0.2, the difference does NOT exceed the threshold and the color is NOT detected.

These are all GVarNumbers, sop use the `setTo` and `value` methods to interact with them.

#### Syntax

`featProp Vision colorHueDetectionThreshold setTo <value>`

where `<value>` is a number from 0 to 1.


## `isCamouflaged` method

The `isCamouflaged` method returns true if the target agent can not be detected against the background color.

NOTE: You shouldn't need to use this method.  This is mostly a private method.

```mermaid
graph TD
    A[Agent:Predator] -->|vision| B[Agent:Moth]
    B --> |touches:bounds-in-bounds| C[Agent:Tree]
```

#### Syntax

`featCall Vision isCamouflaged <backgroundColor> <hueRange> <saturationRange> <valueRange>`

where

* `<backgroundColor>` is a number 
* `<hueRange>` is a number between 0 and 1
* `<saturationRange>` is a number between 0 and 1
* `<valueRange>` is a number between 0 and 1

If the difference between the agent color H/S/V and the backgroundColor H/S/V is within the H/S/V range, then the agent is considered camouflaged.

In general, this is used by Vision feature itself in `m_IsTargetColorVisible` to determine the visibility of a target agent.  While it can be used in an `ifExpr`, use it with careful consideration as it tests the current agent's color against the background color.  In most cases you'll be wanting to test some other target agent and against an arbitrary background color, which is set automatically via `m_IsTargetColorVisible`
