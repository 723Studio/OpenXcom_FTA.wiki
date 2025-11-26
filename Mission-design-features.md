In FtA I want to introduce many new mission concepts, scenarios, and mechanics to advance the vanilla game experience setting new objectives to a player, inspired by modern tactics and xcom-like games. In this article, all corresponded ruleset properties listed to explain how to design new types of battlescape missions, divided by sections. Unless otherwise stated, all these features are available all time and **do not** require `ftaGame: true` ruleset property.

## Mission Script
`allowedProcessor` - integer, what script processor should use that script? `0` - monthly processor (vanilla behavior), `1` - only factional processor (processed for each faction daily from separate factional's list), `2` - X-COM (independent daily generator), `3` - specific scripts (not used in regular processing, rather used in separate mechanics, like intel project staging).

`spawnGap` and `randomSpawnGap` - integer values (fixed and random parts) that would be used to calculate an interval in days for this mission script would be processed. If the mission script command is presented in the `missionScriptsTimers` list in save and the value is > 0, the command would be skipped.

## Alien deployment
### Mission extended objectives
`extendedObjectiveType` - a string that would help the game to understand addition objectives by a string key. Can take values:
* 1 #OBJECTIVE_EVACUATION - used to better represent mission results in debriefing. If set and there was something about `STR_FRIENDLY_VIP`(see below) in recovery processing, this rule would be used to set state title:
```cpp
		if (_ruleDeploy->getExtendedObjectiveType() == OBJECTIVE_EVACUATION && (vipsLost > 0 || vipsSaved > 0))
		{
			success = true;
			if (vipsSaved == 0 || (vipsSaved * 4) < vipsLost)
			{
				_txtTitle->setText(tr("STR_EVACUATION_FAILED"));
				success = false;
				if (!objectiveFailedText.empty())
				{
					addStat(objectiveFailedText, 1, objectiveFailedScore);
				}
			}
			else if (vipsLost == 0 || (vipsLost * 4) < vipsSaved)
			{
				_txtTitle->setText(tr("STR_EVACUATION_SUCCESSFUL"));
				if (!objectiveCompleteText.empty())
				{
					addStat(objectiveCompleteText, 1, objectiveCompleteScore);
				}
				//discard abort penalty. it's legal here
				for (std::vector<DebriefingStat *>::iterator i = _stats.begin(); i != _stats.end(); ++i)
				{
					if ((*i)->item == "STR_MISSION_ABORTED")
					{
						_stats.erase(i);
						break;
					}
				}
			}
			else
			{
				_txtTitle->setText(tr("STR_EVACUATION_COMPLETE"));
			}
		}
``` 
When generating units from items with `spawnSoldier` or from covert operation with `addSoldiers`, or if the unit is marked with `specialObjective: 1`, the unit will be considered as VIP to count towards `vipsSaved` and `vipsLost`.
* 2 #OBJECTIVE_ITEM_EXTRACTION - used to update debriefing title based on how many items, that are mission objectives (item ruleset property `missionObjective: true`) was recovered and compare to how many of them were spawned during the battlescape mission. This rule would be used to set state title:
```cpp
		else if (_ruleDeploy->getExtendedObjectiveType() == OBJECTIVE_ITEM_EXTRACTION)
		{
			if (_recoveredItemObjs < 1)
			{
				_txtTitle->setText(tr("STR_MISSION_FAILED"));
				success = false;
				if (!objectiveFailedText.empty())
				{
					addStat(objectiveFailedText, 1, objectiveFailedScore);
				}
			}
			else
			{
				success = true;
				_txtTitle->setText(tr("STR_MISSION_ACCOMPLISHED"));
			}
		}
```
Thus, even if one objective item was recovered, the mission counts as a success.

* 3 #OBJECTIVE_HACKING - used for missions where main objective is to hack in terminal (must have some battleobject with `isMissionObjective: true` and `useType: 0` on deployment map). 
```cpp
		else if (_ruleDeploy->getExtendedObjectiveType() == OBJECTIVE_HACKING)
		{
			if (!save->getSavedBattle()->isHackingObjectiveGained())
			{
				_txtTitle->setText(tr("STR_MISSION_FAILED"));
				success = false;
				if (!objectiveFailedText.empty())
				{
					addStat(objectiveFailedText, 1, objectiveFailedScore);
				}
			}
			else
			{
				_txtTitle->setText(tr("STR_MISSION_ACCOMPLISHED"));
				if (!objectiveCompleteText.empty())
				{
					addStat(objectiveCompleteText, 1, objectiveCompleteScore);
				}
			}
		}
```

### Altering deployment before map generation
Two new properties to `alienDeployment` ruleset section were added:
`alternativeDeployment:`- string with deployment that can be used in place of the original one.
`alternativeDeploymentResearch:` - string with research name, that will be used as a trigger for changing deployment.

Important - changing would be done after all other checks, like fake underwater alteration, or changing because of the custom mission. Result deployment can also have an alternative with the trigger if needed even more complex solutions (such jumps are limited to 100 in reasons of keeping sanity). Can be useful if you want to find another way to assault the alien base, for example, having a better attack plan, that would place the player in better conditions (or worse) because of his or her research achievements or with hidden triggers, like arcs. 

### Geoscape behavior 
`isHiddenAlienBase` (default false) - setting true makes `AlineBase`, linked to that deployment to hide itself from any sorts of detection, except special FtA rules (see [Covert operations](https://github.com/723Studio/OpenXcom_FTA/wiki/Covert-operations)).

`isHiddentXcomBase` (default false) - setting true will say the game to spawn the base from `hiddenBase` data (defined in a same way as `startingBase`) and `craft` and `alienDeployment` data (both must be present) - coordinates from the `craft` current location and the name from `alienDeployment`.

## Unit
`specialObjectiveType` - a string, that represent some special rules for this unit and can take several string keys:
* `STR_FRIENDLY_VIP` - used to summon friendly unit from an item, to make the game recover it with all info about its battlescape actions. Normally, spawned units on the player side are treated as a summons and are not recovered, for corner cases it can produce an engineer, scientist, or a soldier of listed type if `civilianRecoveryType` set is spawned. With this setting, there is specific behavior for a friendly unit (controlled by the player). It can be saved if the mission is aborting like a normal soldier (if it is in starting or endpoint tiles). `civilianRecoveryType` property is also supported, but can't provide item as an alien in prison and if set to soldier type, the game generates a soldier of this type, but sets starting and current stats equal to unit's stats, and process unit as a soldier returning from the mission (with recovery time, stats and rank increase because of experience gained and mission log). Recovery is listed in debriefing separately in debriefing log with: 
 ```yml
en-US:
   STR_VIP_SAVED: "V.I.P. SAVED" #survived in mission or extracted with evacuation, providing value points
   STR_VIP_KILLED_BY_ALIENS: "V.I.P. KILLED BY ALIENS" #killed by aliens, providing -value points
   STR_VIP_KILLED_BY_XCOM_OPERATIVES: "V.I.P. KILLED BY X-COM OPERATIVES" #killed with player's actions, providing -value * 3 points
   STR_VIP_LOST: "V.I.P. LOST" #left behind, providing -value * 2 points
```

`altRecoveredUnit` a string with the name of another unit that should be used in recovery. This way reinforcement units are converted to normal ones. **Works with only `ftaGame: true`** (because I do not trust people).

## Item properties
`alienArtifact` - boolean, default `false`, defines does this item is counted as an alien artifact. If true, on recovery appears in debriefing log as `STR_ALIEN_ARTIFACTS_RECOVERED` (vanilla behavior), else appears as `STR_ITEMS_RECOVERED` in the log. Makes more sense dealing with earthlings =). **only apply if FTA game is on**

`missionObjective` - boolean, default `false`. If `true` would add `STR_OBJECTIVE_SECURED` stat to debriefing log with points as its value and will be used to determinate mission results if its special type is `STR_ITEM_EXTRACTION`. Would also be highlighted on battlescape: [video](https://youtu.be/EVHZ6APvNQM)

## Other features and mechanics
### Alert mechanic and stealth missions
Once AI unit process its AI cycle (method `think()`) and have visible enemies it becomes alerted. Once enemies start their turn and some AI (Hostile) units are alerted (and also have kills, added just in case) battlescape rises its `alert` level for each unit. That alert level can be used from `SavedBattleGame`, for now they are exposed to [battleScripts](https://github.com/723Studio/OpenXcom_FTA/wiki/BattleScripts) so on next turn when battlescape become alerted it would launch scripts, that require some alert level (`spawnUnit` and `showMessage` commands). More effects and usage of alert level can be added later.

### Retaliation
`criticalXCOMScore` - integer, default `2000`. Global property, value for XCOM score after aliens would strike back with custom logic. (not implemented yet)
