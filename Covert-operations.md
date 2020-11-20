## Overview

Covert operations are a very important feature of X-COM: From the Ashes feature, providing a lot of new gameplay experience for players. The operation can be launched from each base that meets all requirements and can involve personnel from this operation - soldiers, scientists, and engineers. All personnel technically stay assigned to the base and occupy living space, but stays unable for any other activities before the covert operation would be over. Soldiers are locked just as if they would be on a craft that is out from the base. Before operation starts, the player has to design its starting conditions - assign personnel and define items and armor sets for the squad. 

Depends on his or her choice operation odds and the required time for the operation are calculated. A lot of things are taking into account - squad composition and individual soldier stats and ranks with nonlinear impact for each value; armor and item requirements, bonuses for concealed-only weapons and penalties for heavy weapons taken, and many more. For example, to use psionic abilities player needs to add enough psi amps, or impact for psionic stats would be very limited.
 
Personally, I would like to keep all details in the backend and not reveal to players for them to figure it out on their own. I am OK with player guides if they would eventually appear, but it's very likely I will keep balancing things based on received feedback. 

End values for operation odds and shown as their description, like "Good" chances of "Several weeks" for the duration. If operation success odds are greater than 100%, the duration is reduced a bit (nonlinear, depends on how much it is greater than 100). Users can get access to exact values using debug mode. There are future plans to get used of special perks for soldiers or special equipment that could additionally reduce the duration of covert operations or increase its odds.

![New Covert operation UI](https://media.discordapp.net/attachments/701188029544529920/714180300737085470/unknown.png?width=1451&height=907)

Once operation launched, some events can occur in its process, and once finished operation the game would decide its results. All covert operations can end with success, failure, or critical failure. Each covert operation can have its own geoscape entities to be added to the game on success or failure - score, funds, research, faction reputation, items, spawn events, and alien missions. It can even push the battlescape game with defined alien deployment! Is operation on its result provides any items, they would be added to battlescape and the player would have to recover them after the battle (geoscape-only items would be recovered after successful battle anyway). 

For failure case, if the deployment defined, the game rolls for critical failure, that would be very likely if initial chances were really low (difficulty setting affects that). 

If covert operation ends without any tactical encounter, soldiers would still get some experience (witch is lowered a lot for failure and even more for critical failure). And if it was a failure, soldiers can get hurt or even die (M.I.A), the likeness of that depends on their stats, squad composition, additional skills (like psionics to foresee some problems or some other perks, that would be added later), and danger level and difficulty settings on the other side.

As you can see, the covert operation mechanic is rather a complex system with many details, and I am not describing it all for players to discover the game by themself. If you want to contribute FTA development process and contribute content for covert operations, feel free to PM me in Discord (Finnik#0294) and ask me anything about this system.

Covert operations mechanic development is not over, there are plans to add even more impact from soldiers stats based on my plans about the perk system. But the core of the system looks done, however, some QoL should be added for later alpha builds, as well as some deeper integration with game systems (logging of operations, end-game state statistics, etc.)

## Rulesets
Each operation is defined in `covertOperations` section.
| Property| Data type | Description | Default |
| --- | --- | --- | --- |
| name | string | Used in the system to identify covert operation | required |
| description | string | Describes the operation in its start state | |
| successBackground / failureBackground| string | A background that will be used for FinishCovertOperation state (when the operation was resolved with success or failure) | |
| successDescription / failureDescription | string |  Description that will be used for FinishCovertOperation state (when the operation was resolved with success or failure) | |
| successMusic / failureMusic | string | Music that will be played on FinishCovertOperation state (when the operation was resolved with success or failure) | "GMMARS"/"GMLOSE" |
| successEvent / failureEvent| string | Event, that would be spawned after the operation was resolved with success or failure | |
| progressEvent | string | Event, that can be spawned in process of the operation | |
| repeatProgressEvent | bool | Can progress operation event repeat its spawning? | false |
| successScore / failureScore | int | Score, that would be added after the operation was resolved with success or failure. On critical failure `failureScore -= 300`, counts as XCOM_GEOSCAPE for loyalty | 0 |
| successFunds / failureFunds | int | Funds, that would be added after the operation was resolved with success or failure. | 0 |
| successEveryItemList / failureEveryItemList | map (string to int) | A list of items, that would be added after the operation was resolved with success or failure. | |
| successWeightedItemList / failureWeightedItemList | weighted list | A weighted list of items, that would be added after the operation was resolved with success or failure. | |
| successResearchList / failureResearchList | vector::string | A list of researches, that would be added after the operation was resolved with success or failure. | |
| successMissions / failureMissions | weighted list | A weighted list of missions, that would be used to generate alien mission after the operation was resolved with success or failure. | |
| instantTrapDeployment | weighted list | A weighted list of AlienDeployments, that would be used to choose the deployment to generate battlescape game, and would be pushed with operation's soldiers and its item container if the operation was failed and atrap was rolled (see. `trapChance`). | |
| instantSuccessDeployment | weighted list | A weighted list of AlienDeployments, that would be used to choose the deployment to generate battlescape game, and would be pushed with operation's soldiers and its item container if operation ends with success. | |
| requiredReputationLvl | map (string to int) | A list of faction reputation levels, that is needed to start covert operation (to observe it in the list). | |
| successReputationScore failureReputationScore | map (string to int) | A list of reputation scores, that would be added after the operation was resolved with success or failure. | |
| requires | vector::string | A list of researches, that is needed to be discovered to start the operation. | |
| requiresBaseFunc | vector::string | A list of base functionalities, that is needed to be presented on the base to start the operation. | |
| soldierSlots | int | Ammount of soldiers required for this covert operaation, must be > 1 | 1 |
| optionalSoldierSlots | int | Spots for additional soldiers, that would increase operation odds. | 0 |
| scientistSlots | int | Spots for scientists, that would increase operation odds. | 0 |
| engineerSlots | int | Spots for engineers, that would increase operation odds. | 0 |
| optionalSoldierEffect | int | Efficiency of adding optional soldiers. Initially, `baseChances` are lowered by  optionalSoldierSlots  *  optionalSoldierEffect * 0.9, and then we add to chances optionalSoldierSlots  *  optionalSoldierEffect. So, if the player fills all slots he or she actually gets a 10% bonus compared to `baseChances`. | 15 |
| scientistEffect| int | Efficiency of adding optional scientists. Working in the same way, as optionalSoldierEffect.  | 10 |
| engineerEffect| int | A chance to run the mission script. Working in the same way, as optionalSoldierEffect. | 10 |
| baseChances| int | A value that would be used as the base value for calculating success chances for this covert operation. | 50 |
| costs | int | Base value for the time that is needed to finish operation (in days). | 0 |
| progressEventChance | int | A chance to spawn progress event. | 0 |
| trapChance | int | A chance to run battlescape game with a trap deployment. If it was critical failure of operation, chances are increased by 35%. | |
| danger | int | A danger level of the operation. If set 0 operation is harmless, else defined how likely soldiers would be wounded or MIA on operation failure (critical failure increase harm effects). | 0 |
| itemSpaceLimit | double | If set `-1` - operation has no limit for items size, else defines this limit. | -1 |
| itemSpaceEffect | double | Not used currently. | 10 |
| requiredItems | map (string to int) | A list of items required to start covert operation (check the code for it!). | |
| allowedArmor | vector::string | A list of allower armors (without any penalties). | |
| armorEffect | int | A value for a penalty to operation chances for each not allowed armor. | 20 |
| soldierTypeEffectiveness | map (string to int) | A list of soldier types effectiveness for this operation. | |
| specialRule |string | A special hardcoded magic strings, used for processing special FtA campaign plot processing. Can process values - STR_INITIAL_REGIONAL_HQ (discovers advent HQ alien base). | |


### C++ code rulset loader snippet
```
RuleCovertOperation::RuleCovertOperation(const std::string& name) : _name(name), _soldierSlots(1), _optionalSoldierSlots(0), _scientistSlots(0), _engineerSlots(0), _optionalSoldierEffect(15), _scientistEffect(10), _engineerEffect(10), _baseChances(50), _costs(0), _itemSpaceLimit(-1), _itemSpaceEffect(10), _danger(0), _trapChance(0), _armorEffect(20), _successScore(0), _failureScore(0), _progressEventChance(0), _successFunds(0), _failureFunds(0), _successMusic("GMMARS"), _failureMusic("GMLOSE"), _listOrder(0) 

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