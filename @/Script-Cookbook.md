See [Script Reference Index](/@/Script-Reference-Index) for full reference.

Table of Contents

[[_TOC_]]

---

# Recipes

### Set Costume
* `.json` files are TexturePacker spritesheets that contain more than one image.  By default, frame 0 of the spritesheet will be displayed.  You can set the frame using `agent.Costume.currentFrame` property
* `.png` are simple single images.
```
addFeature Costume
featProp agent.Costume.costumeName setTo `square.json`

// DEPRECATED
// featCall agent.Costume setCostume 'square.json' <frame>
```

### Set Size
Sets absolute size of agent in pixels (world units).  Sets the largest side of the sprite to the <size> to retain the aspect ratio.  By default, costumes will appear at full size.  e.g. a png that is 900 x 400 will be huge when added.
```
featProp agent.Costume.size setTo 10

// DEPRECATED
// addFeature Physics
// featCall agent.Physics setSize <width-in-pixels> <height-in-pixels>
```

### Set Width / Height
Sets absolute width or height of agent in pixels.  This will override the `size` setting.  Use this to deform the image.
```
featProp agent.Costume.width setTo 10
featProp agent.Costume.height setTo 20
```

### Set Scale
Sets size of agent relative to base costume as a ratio, where 1 = 100%, 0.5 = 50%, 1.5 = 150%, etc.  By default scale is 1 (100%).  The scaling is applied on top of the `size` or `width/height` the costume has been set to.  For example, if `size=10`, and `scale=2`, then costume will be set to `10 x 2 = 20 pixels`
```
featProp agent.Costume.scale setTo 2

// Optionally, set a different Y scale (make it tall!)
featProp agent.Costume.scaleY setTo 4

// DEPRECATED
// addFeature Physics
// featProp agent.Physics scale <ratio>
```

### Set Movement
To set position
```
addFeature Movement
featCall agent.Movement queuePosition <x> <y>
```

To set movement type
* `wander` around.  <distance-in-pixels> determines how far the agent can move with each step, effectively setting the speed
  ```
  featCall agent.Movement setMovementType wander <distance-in-pixels>
  ```
* `static` -- stop moving
  ```
  featCall agent.Movement setMovementType static
  ```
* `goLocation` -- move to a specific spot.  `featProp agent.Movement.distance` determines how far the agent can move with each step, effectively setting the speed
  ```
  featProp agent.Movement targetX setTo <x>
  featProp agent.Movement targetY setTo <y>
  featCall agent.Movement setMovementType goLocation
  ```
* `jitter` -- wiggle around
  ```
  featCall agent.Movement jitter <min:-5> <max:5>
  ```
See also [Movement](Scripting/Movement)


### Set Touches
On the source (Moth) agent:
```
# BLUEPRINT Moth
addFeature Physics
addFeature Costume
addFeature Touches
featCall Moth.Touches monitor Tree b2b
when Moth touches Tree [[
  featCall Moth.Costume setGlow 0.5
]]
```

On the target (Tree) agent:
```
# BLUEPRINT Tree
addFeature Physics
addFeature Costume
```

### Set Character Text Label
Set custom text label:
```
# BLUEPRINT Moth
addFeature AgentWidgets
featProp Moth.AgentWidgets.text setTo 'Player Moth'
```
Bind text label to an agent property:
```
# BLUEPRINT Moth
addFeature AgentWidgets
addProp energyLevel number 0
featProp Moth.AgentWidgets.textProp setTo energyLevel
```

### Set Character Meter
Set meter value:
```
# BLUEPRINT Moth
addFeature AgentWidgets
featProp Moth.AgentWidgets.meter setTo 50
```
Bind meter value to an agent property
```
# BLUEPRINT Moth
addFeature AgentWidgets
addProp energyLevel number 0
featProp Moth.AgentWidgets.meterProp setTo energyLevel
```
