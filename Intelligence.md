## Description
There is a brand new mechanics in FtA engine, specified with entities in `intelligence` section. All related systems will work only if `ftaGame: true`.
![image](https://github.com/723Studio/OpenXcom_FTA/assets/45336117/94a0ceb4-de9d-46d1-b97e-e4a2d5d6fb06)

## Ruleset
Example of the ruleset
```yml
intelligence:
  - name: STR_UFO_TRACKING
    description: STR_UFO_TRACKING_DESCRIPTION
    cost: 1000
    costIncrease: 2
    requiredResearch: STR_INTEL_STATUS_REPORT
    specialRule: 1 #INTEL_NONE = 0, INTEL_UFO_TRACKING = 1, INTEL_COVERT_OPERATIONS = 2, INTEL_DEPLOYMENT_HINTS = 3
    stats:
      data: 40
      computers: 30
      xenolinguistics: 60
      alienTech: 40
      investigation: 80
    listOrder: 100
    stages:
      - stageName: firstUFOstage
        odds: 5
        requireRolls: 1
        requiredResearch: STR_INTEL_STATUS_REPORT
        disabledByResearch: STR_TROLLIUM
        requiresBaseFunc: [HQ]
        eventScripts: [testScript]
        spawnMission: STR_TEST_MISSTION
        finalStage: false
```
Every single in-game day, all active projects on each base are rolled (same projects on different bases act independently). All assigned soldiers (have to have agent role) contribute to the project based on their stats compared to the project's stats. Contribution is saved, and if it is greater than `cost` + `costIncrease` * `_rolls`, the stage roll happens. It increase `_rolls` variable for the project by 1, and RNG all stages based on their `odds` and then select one randomly. It then processes all stage properties - spawns `alienMission` and/or runs the `eventScript`.
Also, projects can have a special rule, see below.

`name` - string to be shown on UI

`description` - describes the project

`cost` - cost in days to calculate if the project's progress is enough to be rolled

`costIncrease` - value in days that would be added 

`requiredResearch` - this research has to be unlocked for the project to be shown on the base's UI

`specialRule` - integer, a property that can define specific logic for the project, can only accept numbers from 0 to 3. Detailed explanation below.

`stats` - `UnitStats` to calculate soldier's effort for the project. Only `data`, `computers`, `xenolinguistics`, `hacking`, `alienTech` and `investigation` can be processed.

`listOrder` - integer, as usual

`stages` - a vector of objects with schema below:


`stageName` - internal name, string

`odds` - chances for this stage to be rolled

`requireRolls` - number of rolls that has to be processed before rolling this stage

`requiredResearch` - if the research is not unlocked, the stage can't be rolled

`disabledByResearch` - if the research unlocked, the stage can't be rolled

`requiresBaseFunc` - array of strings, works as the same property in other places, without it stage can't be rolled

`eventScripts` - when success rolling the stage, this eventScript would be processed

`spawnMission` - when success rolling the stage, this alienMission would be spawned

`finalStage` - if this stage was rolled, project is closed and can't be used on with basescape (all involved soldiers will be free from current duty)

## `specialRule` logic
0 - default, INTEL_NONE, nothing special

1 - INTEL_UFO_TRACKING - adds daily effort from the project to the base's global tracking for the next day. The contribution from the project's daily effort is calculated with formula `realBonus = -0.6 + 2.1 * std::log10(bonus)`. Every point of `realBonus` is a chance of enabling active UFO tracking without specific range (globally), but only for once per 2 hours (not once each 30 minutes as usual radars)

2 - INTEL_COVERT_OPERATIONS - adds daily effort from the project to the base's bonus to covert operation chances. 

3 - INTEL_DEPLOYMENT_HINTS - not implemented yet, but in plans it would reveal some hints about mission deployments in briefing. The concept is to show enemy race, if there is a possible enemy reinforcement and custom developer hints.
