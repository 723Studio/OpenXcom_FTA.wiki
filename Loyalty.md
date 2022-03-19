## Overview
This is a new system in X-COM: From the Ashes. It represents the spirit of your troops and stuff. For Alpha 1 it has a very limited effect on the gameplay and represented as the initial release of the system, but would be much more important in the future. It is represented as an integer value stored in the save file. Every time player IS AWARE of his or her score changing and its source, loyalty is updated proportionally to the importance of the source. For instance, mission results, events, and research affect it every time, but the alien activity count only it was detected. Thus, not discovered UFO's and alien base's activity does not count. 

Be aware, that those properties **are required** if `ftaGame: true` was set!

## Rulesets
Many aspects of the game are exposed to loyalty value - mission-event-arc scripts with `minLoyalty` and `maxLoyalty`. Also, it can be used for y-scripting with `battle_game.getGeoscapeGame.getLoyalty`.

Every source of loyalty change has its own coefficient, so it can be set with ruleset properties:
```
loyaltySettings:
  coefBattlescape: 99
  coefGeoscape: 98
  coefDogfight: 87
  coefResearch: 60
  coefAlienMission: 110
  coefUfo: 70
  coefAlienBase: 65
  noFundsPenalty: 300 #value of loyalty that would be subtracted if at the end of month funds would be lower noFundsValue
  noFundsValue: -50000
```

## Gameplay
### Loyalty rating
Loyalty rating  is used to calculate performance bonus value, that is above 100 if rating is positive and below 100 if negative. Calculations are pretty complex and non-linear, here is correlation between rating and performance bonus:
![image](https://user-images.githubusercontent.com/45336117/158041600-9304f71e-b430-482b-9e84-63b8306bf9f7.png)
We can see that if loyalty rating is positive, performance bonus is practically limited to 10. Negative performance has no practical limit.

### Geoscape
If positive rating, it is a chance equal to performance bonus to double work effort for hour of research and manufacture. If negative - it's a chance to scrap the progress for this hour for the project.

### Battlescape
Loyalty performance bonus is used when calculating morale drop for friendly fire murder or player soldier losses. Additional morale damage is calculated with formula:

```loyaltyFactor = (performance bonus - 100) / 2```
For negative rating, it is limited by value of `-10`.

```cpp
int modifier = murderer->getFaction() == FACTION_PLAYER ? _save->getFactionMoraleModifier(true) : 100;
// morale loss by friendly fire
murderer->moraleChange(-(2000 * moraleLossModifierWhenKilled / modifier / 100) + loyaltyFactor);
// morale loss by losing a team member (not counting mind-controlled units)
(*i)->moraleChange(-(modifier * moraleLossModifierWhenKilled * 200 * bravery / loserMod / 100 / 100) + loyaltyFactor);
```