Faction diplomacy is a new feature of X-Com: Frome the Ashes. It represents dynamic factions for the player to interact that replace the Council of Funding Nations and its Countries. Current UI supports up to 3 diplomacy factions, as it is enough for the current FtA design. Support of more than 3 factions can be added on motivated demand and I'm open to a contribution.

## Gameplay
Factions are the new entity of the game, once they are discovered they are shown in UI (diplomacy button, that replaces Funding in Gepscape and Sell/sack button in Basescape). Every discovered faction has a current reputation score and reputation level. The reputation score is updating dynamically, there would be a lot of ways to affect it - by doing missions, researches, etc. The reputation level is updated monthly based on a current reputation score and affects most aspects of faction behavior, for example on the selling list. Also reputation level is updating when the faction was discovered.
Factions can generate missions and events by their own, if you decide to help them by signing a help treaty. This would be additions missions that would be meant to increase reputation score, as well as gaining extra loot and experience.

## Rulesets
Faction properties should be defined in `diplomacyFactions:` section. Its rules can load these properties:
| Property| Data type | Description | Default |
| --- | --- | --- | --- |
| name | string | Used in the system to identify faction | required |
| description| string | Describes the faction in the INFO section of diplomacy state | "NONE" |
| background | string | A background that will be used for big states | "BACK13.SCR" |
| cardBackground | string | A background that will be used for "faction cards" in diplomacy state | |
| discoverResearch | string | Faction will be discovered after this research is discovered | |
| discoverEvent | string | Event, that would be spawned after faction was discovered, to say hello | |
| startingReputation | int | Reputation score, that would be set when the game starts | 0 |
| genMissionFreq | int | A chance to run the mission script | 0 |
| helpTreatyMissions | weighted list | List of missionScripts to run when faction has help treaty | |
| genEventFreq| int | A chance to run the event script | 0 |
| helpTreatyEvents| weighted list | List of eventScripts to run when faction has help treaty | |
| sellingSet | map (string to int) | List of items for faction purchase state and minimum reputation level, that is needed to purchase | |

Exapmle of diplomacyFaction ruleset:
```
  - name: STR_RESISTANCE
    description: STR_RESISTANCE_DESCRIPTION
    background: STR_RESISTANCE_BACKGROUND.SCR
    cardBackground: RESISTANCE_DIPLOMACY_CARD.SCR
    discoverResearch: STR_RESISTANCE_CONTACT
    discoverEvent: STR_RESISTANCE_DISCOVER
    startingReputation: 27
    genMissionFreq: 100 #100% chance to run the script
    helpTreatyMissions:
      testScript: 100 #everything from missionScript id working except labels and conditions, weights used instead
    sellingSet:
      STR_PISTOL: 0  #items supported
      STR_PISTOL_CLIP: -1 #can be purchased even with unfriendly reputation level
      STR_STINGRAY_LAUNCHER: 0 #and crafts weapons
      STR_STINGRAY_MISSILES: -1
      STR_SKYRANGER: 2 #and crafts
      STR_SCIENTIST: 0 #and personnel
      STR_ENGINEER: 1
      STR_SOLDIER: 3
      STR_PERSONAL_ARMOR: 2 #and armors
```

### Other rulesets related to reputation mechanics:
Geoscape Events and [Covert Operations](https://github.com/723Studio/OpenXcom_FTA/wiki/Covert-operations) can affect reputation scores directly. For Events new property added:
```
events:
  - name: STR_INTEL_STATUS_REPORT_EVENT
    timer: 60
    reputationScore:
      STR_RESISTANCE: 50
```

In general mod properties (usually defined in vars.rul) added a new one `defaultFactionPowerCost` (integer, default 300000) to define base power cost for the faction power management system.

## Future plans
There are tons of ideas about the diplomacy system, the current version of the game engine is very limited due to its pre-alpha state. As far as Alpha 1 FTA would limit the game with the first month, currently, there is no support for affecting the reputation score and reputation level. For now, the player can't change treaties, it would be possible to do from the Negotiation system. There is a rule (at least for now) that when discover faction that appears to be friendly, help treaty is signed by default, so even with alpha 1 mission generation from Resistance help treaty would be working, though, the player would not be able to cancel it with game UI (temporal solution for alpha 1). 
There are plans to include a more complex faction trading system, with a limit of supply based on current reputation as well as adding factional modification for the entity price. This would make a breaking change the syntax for `sellingSet:` part. Any code advice or even the contribution here would be very welcome!
As for alpha 2, that would expand the time limit to 2 or 3 months, there are huge plans for new features! Code basement was set up, so it's only a matter of time and effort. Here is a list of TODO features:
* Reputation is updating when the global score is updating and with own sources;
* Monthly briefing change to inform news about factions and to more FTA lore specific info;
* Negotiations system with full dialogue to interact with faction - get information, unlock researches, assign treaties, even spawn events and missions. Help treaty to spawn factional missions. There are also raw ideas about the research treaty or split the concept of help treaty into different entities. Ideas and suggestions are welcome here, check out our [Discord server](https://discord.gg/xhFatGq).
* Interfaction relations. Resistance does not like VOID very much and does not like Enigma too, VOID hates Enigma and do not like Resistance, Enigma does not like everyone. When the player rises reputation score with one faction, another goes down.
Any ideas are welcome, especially due to alpha 1 and alpha 2 stages!
