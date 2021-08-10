See !108

---

**TABLE OF CONTENTS**

[[_TOC_]]

---

# POPULATION MANAGEMENT



---



## `createAgent` method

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



## `spawnChild` method

The `spawnChild` method will essentially clone an agent and then run an initScript on the clone.

All `agent.prop` properties are copied, as are all agent Features and Feature properties (though this may need a little more testing to make sure there aren't weird interactions).

NOTE the inferred agent context in the spawnScript is the child agent, not the parent.  The child's properties will have already been set to the parent properties before the script is run.  This is so you can mutate the parent color.

NOTE the parent agent is not removed.

#### Syntax

`featCall Population spawnChild [[ <spawnScript> ]]`

where `<spawnScript>` is a script that will run in the child agent's context.


#### Example

````
      featCall Population spawnChild [[
        // context is child agent
        // spawn randomly darker
        featProp Costume colorValue subRnd 0.5
        prop x addRnd -50 50
        prop y addRnd -50 50
      ]]
````



---





---



## `removeAgent` method

The `removeAgent` Population method will remove agents on the stage, for example, if a predator eats a moth, this will remove the moth.

#### Syntax

`featCall Population removeAgent`

* The agent to be removed is the agent running the script.


#### How to Use It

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



---



## `getRandomActiveAgent` method



Returns a random agent of blueprint type that is not inert.   This is generally not used directly by students but by other Population feature methods.



#### Syntax

`featCall Population getRandomActiveAgent <blueprint>`

where `<blueprint>` is a blueprint name, e.g. "Moth", 



---



# GLOBAL POPULATION MANAGEMENT




---

## `oneAgentReproduce` method



Pick one random non-inert agent of type bpname and call SpawnChild.



#### Syntax

`featCall Population oneAgentReproduce <bpname> <spawnScript>`

where `<bpname>` is the name of a blueprint, e.g. "Moth", and `<spawnScript>` is a gemscript that will be run by the newly created agent.



#### Example

```
featCall Population oneAgentReproduce Moth [[
  prop x setTo 0
  prop y setTo 0
  prop colorIndx addRnd -1 1 true
  propPush colorIndx
  featPropPop Costume colorScaleIndex
  prop frame setTo 0
  prop vulnerable setTo 1
  featProp AgentWidgets text setTo ''
  featCall Movement setRandomPosition
  featCall Movement wanderUntilInside TreeTrunk
]]

```



---



## `targetPopulationSize` property

## `populatebySpawning` method

Typically used during Rounds Prep to spawn agents for the simulation.

The number of agents spawned is set by the `targetPopulationSize` Population property.

New agents are spawned by cloning any existing agents.

See 5b9bd687c5661fedeee3212c355128d4b4f382e6

#### Syntax

```
featCall Population populateBySpawning <blueprint> [[ <initScript> ]]
```

Where `<blueprint>` is the name of a blueprint, e.g. "Moth", and `<initScript>` is a gemscript that will be run by the newly created agent.

#### Example

```
// Round Init Script
featProp Population targetPopulationSize setTo 10
featCall Population populateBySpawning Moth [[
  prop x addRnd -64 64
  prop y addRnd -64 64
  featProp Costume colorScaleIndex addRnd -1 1 true
  // update color index label
  featPropPush Costume colorScaleIndex
  featPropPop AgentWidgets text
]]
```





---





## `agentsForEach` method

`agentsForEach` allows you to iterate over all agents of a given blueprint.  This is primarily intended for use in round scripts (`initScript` and `endScript`).

NOTE: `agentsForEach` only operates on non-Inert agents.  It skips over inert agents.

#### Syntax

`featCall Population agentsForEach <blueprint> [[ <script> ]]`

Where `<blueprint>` is a blueprint name, e.g. "Moth", and `<script>` is the GEMSCRIPT you want to run on each agent.

#### Example

This will darken all the non-inert TreeFoliage objects as part of an `initScript`.

```
featCall Population agentsForEach TreeFoliage [[
  featProp Costume colorValue sub 0.1
]]
```



---





## `releaseAllAgents` method

Used to release all agents from cursors.  Typically used in a round `initScript` after a round is completed and you're preparing for a new round.

You can also release after a round is stopped if you want student-controlled cursors to stop moving agents around.

#### Syntax

`featCall Popuation releaseAllAgents`

See 9a6c1094c24b7ffb31b510b16f6091a0b38f0e5e



---



# STATISTICS 



---



## `getActiveAgentsCount` method

Returns the number of active (non-inert) agents of a particular blueprint type.

#### Syntax

`featCall Population getActiveAgentsCount <blueprint>`

where `<blueprint>` is the name of a blueprint, e.g. "Moth".

Since this returns a value, most likely you'd use it in an `ifExpr`.  See the example below.

#### Example

```
// Stop sim if no more agents
ifExpr {{ Moth.callFeatMethod('Population', 'getActiveAgentsCount', 'Moth') < 1 }} [[
  featCall Predator.Timer stopRound
]]
```






---

## `countAgents` method

## `countAgentProp` method

## `minAgentProp` method

## `maxAgentProp` method



---



## `monitoredAgent` prop

## `monitoredAgentProp` prop

These properties are used by `countAgentProp` to set the agent and property to be counted.  Call `countAgentProp` without parameters to use these values.

You can still call `countAgentProp` with explicit parameters to temporarily override the `monitoredAgent` and `monitoredAgentProp` values.

See !139

#### Example

```
featProp Population monitoredAgent setTo 'Plant'
featProp Population monitoredAgentProp setTo 'energyLevel'
featCall Population countAgentProp
```