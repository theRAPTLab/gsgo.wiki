[[_toc_]]

# onEvent

The `onEvent` code block will run ONCE every time the event is fired.

`onEvent` calls should be placed under the `# PROGRAM EVENT` pragma.

There are currently four available events:
* `RoundInit` -- Fires when the "Prep Round" button is pushed
* `Costumes` -- Fires when the "Pick Character" button is pushed
* `Start` -- Fires when the Simulation "Start" button is pushed
* `RoundStop`-- Fires when the "Stop" round button is pushed


#### Syntax

```
# PROGRAM EVENT
onEvery <event> [[ <code> ]]
```

Where
* `<event>` is either `RoundInit`, `Costumes`, `Start`, or `RoundStop`
* `<code>` is a block of code to run whenever the event fires.


#### Example
```
onEvent RoundStop [[ 
  dbgOut 'Game Over!'
]]
```
