In FtA 1.0 new overhaul mechanic introduced - soldier roles. In order to keep backwards capability, it is only working with `ftaGame: true`. If this trigger is not enabled, all soldiers have soldierRole: 0 (ROLE_SOLDIER) to keep things vanilla-like.

There are 5 roles:
`enum SoldierRole : int { ROLE_SOLDIER = 0, ROLE_PILOT = 1, ROLE_AGENT = 2, ROLE_SCIENTIST = 3, ROLE_ENGINEER = 4};`
Each role has own stats and assigned mechanics. This replaces vanilla engineers and scientists, their code is still in game but does not affect FtA gameplay. Technically, new engineers and scientists are `Soldier`-class entity and can do everything, that can do vanilla soldier, like taking part in battlescape mission. Even more - player would be motivated in doing so, as some non-combat stats and roles are used in new battlescape mechanics (hacking and sampling). All roles have all stats and they can multiclass roles. Each soldier has experience in particular role and gather experience by performing corresponding activity (vanilla promotion code was overhauled with new promoting system), but to reach level 1 in a new role soldier must accomplish specific actions (like taking part in SoldierTransformation). By default, all soldiers will have rank 1 in a single role, but some story lore heroes will be multiclass at start. 

So, new stats are:
```
maneuvering, missiles, dogfight, tracking, cooperation, beams, synaptic, gravity, //pilot
stealth, perseption, charisma, investigation, deception, interrogation; //agents
physics, chemistry, biology, insight, data, computers, tactics, materials, designing, psionics, xenolinguistics, //scientist
weaponry, explosives, efficiency, microelectronics, metallurgy, processing, hacking, construction, diligence, alienTech, reverseEngineering, //engineers
```

# Pilots
* maneuvering - increase chance to evade incoming fire in dogfight
* missiles - increase chance to hit with missiles in dogfight (new property `projectileSubType` for `craftWeapons` added, 1 - is for missiles)`
* dogfight - increase chance to hit with cannons (`projectileSubType`: 0)
* tracking - increase chance to spot UFO with craft radar
* cooperation - buff to another pilots in the same ufo encounter
* beams, synaptic, gravity are not yet implemented, mean to serve for energy beams accuracy, operating crafts with alien navigation and alien propuslion systems. Lock on start.

Pilots are also affected by bravery, on low craft hp pilot can panic - https://youtu.be/2Kry_pxiOAo

## Global variables
Works very same as similar stats in OXCE, but for tactics and tracking.
```yml
pilotTacticsZeroPoint: 20
pilotTacticsRange: 20
pilotTrackingZeroPoint: 40
pilotTrackingRange: 50
```
`maneuvering` uses reaction parameters, `missiles` and `dogfight` use firing stats for range and zero point values.

# Agents
* stealth - have great effect on some covert ops (new property `categories: []` added to `covertOperations` to handle this) - investigation and infiltration, and also have some minor effect on battlescape visibility
* perseption - same as above, counters stealth on battlescape. Invetigation PoI feature is planned, where it will be used too.
* charisma - used for some covert ops (negotiation) and with prisoner recruiting (see below)
* investigation - main stat for intel projects (see below) and investigation covert operation.
* deception - helps in deception-type covert operations and slightly help with all prisoner actions.
* interrogation - main stat for prisoner interrogations and also used in investigation and infiltration covert ops

Intel projects
Once unlocked with research, the player will be informed about an option to contribute in some intel project with new mechanic, accessible from base view. Once unlocked with research trigger, agents can be assigned to the project. 

`intelligence:`
* name - string - required
* description - string
* cost - int - base cost to roll for a stage (see below)
* costIncrease - int - increase with each success roll
* requiredResearch - string - require to unlock the project
* stats - UnitStats - if stat is > 0, the higher each stat value, the lower each agent contribution in project's progress for that stat
* listOrder - int
* specialRule - `enum IntelProjectSpecialRule { INTEL_NONE = 0, INTEL_UFO_TRACKING = 1, INTEL_COVERT_OPERATIONS = 2, INTEL_DEPLOYMENT_HINTS = 3 };`
** INTEL_UFO_TRACKING - increase global UFO tracking for the base
** INTEL_COVERT_OPERATIONS - increase covert operations, launched from the base
** INTEL_DEPLOYMENT_HINTS - not yet implemented, meant to provede briefing hints about the deployment (reinforcement battleScript startTurn, enemies count).
* stages - RuleIntelStage, see below
Once project contribution (`spent`) reaches above the `cost` + `costIncrease` * `rolls` value, the game increases `rolls` value for the project and drops `spent` to 0. Then the game rolls for each project's stages (see more details below) to check if passes their conditions. All success stages are processed then:
* stageName - string, required
* odds - int - chance to get the stage on project's rolling
* requireRolls - int - how many rolls required before this stage will appear.
* requiredResearch - string - require this research
* disabledByResearch - string - require not to have this research
* eventScripts - scripts processed on this stage roll
* spawnMission - spawns alien mi
