## Overview
Covert operations are a very important feature of X-COM: From the Ashes feature, providing a lot of new gameplay experience for players and new opportunities for modders. 

![New Covert operation UI](https://media.discordapp.net/attachments/701188029544529920/714180300737085470/unknown.png?width=1451&height=907)

## Rulesets
| Property| Data type | Description | Default |
| --- | --- | --- | --- |
| name | string | Used in the system to identify covert operation | required |
| description | string | Describes the operation in its start state | |
| successBackground & failureBackground| string | A background that will be used for FinishCovertOperation state (when the operation was resolved with success or failure) | |
| successDescription & failureDescription | string |  Description that will be used for FinishCovertOperation state (when the operation was resolved with success or failure) | |
| successMusic & failureMusic | string | Music that will be played on FinishCovertOperation state (when the operation was resolved with success or failure) | "GMMARS"/"GMLOSE" |
| successEvent & failureEvent| string | Event, that would be spawned after the operation was resolved with success or failure | |
| progressEvent | string | Event, that would be spawned after the operation | |
| repeatProgressEvent | bool | Event, that would be spawned after the operation | |
| successScore & failureScore | int | A chance to run the mission script | |
| successFunds & failureFunds | int | A chance to run the mission script | |
| successEveryItemList failureEveryItemList | map (string to int) | A chance to run the mission script | |
| successWeightedItemList failureWeightedItemList | weighted list | List of missionScripts to run when faction has help treaty | |
| successResearchList & failureResearchList | vector::string | A chance to run the mission script | |
| successMissions & failureMissions | weighted list | List of missionScripts to run when faction has help treaty | |
| instantTrapDeployment | weighted list | List of missionScripts to run when faction has help treaty | |
| instantSuccessDeployment | weighted list | List of missionScripts to run when faction has help treaty | |
| requiredReputationLvl | map (string to int) | A chance to run the mission script | |
| successReputationScore failureReputationScore | map (string to int) | A chance to run the mission script | |
| requires | vector::string | A chance to run the mission script | |
| requiresBaseFunc | vector::string | A chance to run the mission script | |
| optionalSoldierSlots | int | A chance to run the mission script | Required value > 0 ! |
| scientistSlots | int | A chance to run the mission script | |
| engineerSlots | int | A chance to run the mission script | |
| optionalSoldierEffect | int | A chance to run the mission script | |
| scientistEffect| int | A chance to run the mission script | |
| engineerEffect| int | A chance to run the mission script | |
| baseChances| int | A chance to run the mission script | |
| optionalSoldierEffect | int | A chance to run the mission script | |
| costs| int | A chance to run the mission script | |
| progressEventChance| int | A chance to run the mission script | |
| trapChance| int | A chance to run the mission script | |
| danger| int | A chance to run the mission script | |
| engineerEffect| int | A chance to run the mission script | |
| baseChances| int | A chance to run the mission script | |
| optionalSoldierEffect | int | A chance to run the mission script | |
| costs| int | A chance to run the mission script | |
| itemSpaceLimit | double | A chance to run the mission script | |
| itemSpaceEffect | double | A chance to run the mission script | |
| requiredItems | map (string to int) | A chance to run the mission script | |
| allowedArmor | vector::string | A chance to run the mission script | |
| armorEffect | int | A chance to run the mission script | |
| soldierTypeEffectiveness | map (string to int) | A chance to run the mission script | |
| specialRule |string | A chance to run the mission script | |