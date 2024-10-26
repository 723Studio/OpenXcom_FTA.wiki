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
| successLoyalty / failureLoyalty| int | Direct loyalty score update with hardcoded 1 coefficient, that would be added after the operation was resolved with success or failure. | 0 |
| successFunds / failureFunds | int | Funds, that would be added after the operation was resolved with success or failure. | 0 |
| successItemsNames / failureItemNames | vector<pair<int, map<string, int> | A list of items with weights and number, that would be added after the operation was resolved with success or failure. Works like `randomProducedItems` (see [OXCE reference](https://www.ufopaedia.org/index.php/Ruleset_Reference_Nightly_(OpenXcom)#Manufacture)) | |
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
| optionalSoldierEffect | int | Efficiency of adding optional soldiers. Initially, `baseChances` are lowered by  optionalSoldierSlots  *  optionalSoldierEffect * 0.9, and then we add to chances optionalSoldierSlots  *  optionalSoldierEffect. So, if the player fills all slots he or she actually gets a 10% bonus compared to `baseChances` with default value. | 15 |
| scientistEffect| int | Efficiency of adding optional scientists. Working in the same way, as optionalSoldierEffect.  | 10 |
| engineerEffect| int | A chance to run the mission script. Working in the same way, as optionalSoldierEffect. | 10 |
| baseChances| int | A value that would be used as the base value for calculating success chances for this covert operation. | 50 |
| costs | int | Base value for the time that is needed to finish operation (in hours). | 0 |
| progressEventChance | int | A chance to spawn progress event. | 0 |
| trapChance | int | A chance to run battlescape game with a trap deployment. If it was critical failure of operation, chances are increased by 35%. | |
| danger | int | A danger level of the operation. If set 0 operation is harmless, else defined how likely soldiers would be wounded or MIA on operation failure (critical failure increase harm effects). | 0 |
| itemSpaceLimit | double | If set `-1` - operation has no limit for items size, else defines this limit. | -1 |
| itemSpaceEffect | double | Not used currently. | 10 |
| requiredItems | map (string to int) | A list of items required to start covert operation (check the code for it!). | |
| requiredItemsEffect| int | A value for a penalty to operation chances for each missing required item. | 20 |
| allowAllEquipment| bool | Tell the game to not apply the effects of heavy and concealed weapons for result chance. | false |
| removeRequiredItemsOnSuccess | bool | Should we remove required items from the game on operation success? | true |
| removeRequiredItemsOnFailure| bool | Should we remove required items from the game on operation failure? | false |
| concealedItemsBonus| int | A value covert-only items calculation. If all items are concealed, chances are increased by `concealedItemsBonus * assignedSoldiersN`. For every heavy item `itemCatEffect = itemCatEffect - (heavy * concealedItemsBonus * 2 / assignedSoldiersN)` | 4 |
| allowedArmor | vector::string | A list of allower armors (without any penalties). | |
| armorEffect | int | A value for a penalty to operation chances for each not allowed armor. | 20 |
| soldierTypeEffectiveness | map (string to int) | A list of soldier types effectiveness for this operation. | |
| specialRule |string | A special hardcoded magic strings, used for processing special FtA campaign plot processing. Can process values - STR_INITIAL_REGIONAL_HQ (discovers advent HQ alien base). | |

## Calculation of success chance
### Effective stat impact
Some characteristics of a soldier have a non-linear effect on his contribution to the outcome of an operation. For this purpose, a special function has been developed that returns the result of the effect of a soldier's characteristic based on inputs. 
In addition to the characteristic itself, for which the calculations are performed, 4 coefficients are passed to the function - a, b, c and d. Each of them is responsible for the nature of the graph of the characteristic from the result:
![image](https://user-images.githubusercontent.com/45336117/202900145-734c83b0-3075-4fa7-a3ba-9d40282b7948.png)
a - shifts the inflection of the graph to the right

b - the slope of the inflection

c - limits values from above

d - initial value of the function at 0

https://docs.google.com/spreadsheets/d/1zKO1rI2bdYjnB7RuCmcYUNbm2wQ8g0_5ktUrCKcg9FU/edit?usp=sharing
