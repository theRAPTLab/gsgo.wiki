zIndex is a little complicated currently.



## GEMSCRIPT

`zIndex` is a built-in agent property.

```prop zIndex setTo 5```

NOTE that zIndex may not take effect immediately. The sort order of sprites is not necessarily updated when `zIndex` is set.  The sort order is only updated with a PIXI `UpdateTransform()` call, which generally happens when positions are changed



## Default zIndex Values

| zIndex | Objects                                                      |
| ------ | ------------------------------------------------------------ |
| -1000  | Simulation **Background**                                    |
| -100   | **Input controlled agents** (e.g. CharControl agents) -- these are placed in back so that they do not overlap NPC agents that need to be clickable/selectable on Main |
| 0      | **Default** zIndex                                           |
| 200    | **NPC  agents** -- NPCs are automatically created at 200.  You can override the zIndex with a GEMSCRIPT call. |