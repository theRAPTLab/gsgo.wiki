# Vision Feature

Any agent that needs to see another agent needs to use the new Vision feature.  

IMPORTANT: Any agent that wants to be "seen" ALSO needs to add the Vision Feature.  e.g. if a Moth prey can be seen by a predator, both the Predator and the Moth need to use Vision.
```
useFeature Vision
```


Vision is implemented as a polygonal "cone" cast in front of the agent's current direction.  
* Direction is set by movement: it is the angle between the agent's last point and the current point.
* The width of the cone is hardcoded in the `agent.prop.Vision._viewAngle` property.  It's currently set to 90 degrees, 45 degrees to the left and right of the middle.
* The view distance is also hardcoded in `agent.prop.Vision_viewDistance`.  It's currently set to 250.
* The cone is not quite a triangle. We add an extra point to stretch out the center of the cone so that the view area is larger.  This is necessary because if you detect an agent on the edge of the cone, then turn towards the agent, turning will cause you to lose sight of the agent with a triangular vision area.

* Vision can be really difficult to debug, so we've hacked in a placeholder method that will draw the vision cone in front of the agent.  You can remove the vision cone by commenting out `feat-vision.ts:98`: `// agent.debug = visionPath;`

## `visionable` property

Sets a flag that makes an agent visible or invisible to a vision cone.  Use this for example to detect whether a moth can be seen by a predator and therefore targeted during SeekAgent.

Using the feature will automatically set `visionable` to true.  If the agent does not `useFeature Vision`, then they will not be detectable by other agent vision cones.


#### Syntax
`featProp Vision visionable setTo true`

Default: `true`

If an agent's `visionable` is false, then during the Vision feature m_update cycle, other agents will not be able to see the agent even if it is detectable within the vision cone.

## `monitor` method

#### Syntax
`featCall Vision monitor <blueprint>`
where `<blueprint>` is the name of another blueprint, e.g. `Moth`.

This will register the agent with the Vision feature.  During the AGENTS_UPDATE loop, the system will update the agent with information about which other agents it can see.  Use the `sees` and `doesNotSee` conditions to test for visibility.


## `setViewDistance` method

Sets the distance, in sim units, that the agent can look ahead.

#### Syntax
`featCall Vision setViewDistance <number>`

Default: `250`


## `setViewAngle` method

Sets the angle, in degrees, of the vision cone.

### Syntax
`featCall Vision setViewAngle <number>`

Default: `90`


## `sees` condition

True when the target bounds is within the vision cone of the source agent.

#### Syntax
`when <sourceBlueprint> sees <targetBlueprint> [[ ... ]]`
where `<sourceBlueprint>` is the name of agent doing the seeing (e.g. "Predator"), and `<targetBlueprint> is the target being seen, (e.g. "Moth").

This is a `when` condition test.  

#### Requirements

* `<sourceBlueprint>` must have the `Vision` feature
* `<targetBlueprint>` must also have the `Vision` feature
* `<targetBlueprint>` `visionable` property must be true


## `doesNotSee` condition

#### Syntax
`when <blueprintA> doesNotSee <blueprintB> [[ ... ]]`
where `<blueprint>` is the name of another blueprint, e.g. `Moth`.

This is a `when` condition test.  It requires that `<blueprintA>` have the `Vision` feature, otherwise `<blueprintB>` will never be seen.



## Simple Example

The Vision feature works similar to the Touches feature in that you need to first register a target blueprint to monitor, and then you can use various conditional statements.

```
# BLUEPRINT Predator
# PROGRAM DEFINE
useFeature Vision
featCall Vision monitor Moth
# PROGRAM UPDATE
when Predator sees Moth [[
  featCall Moth.Costume setGlow 0.1
]]
```