Here is some summary of other minor FTA engine features, that are optional for the player/modder, as they needed to be enabled with mod's ruleset, user option (see "Advanced: button), or config file setting. Unless otherwise stated, all these features are available all time and **do not** require `ftaGame: true` ruleset property.

## Storage limit user options
`containmentLimitsEnforced` added and functionality of `storageLimitsEnforced` was divided between these two user options. Some reasons for it listed in [discord message](https://discord.com/channels/699764481105854542/701188029544529920/740725247162187848) (to join Discord server use [this link](https://discord.gg/epmtzH9)).

## Ufopaedia encryption
A tiny feature, needed for X-COM: From the Ashes plot. A new global (not in any particular ruleset section) property was added: 

```ufopaediaUnlockResearch: STR_UFOPEDIA_DECRYPTION```

With it, before `STR_UFOPEDIA_DECRYPTION` research article would be discovered, the Ufopadiea geoscape button would be unusable. 

## Tech tree viewer disabling 
`researchTreeDisabled: true` (default `false`) - disables Tech tree viewer feature (but not with debug mode on), for good or bad. I need to make sure it's clear for the player what to research and protect him or her from spoilers.

## New base construction
`baseConstructionUnlockResearch` - a string property, that describes research that needs to be discovered before new base building. If it was not set, no effect, if described research was not yet discovered error message would appear - `STR_WE_CANT_BUILD_BASE: "CURRENTLY WE CAN'T BUILD ANOTHER BASE"`

## Alien base detection
`isHidden: true` - boolean base's `alienDeployment` property, that would hide alien base from every vanilla way to discover alien bases, but not for special ways introduced in FtA (special rules in covert operation ruleset).

## Random unit stats
`statsRandom` - arrey of unit stats in `units:` section (similar to usual `stats:` we have), that is used to randomize stats of a unit (not an XCOM soldier OFC) when it is generated on battlscape (spawned). Each stat is calculated separately in between (-value, +value). For example, unit fixed TU value is 60 (defined in `stats`) and TU in `statsRandom` is 15. Then the unit will be spawned with TUs from 45 to 75. Bravery would be rounded to 10.

## Items recovery on debriefing 
`alienArtifact: true` - default value true, and then it will appear in debriefing info as `ALIEN ARTIFACTS` (vanilla behavior), but if set to `false`, it would appear as `STR_ITEMS_RECOVERED`. It is pure cometic property. 

## Enable\disable ironman mode 
`ironManEnabled: true` - default value true, and then it enable turn ironman mode (`ftaGame` must be also `true` to take effect)

## Campaign lengh
While in alpha development state, the game limits geoscape game time. Property `ftaGameLength` (default `3`) set month amount (starting from 0), after what the game would be terminated with special screen. Obviously, works only when `ftaGame: true`.

## Battlescape generation
`randomizedItems` also can be fused with `fuseTimers` property if `ftaGame: true`.

## Alien Race type
Since alien races in FtA are not only used for only aliens, new property `raceType` (integer) added. It is defined with `enum RaceType { RACE_TYPE_MIXED = -1, RACE_TYPE_ALIEN = 0, RACE_TYPE_HUMAN = 1, RACE_TYPE_MONSTER = 2 };` and used in Debriefing to describe if we capture/kill alien, human or monster.
```yml
  STR_ALIEN_CORPSES_RECOVERED: "ALIEN CORPSES RECOVERED"
  STR_MONSTER_CORPSES_RECOVERED: "MONSTER CORPSES RECOVERED"
  STR_ENEMY_CORPSES_RECOVERED: "ENEMY CORPSES RECOVERED"
  STR_LIVE_ALIENS_RECOVERED: "LIVE ALIENS RECOVERED"
  STR_LIVE_MONSTERS_RECOVERED: "LIVE MONSTERS RECOVERED"
  STR_LIVE_ENEMIES_RECOVERED: "LIVE ENEMIES RECOVERED"
  STR_LIVE_ALIENS_SURRENDERED: "LIVE ALIENS SURRENDERED"
  STR_LIVE_MONSTERS_SURRENDERED: "LIVE MONSTERS SURRENDERED"
  STR_LIVE_ENEMIES_SURRENDERED: "LIVE ENEMIES SURRENDERED"
```
