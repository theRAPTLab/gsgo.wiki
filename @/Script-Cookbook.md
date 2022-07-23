See [Script Reference Index](/@/Script-Reference-Index) for full reference.

[[_TOC_]]

# Recipes

#### Set Costume
```
addFeature Costume
featCall agent.Costume setCostume 'square.json' <frame>
```

#### Set Size
Sets absolute size of agent in pixels
```
addFeature Physics
featCall agent.Physics setSize <width-in-pixels> <height-in-pixels>
```

#### Set Scale
Sets size of agent relative to base costume in ratio, where 1 = 100%, 0.5 = 50%, 1.5 = 150%, etc.  By default scale is 1 (100%).
```
addFeature Physics
featProp agent.Physics scale <ratio>
```