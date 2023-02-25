There is a complex of new mechanics, mostly for battlescape to implement stealth and infiltration missions to the game.
On the battlescape start, the game defines if we are playing a stealth mission or not. This would affect dedicated logic. Stealth mission is considered if corresponding `alienDeployment` has either `undercoverArmors` property, or battleScripts with `minAlert` property.

## Undercover
There is a new `alienDeployment` property `undercoverArmors: [armor_string]`, accept a vector of armor type strings. X-COM units, wearing defined armor, would have `undercover` flag on. While having this flag, AI ignores soldier. You will lose this flag when global alarm level is raised above 1 (see below).

## Warning the guards and rising alert.
On stealth mission, you can draw enemy unit attention with different cases.

![image](https://user-images.githubusercontent.com/45336117/173349275-54c70dd4-a212-4bdd-8056-978ee3513b86.png)

Obviously, when the enemy sees X-COM unit with its `undercover: false`, it is warned. If the soldier is undercover, there would be at attempt to break it with a special check (`tryUncover()`). If the soldier is undercover, it can make actions, that would reveal it. Basically, the soldier is revealed with all actions, except walking, turning and kneeling. Once you performed such an action, you need to take a move action to lose the `reveled` flag. `tryUncover()` checks performed quite often, so if you are `reveled` in enemy unit's LoS, this unit will be warned. Enemy can also uncover your soldier, if he or she would carry any item in hands (other inventory slots are not taken into account).
Another case to warn enemy is melee or projectile hit it (with sneak attack, for instance).
Also, there is a sound mechanic implemented. Fired weapon produce sound based on it's `noise` value, all units in distance equal `noise * 15` tiles (in 3D) are warned. Explosion produces noise sphere equal's explosion `radius + 35` tiles, all enemy units in the sphere are warned.

At the end of the enemy turn, all warned units became alerted.

## Alert
If there are alerted units at the end of the enemy turn, global alert level is rising by `1`. This can be used for battleScripts. 
Note: this process is called before the warned unit became alerted, so they can't be warned and rise alert at the same turn, they need a full round for that. 
After unit is used to rise global alert level, it is not alerted or warned anymore. Alert level can be increase only by `1` in a single turn.

## Future plans:
Mission type, that would be considered as a failure if global alert was rised.