## Overview
Covert operations are a very important feature of X-COM: From the Ashes feature, providing a lot of new gameplay experience for players and new opportunities for modders. 

![New Covert operation UI](https://media.discordapp.net/attachments/701188029544529920/714180300737085470/unknown.png?width=1451&height=907)

## Rulesets
| Property| Data type | Description | Default |
| --- | --- | --- | --- |
| name | string | Used in the system to identify faction | required |
| description | string | Describes the faction in the INFO section of diplomacy state | "NONE" |
| successBackground failureBackground| string | A background that will be used for big states | "BACK13.SCR" |
| successDescription failureDescription | string | A background that will be used for "faction cards" in diplomacy state | |
| successDescription failureDescription | string | Faction will be discovered after this research is discovered | |
| successMusic failureMusic | string | Event, that would be spawned after faction was discovered, to say hello | |
| successEvent failureEvent| string | A chance to run the mission script | |
| progressEvent | string | A chance to run the mission script | |
| requires | vector::string | A chance to run the mission script | |
| requiresBaseFunc | vector::string | A chance to run the mission script | |
| soldierSlots| int | A chance to run the mission script | |
| soldierSlots| int | A chance to run the mission script | |
| soldierSlots| int | A chance to run the mission script | |


| helpTreatyMissions | weighted list | List of missionScripts to run when faction has help treaty | |
| sellingSet | map (string to int) | List of items for faction purchase state and minimum reputation level, that is needed to purchase | |
