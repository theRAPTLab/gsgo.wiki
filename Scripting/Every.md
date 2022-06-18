(See #74)

# every

`every` will run a code block every n seconds.

It should be placed in a continuous update loop, e.g. in `# PROGRAM UPDATE`. (It will not run in a `# PROGRAM EVENT` block.)

IMPORTANT: **DO NOT USE THIS in a 'when'** BLOCK! It will not do what you expect! The prog code will run for EVERY agent of that blueprint type regardless of whether they match the when condition.

For example:

```
# PROGRAM UPDATE
every 1 [[
  prop agent.energyLevel sub 1
]]
```

This is the equivalent of:

```
# PROGRAM EVENT
onEvent Tick [[
  prop agent.energyLevel sub 1
]]
```

You can specify any number of seconds, or even use floating point seconds. e.g. this will run every half second, or twice a second:

```
# PROGRAM UPDATE
every 0.5 [[
  prop agent.energyLevel sub 1
]]
```

It can not fire more frequently than the sim update loop cycle (33ms)