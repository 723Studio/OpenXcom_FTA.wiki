Faction diplomacy is a new feature of X-Com: From the Ashes. It represents dynamic factions for the player to interact that replace the Council of Funding Nations and its Countries. Current UI supports up to 3 diplomacy factions, as it is enough for the current FtA design. Support of more than 3 factions can be added on motivated demand, and I'm open to a contribution.

## Gameplay
Factions are the new entity of the game, once they are discovered they are shown in UI (diplomacy button, that replaces Funding in Gepscape and Sell/sack button in Basescape). Every discovered faction has a current reputation score and reputation level. The reputation score is updating dynamically, there would be a lot of ways to affect it - by doing missions, researches, etc. The reputation level is updated monthly based on a current reputation score and affects most aspects of faction behavior, for example on the selling list. Also, reputation level is updating when the faction was discovered.
Factions can generate missions and events by their own, and player's negotiations and treaties can affect this process. This would be additions missions that would be meant to increase reputation score, as well as gaining extra loot and experience.

Since version 0.1.7 factions live their own life with custom geoscape AI system - they have resources, like funds, power and vigilance, as well as stash of items a personnel, and they manage those resources to keep growing and balance things. They can be affected of random scripted events, that simulate "living breathing world", and react to changing conditions. They can also decide to start a new research project and manage ongoing projects.
Purchasing and selling items to the faction is performed respecting its limits - funds for selling and items for purchase. Mission and event generation, as well as internal management process performing daily.
Complete negotiation system is planned for alpha 2.

## Rulesets
### Faction
Faction properties should be defined in `diplomacyFactions:` section. Its rules can load these properties:
| Property| Data type | Description | Default |
| --- | --- | --- | --- |
| name | string | Used in the system to identify faction | required |
| description| string | Describes the faction in the INFO section of diplomacy state | "NONE" |
| background | string | A background that will be used for big states | "BACK13.SCR" |
| cardBackground | string | A background that will be used for "faction cards" in diplomacy state | |
| discoverResearch | string | Faction will be discovered after this research is discovered | |
| discoverEvent | string | Event, that would be spawned after faction was discovered, to say hello | |
| helpTreatyMissions | vector of strings | List of missionScripts to run when faction has help treaty | |
| helpTreatyGap| Integer | Value for all help treaty missions to generate (in days) | |
| helpTreatyEventScripts | vector of strings | List of eventScripts to run when faction has help treaty | |
| genMissionFreq | integer | A chance to run the mission script | 0 |
| genEventFreq | integer | A chance to run the event script | 0 |
| happyEvents | vector of strings | List of geoscape events to spawn on major reputation change | |
| angryEvents | vector of strings | List of geoscape events to spawn on major reputation change | |
| usualEventsScripts | vector of strings | List of geoscape eventScripts that should be processed daily | |
| factionalEvents | vector of strings | Internal factional events (not geoscape events) that would affect the faction  | |
| sellPriceFactor | integer | Price modification | 100 |
| buyPriceFactor| integer | Price modification | 100 |
| repPriceFactor| integer | Price modification based on reputations, for each reputation level | 100 |
| stockMod | integer | Coefficient for factional purchase | 100 |
| wishList | map (string to double) | List of items for faction purchase state and weights | |
| staffWeights  | map (string to int) | Same for personnel and crafts | |
| powerHungry | integer | Coefficient for factional power management | 10000 |
| scienceBaseCost | integer | Cost for every science point (scientist/day) | 2000 |
| startingReputation | int | Reputation score, that would be set when the game starts | 0 |
| startingFunds | int | Faction starting funds | 0 |
| startingPower | int | Faction starting power | 0 |
| startingItems | map (string to int) | Faction starting itemset | |
| startingStaff | map (string to int) | Faction starting personnel | |
| startingResearches | vector of strings | List of researches, that are unlocked by the faction from the start (factions can only research projects that use this list as dependecy)  | |

### Factional events
To hide faction-specific scripts from the player, a new ruleset entity developed - `diplomacyFactionEvents`. Such events are defined in faction's `factionalEvents` list, processed all at once daily and have own properties:
| Property| Data type | Description | Default |
| --- | --- | --- | --- |
| type | string | String ID | required |
| firstMonth | integer |  | 0 |
| lastMonth | integer |  | -1 |
| executionOdds | integer |  | 100 |
| minDifficulty | integer |  | 0 |
| maxDifficulty | integer |  | 4 |
| minPlayerScore | integer | Min player's global score for this month | -inf |
| maxPlayerScore | integer |  | inf |
| minPower | integer |  | -inf |
| maxPower | integer |  | inf |
| minFunds | integer | Mini of factional funds for this event to occur | -inf |
| maxFunds | integer | Max of factional funds for this event to occur | inf |
| playerResearchTriggers | map (string to bool) | List of player's discovered researches for this event (works like researchTriggers for mission scripts) | |
| factionResearchTriggers | map (string to bool) | Same for factional researches | |
| itemTriggers | map (string to integer) | Faction's item triggers for this event to occur | |
| powerChange | integer | Change of faction's power because of this event | 0 |
| vigilanceChange | integer | Change of faction's vigilance because of this event | 0 |
| fundsChange | integer | Change of faction's funds because of this event | 0 |
| itemsToAdd | map (string to integer) | List of items to add to factional stores | |
| staffToAdd | map (string to integer) | List of staff that would join faction | |
| discoveredResearches | map (string to integer) | List of researches that would be unlocked for the faction | |

## Other rulesets related to reputation mechanics:
Geoscape Events and [Covert Operations](https://github.com/723Studio/OpenXcom_FTA/wiki/Covert-operations) can affect reputation scores directly. For Events new property added:
```
events:
  - name: STR_INTEL_STATUS_REPORT_EVENT
    timer: 60
    reputationScore:
      STR_RESISTANCE: 50
```

In general mod properties (usually defined in vars.rul) added a new one `defaultFactionPowerCost` (integer, default 300000) to define base power cost for the faction power management system. `reputationBreakthroughValue` defines daily reputation score value, that makes faction change their reputation level on the next day. For positive change, actual daily score is reputationBreakthroughValue * 1.2. Once happen, happy or angry events spawned.

## Future plans
There are tons of ideas about the diplomacy system, the current version of the game engine is very limited due to its pre-alpha state. For now, the player can't change treaties, it would be possible to do from the Negotiation system. There is a rule (at least for now) that when discover faction that appears to be friendly, help treaty is signed by default, so even with alpha 1 mission generation from Resistance help treaty would be working, though, the player would not be able to cancel it with game UI (temporal solution for alpha 1). 
As for alpha 2, that would expand the time limit to 2 or 3 months, there are huge plans for new features! Code basement was set up, so it's only a matter of time and effort. Here is a list of TODO features:
* Negotiations system with full dialogue to interact with faction - get information, unlock researches, assign treaties, even spawn events and missions. Help treaty to spawn factional missions. There are also raw ideas about the research treaty or split the concept of help treaty into different entities. Ideas and suggestions are welcome here, check out our [Discord server](https://discord.gg/xhFatGq).
* Interfaction relations. Resistance does not like VOID very much and does not like Enigma too, VOID hates Enigma and do not like Resistance, Enigma does not like everyone. When the player rises reputation score with one faction, another goes down.

Any ideas are welcome, especially due to alpha 1 and alpha 2 stages!
