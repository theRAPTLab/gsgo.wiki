# Call Order

When scripting character types, pay attention to when particular pragmas and conditionals are called and how often they are called.  This has a profound effect on character behaviors.

## Agent Initialization 
Each time SETUP is called or SAVED:
1. `# PROGRAM DEFINE`
2. `# PROGRAM INIT`
3. Instance Editor Properties / Instance spec `initScript`

## Simulation Start
Each time "GO" is pressed
1. `# PROGRAM EVENT
      onEvent Start [[..]]` -- Called once on "GO"
1. `# PROGRAM EVENT
      onEvent Tick [[..]]` -- Called every second
1. `# PROGRAM UPDATE` -- Called each loop (30 times a second)
1. `# PROGRAM UPDATE
      when xxx touches yyy [[ .. ]] ` -- Called each loop (30 times a second) whenever xxx touches yyy
1. `# PROGRAM UPDATE
      when xxx touches yyy [[ 
         every 1 [[...]]` -- Called every second whenever xxx touches yyy




---



# Sprites: gs_packages/gem-srv/src/app/static/sprites

* bunny.json
* Bee.json (fly = 0-3, walk = 4-5)
* hive.json
* Flower.json (yellow = 0, orange = 1, blue = 2)
* Fish.json (sated = 0, hungry = 1, dead = 2)
* algae.json
* lightbeam.json

# Example Commands

* setProp x -200
* setProp y 100
* featureCall Movement setDirection 90
* addProp energyLevel Number 50
* propCall energyLevel sub 1
* featureCall Movement setMovementType 'wander' 1