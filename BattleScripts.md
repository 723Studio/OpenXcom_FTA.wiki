## Overview
This is a new game entity, representing a special command that is processing in battlescape layer after the end of each player's turn. In its design it is close to `mapScripts` and `missionScripts`. Currently, it supports only one command type and used to introduce the reinforcement mechanic to the game. Here is an example of the ruleset:
```
battleScripts:
  - type: TEST_SCRIPT
    commands:
    - type: spawnUnit
      executions: 2
      executionChances: 90
      startTurn: 4
      endTurn: 6
      packSize: 3
      randomPackSize: true
      unitSide: 1
      minDifficulty: 1
      maxDifficulty: 3
      groups: [3, 4]
      spawnBlocks: ["N", W, S, E, NW, NE, SW, SE]
      unitSet: [STR_XCOM_EX_COMMANDER]
```
This command would summon 1-3 hostile STR_XCOM_EX_COMMANDER, 2 times with 90% probability, from turn 4 to 6 if the difficulty is not the lowest or the highest.
New specific properties here are:
`packSize` - define how many units should be spawned on single 10x10 mapblock with this command (default 1). `randomPackSize` defines if this valley should be random starting from 1. `unitSide` uses code:
```
case 0:
	faction = FACTION_PLAYER;
	break;
case 1:
	faction = FACTION_HOSTILE;
	break;
case 2:
	faction = FACTION_NEUTRAL;
	break;
default:
	faction = FACTION_HOSTILE;
	break;
```