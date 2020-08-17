## Overview

**WIP: this article is not finished yet, can't find mental strength  document 100+ properties, sorry =(**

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



```
_name = node["name"].as<std::string>(_name);
	_description = node["description"].as<std::string>(_description);
	_successBackground = node["successBackground"].as<std::string>(_successBackground);
	_failureBackground = node["failureBackground"].as<std::string>(_failureBackground);
	_successDescription = node["successDescription"].as<std::string>(_successDescription);
	_failureDescription = node["failureDescription"].as<std::string>(_failureDescription);
	_successMusic = node["successMusic"].as<std::string>(_successMusic);
	_failureMusic = node["failureMusic"].as<std::string>(_failureMusic);
	_successEvent = node["successEvent"].as<std::string>(_successEvent);
	_failureEvent = node["failureEvent"].as<std::string>(_failureEvent);
	_progressEvent = node["progressEvent"].as<std::string>(_progressEvent);
	_repeatProgressEvent = node["repeatProgressEvent"].as<bool>(_repeatProgressEvent);
	_requires = node["requires"].as<std::vector<std::string>>(_requires);
	mod->loadBaseFunction(_name, _requiresBaseFunc, node["requiresBaseFunc"]);
	_soldierSlots = node["soldierSlots"].as<int>(_soldierSlots);
	if (_soldierSlots < 1)
	{
		throw Exception("Error in loading operation '" + _name + "'! It must have at least 1 soldier.");
	}
	_optionalSoldierSlots = node["optionalSoldierSlots"].as<int>(_optionalSoldierSlots);
	_scientistSlots = node["scientistSlots"].as<int>(_scientistSlots);
	_engineerSlots = node["engineerSlots"].as<int>(_engineerSlots);
	_optionalSoldierEffect = node["optionalSoldierEffect"].as<int>(_optionalSoldierEffect);
	_scientistEffect = node["scientistEffect"].as<int>(_scientistEffect);
	_engineerEffect = node["engineerEffect"].as<int>(_engineerEffect);
	_baseChances = node["baseChances"].as<int>(_baseChances);
	_costs = node["costs"].as<int>(_costs);
	_progressEventChance = node["progressEventChance"].as<int>(_progressEventChance);
	_trapChance = node["trapChance"].as<int>(_trapChance);
	_danger = node["danger"].as<int>(_danger);
	_successScore = node["successScore"].as<int>(_successScore);
	_failureScore = node["failureScore"].as<int>(_failureScore);
	_successFunds = node["successFunds"].as<int>(_successFunds);
	_failureFunds = node["failureFunds"].as<int>(_failureFunds);
	_successEveryItemList = node["successEveryItemList"].as<std::map<std::string, int> >(_successEveryItemList);
	_failureEveryItemList = node["failureEveryItemList"].as<std::map<std::string, int> >(_failureEveryItemList);
	if (node["successWeightedItemList"])
	{
		_successWeightedItemList.load(node["successWeightedItemList"]);
	}
	if (node["failureWeightedItemList"])
	{
		_failureWeightedItemList.load(node["failureWeightedItemList"]);
	}
	_successResearchList = node["successResearchList"].as<std::vector<std::string> >(_successResearchList);
	_failureResearchList = node["failureResearchList"].as<std::vector<std::string> >(_failureResearchList);
	if (node["successMissions"])
	{
		_successMissions.load(node["successMissions"]);
	}
	if (node["failureMissions"])
	{
		_failureMissions.load(node["failureMissions"]);
	}
	if (node["instantTrapDeployment"])
	{
		_instantTrapDeployment.load(node["instantTrapDeployment"]);
	}
	if (node["instantSuccessDeployment"])
	{
		_instantSuccessDeployment.load(node["instantSuccessDeployment"]);
	}
	_requiredReputationLvl = node["requiredReputationLvl"].as<std::map<std::string, int>>(_requiredReputationLvl);
	_successReputationScore = node["successReputationScore"].as<std::map<std::string, int>>(_successReputationScore);
	_failureReputationScore = node["failureReputationScore"].as<std::map<std::string, int>>(_failureReputationScore);
	_itemSpaceLimit = node["itemSpaceLimit"].as<double>(_itemSpaceLimit);
	_itemSpaceEffect = node["itemSpaceEffect"].as<double>(_itemSpaceEffect);
	_requiredItems = node["requiredItems"].as<std::map<std::string, int>>(_requiredItems);
	_allowedArmor = node["allowedArmor"].as<std::vector<std::string>>(_allowedArmor);
	_armorEffect = node["armorEffect"].as<int>(_armorEffect);
	_soldierTypeEffectiveness = node["soldierTypeEffectiveness"].as<std::map<std::string, int>>(_soldierTypeEffectiveness);
	_specialRule = node["specialRule"].as<std::string>(_specialRule);
	
	if (!_listOrder)
	{
		_listOrder = listOrder;
	}
```