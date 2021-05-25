---
# METHODS

## `createAgent`
The `createAgent` Population method will create a new agent from any Blueprint.

#### Syntax
`featCall Population createAgent <blueprint> [[ <initScript> ]]`

* `<blueprint>` is the name of any blueprint defined in the project.
* You can specify an `<initScript>` with the call.  Like Instance Editor initScripts, this will be run after `# PROGRAM INIT`.  Keep in mind the context of the script is the newly created agent, so stack operations do not work like you would expect.
* Children are spawned at the same position as the parent by default, so you can use the initScript to move the position of the child.


#### How to Use It
1. `useFeature Population`
2. Specify a blueprint to use, e.g. `featCall Population createAgent Algae`
3. Specify an init script to run after the agent is created.

Example:
```
useFeature Population
# PROGRAM UPDATE
every 1 runAtStart [[
  // spawn
  ifExpr {{ agent.getProp('energyLevel').value > 90 }} [[
    featCall Population createAgent Algae [[
      // newly spawned Algae's initScript
      prop energyLevel setTo 40
      featCall Costume setGlow 1
      prop x add 25
      prop y add 25
    ]]
    prop energyLevel sub 50
  ]]
]]
```

---



# `removeAgent`
The `removeAgent` Population method will remove agents on the stage, for example, if a predator eats a moth, this will remove the moth.

## Syntax
`featCall Population removeAgent`

* The agent to be removed is the agent running the script.


## How to Use It
1. `useFeature Population`
2. Specify an existing agent to remove, e.g. `featCall Population removeAgent`

Typically this will be used in a conditional, so you would also pass the agent context, e.g. `featCall Moth.Population removeAgent`

Example:
```
# BLUEPRINT Moth
# PROGRAM DEFINE
// support removal by Predator
useFeature Population
```
```
# BLUEPRINT Predator
# PROGRAM UPDATE
when Predator touches Moth [[
  featCall Moth.Costume setGlow 1
  every 2 [[
    featCall Moth.Population removeAgent
  ]]
]]

```

NOTES:

* Note that this script is in `Predator`, but the `Moth` has to have added the `Population` feature.
* The idea behind `every` is to delay the removal by 2 seconds so have to hold the position and it doesn't immediately disappear.  This becomes especially important with jittery PTrack inputs.
