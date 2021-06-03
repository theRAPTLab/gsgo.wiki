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

See !93 and !89.

---

# Principles

* touching physics body boundaries vs touching centers


# `firstTouches` condition
See [Conditions](Scripting/Conditions#firsttouches-condition)

# `lastTouches` condition
See [Conditions](Scripting/Conditions#lasttouches-condition)