# Overview
In FtA 1.0 new overhaul mechanic introduced - soldier roles. In order to keep backwards capability, it is only working with `ftaGame: true`. If this trigger is not enabled, all soldiers have soldierRole: 0 (ROLE_SOLDIER) to keep things vanilla-like.

There are 5 roles:
`enum SoldierRole : int { ROLE_SOLDIER = 0, ROLE_PILOT = 1, ROLE_AGENT = 2, ROLE_SCIENTIST = 3, ROLE_ENGINEER = 4};`
Each role has own stats and assigned mechanics. This replaces vanilla engineers and scientists, their code is still in game but does not affect FtA gameplay. Technically, new engineers and scientists are `Soldier`-class entity and can do everything, that can do vanilla soldier, like taking part in battlescape mission. Even more - player would be motivated in doing so, as some non-combat stats and roles are used in new battlescape mechanics (hacking and sampling). All roles have all stats and they can multiclass roles. Each soldier has experience in particular role and gather experience by performing corresponding activity (vanilla promotion code was overhauled with new promoting system), but to reach level 1 in a new role soldier must accomplish specific actions (like taking part in `SoldierTransformation`). By default, all soldiers will have rank 1 in a single role, but some story lore heroes will be multiclass at start. 

So, new stats are:
```
maneuvering, missiles, dogfight, tracking, cooperation, beams, synaptic, gravity, //pilot
stealth, perseption, charisma, investigation, deception, interrogation; //agents
physics, chemistry, biology, insight, data, computers, tactics, materials, designing, psionics, xenolinguistics, //scientist
weaponry, explosives, efficiency, microelectronics, metallurgy, processing, hacking, construction, diligence, alienTech, reverseEngineering, //engineers
```
A lot of back-end development has to be done to implement this base personnel feature to work with all other game systems and handle current soldier's activity:
![image](https://user-images.githubusercontent.com/45336117/221360885-1e073756-76fd-40b2-8039-86bcf5b99f7a.png)
# Pilots
* maneuvering - increase chance to evade incoming fire in dogfight
* missiles - increase chance to hit with missiles in dogfight (new property `projectileSubType` for `craftWeapons` added, 1 - is for missiles)`
* dogfight - increase chance to hit with cannons (`projectileSubType`: 0)
* tracking - increase chance to spot UFO with craft radar
* cooperation - buff to another pilots in the same ufo encounter
* beams, synaptic, gravity are not yet implemented, mean to serve for energy beams accuracy, operating crafts with alien navigation and alien propuslion systems. Lock on start.

Pilots are also affected by bravery, on low craft hp pilot can panic - https://youtu.be/2Kry_pxiOAo
Gloabal variables for dogfight mechanics added together with existing:
```
_pilotAccuracyZeroPoint(55), _pilotAccuracyRange(40), _pilotReactionsZeroPoint(55), _pilotReactionsRange(60), _pilotCooperationZeroPoint(20), _pilotCooperationRange(20), _pilotTrackingZeroPoint(40), _pilotTrackingRange(50)
```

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
## Intel projects
Once unlocked with research, the player will be informed about an option to contribute in some intel project with new mechanic, accessible from base view. Once unlocked with research trigger, agents can be assigned to the project. 
![image](https://user-images.githubusercontent.com/45336117/221356812-44f32b0b-0ee9-4caf-971f-afd7d467bfe0.png)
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
* eventScripts - event scripts processed on this stage roll (all scripts are `SCRIPT_XCOM` so use `allowedProcessor: 3` for them to isolate from other script runners).
* spawnMission - spawns alien mission
* finalStage - bool, if true, after this stage the project will be finished.
Intelligence project ruleset can look like that:
```
intelligence:
  - name: STR_UFO_TRACKING
    description: STR_UFO_TRACKING_DESCRIPTION
    cost: 1000
    costIncrease: 2
    requiredResearch: STR_LOG1
    specialRule: 1 #INTEL_NONE = 0, INTEL_UFO_TRACKING = 1, INTEL_COVERT_OPERATIONS = 2, INTEL_DEPLOYMENT_HINTS = 3
    stats:
      data: 40
      computers: 70
      xenolinguistics: 60
      alienTech: 40
      investigation: 80
    listOrder: 100
    stages:
      - stageName: testName
        odds: 5
        requireRolls: 1
        requiredResearch: STR_LOG1
        disabledByResearch: STR_TROLLIUM
        requiresBaseFunc: [HQ]
        eventScripts: [testScript]
        spawnMission: STR_TEST_MISSTION
        finalStage: false
```
All changes in the project (becoming available, finishing) are reported with new geoscape states.

Feature plans: based on gameplay testing, add support of base functions, intel slots based on facility properties, possibly add more geoscape gameplay with stage rolling.
## Base prisoners
In vanilla, once you capture a live alien it is transformed to an item with the same name and just s single property, saying it has to consume alien containment space. In OXCE we can define type of containment (like monsters/humans/aliens). Then the player research this new item pretty much like he or she researches any other alien artifact in the game; all initial unit's properties are lost.
In FTA new entity introduced:
```
prisoners:
  - type: STR_MIB_AGENT
    startingCooperation: -50
    damageOverTime: 3
    interrogation:
      unlockResearches: [STR_TROLLIUM, STR_TROLLIUM]
      #requiredResearch: STR_TROLLIUM
      diesAfter: true
      baseResistance: 100
    recruiting:
      requiredResearch: STR_TROLLIUM
      spawnedSoldierRule: STR_SOLDIER
      difficulty: 100
      spawnEvent: STR_
    torture:
      difficulty: 100
      loyaltyChange: 5
      moraleChange: 10
      cooperationChange: 30
      spawnEvent: STR_
      eventChance: 30
    contain:
      requiredResearch: STR_TROLLIUM
      funds: -800
      cooperationChange: 5
```
It is linked to the unit with its property `prisoner: STR_MIB_AGENT`. Once the battle is over, if the battle unit was captured (with using vanilla logic) if `prisoner` specified, instead of making an item-like prisoner, `BasePrisoner` created instead, using rules, provided above. The player can access to the list of base prisoners by clicking on prison facility tile or through Intelligence window. Each `BasePrisoner` stores these properties:
```
      - id: VFX8UE8K
        type: STR_MIB_AGENT
        name: M.I.B. Agent
        state: 2
        soldierId: -1
        health: 23
        faction: 1
        stats:
          tu: 66
          stamina: 89
          health: 38
          bravery: 100
          reactions: 50
          #ETC.
        intelligence: 4
        aggression: 3
        morale: 100
        cooperation: -300
        interrogationProgress: 0
        recruitingProgress: 0
        armor: STR_MIB_AGENT_ARMOR
```
There are 5 possible states for the prisoner, 4 of them can be assigned by the player, 5th (None) is assigned if forced to (see below). State of the prisoner can be changed with:
![image](https://user-images.githubusercontent.com/45336117/220871540-88117b44-bdaf-461c-99e7-2d17ecffcc7b.png)
`interrogation`, `recruiting `and `contain` states can be locked under `requiredResearch` rule. By default, prisoner is forced to `contain` state (if available), else will be `none`. If the state is `none` and `damageOverTime` > 0, `health` will be dropping every day. Once `health <= 0`, a prisoner dies.
Once a state (other than `contain`) is selected and agent assigned to the prisoner, different mechanics (`interrogation`, `recruiting` or `torture`) applies every day. Containing can consume funds (also every day). Details of this new mechanics are not meant to be described here, although player guides appreciated.
# Scientist
The process of the researching was overhauled (if `ftaGame: true`), every project now has own `stats`.
All FtA research projects will have stats requirement to progress:
![image](https://user-images.githubusercontent.com/45336117/221356933-ababd966-9e28-4e31-9be5-4acc1832229f.png)
Project's stats are compared to every assigned scietist's stats to calculate hourly progress and experience, like:
```cpp
if (projStats.physics > 0)
{
	statEffort = stats->physics;
	soldierEffort += statEffort / projStats.physics;
	if (stats->physics < caps.physics && RNG::generate(0, caps.physics) > stats->physics && RNG::percent(factor) && RNG::percent(s.second))
		s.first->getResearchExperience()->physics++;
	statsN++;
}
```
Stats `physics`, `chemistry`, `biology`, `data`, `computers`, `tactics`, `materials`, `designing`, `psionics` and `xenolinguistics` are taken into account if the project's stat requirement is > 0 (it is shown as projects' category, sorted by the value). `biology` is also used in [sampling](https://github.com/723Studio/OpenXcom_FTA/wiki/Battle-objects-interaction#sampling) mechanic.

`insight` is a special stat, it can't be trained as usual and add's random addition to hourly progress:
```cpp
double insightBonus = RNG::generate(0, stats->insight);
soldierEffort += insightBonus / 20;
```
The more scientists you add to the project, the less effective they are working
```cpp
	// If one woman can carry a baby in nine months, nine women can't do it in a month...
	if (assignedScientists.size() > 1)
		effort *= (100 - 19 * log(assignedScientists.size())) / 100;
```
Additional feedback here is welcome, like taking ranks into account. For example, assigned high ranked scientist to a team of rookies would provide extra team-leading bonus...

This all means the player will have to care picking scientists for the project, not just RMB 200 brainers:
![image](https://user-images.githubusercontent.com/45336117/221357427-b60e476b-1a1f-4465-b282-0f0fec490d17.png)

With disabling OXCE's Tech tree, there would be another way to get info about the project with:
![image](https://user-images.githubusercontent.com/45336117/221357547-74873144-2fb5-47a8-9537-9932a9cd6c34.png)

Project's team can be changed any moment with:
![image](https://user-images.githubusercontent.com/45336117/221357584-4165b781-3ac0-4544-b14f-e31e0310a3c0.png)

# Engineer
Works pretty much similar as scinece. Stats `weaponry`, `explosives`, `microelectronics`, `metallurgy`, `hacking`, `processing`, `alienTech` and `reverseEngineering` directly connected to project's stats to calculate hourly progress and experience. `hacking` is also used in [hacking](https://github.com/723Studio/OpenXcom_FTA/wiki/Battle-objects-interaction#hacking) mechanic.

Required skills are shown on production start window:
![image](https://user-images.githubusercontent.com/45336117/221363165-4060cad6-8222-4e8a-b2aa-4528f95802c3.png)
and also when assigning engineers:
![image](https://user-images.githubusercontent.com/45336117/221363191-73fbe83e-52cd-48de-84a6-2cddff12d4a3.png)
Working team can be changed in any moment:
![image](https://user-images.githubusercontent.com/45336117/221363230-34ea6c90-4612-4eb4-a42e-a07ade1f87a4.png)
`diligence` affect engineers productivity with non-linear formula (see below), can't grow with usual ways.
```cpp
int diligence = stats->diligence;
double deliganceFactor = 0.5;
if (diligence > 10 && !_facility)
	deliganceFactor = -0.5 + 0.434 * std::log(std::fabs(diligence));
soldierEffort *= deliganceFactor;
```
`efficiency` reduces resources consumption for the production (works as refunding).

`construction` works in a very own way - once the player chooses tile for the facility construction, he or she can choose engineers to work on it.
![image](https://user-images.githubusercontent.com/45336117/221363276-d3d01112-3cc5-488d-837c-400b37cd6c77.png)
It will be listed then together with other projects:
![image](https://user-images.githubusercontent.com/45336117/221363417-9f9aeaf5-7b7b-434f-ad8b-eb87cf922d84.png)
As usual, working team can be altered at any point
![image](https://user-images.githubusercontent.com/45336117/221363450-c94f685d-5d67-4ddd-95a4-c79dd5dda7c3.png)

# Base management
All game systems were adjusted to work with this overhaul:

![image](https://user-images.githubusercontent.com/45336117/221361813-ca225c0a-8e29-48c1-b02c-71f4c4cacc68.png)

