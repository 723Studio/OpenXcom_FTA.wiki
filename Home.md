## Welcome to the OpenXcomFTA wiki!

This is a fork of OpenXcom Extended. It is mostly equal to the current GitHub version of OXCE and I'm planning to merge its commits periodically. Yet, it is not equal, some new features are introduced in this fork, although some OXC(E) features are not (see below). 

FTA engine is developing to support the ongoing development of [X-Com: From the Ashes megamod](https://github.com/Finnik723/X-Com-From-the-Ashes) and its features. So, this wiki describes additional properties that can be loaded with this version of the game engine.

The current version of the FTA engine has some major differences, both for players and from a modding perspective, compared to OXCE since 1.0 version. The engine is meant to work only with From the Ashes mod, using it as only mastermod, any other mastermods can't be turned on. It does not conflict with OXC(E) installation due to using separate folder in /user or /documents. 

This means, only submodding From the Ashes mastermod is allowed. Since 1.5 version, the engine can load .oxc containers with all additional content packed in, and starting with 2.0 version it will be the only way to load any content (loading data in open format or in .zip will be available only for dev version). If you are motivated in submodding From the Ashes at this point, contact me via [Discord chat](https://discord.gg/yfXPM7YmyP)

## Beware!
When setting `ftaGame: true` make sure you realize all its aspects (described in articles of this wiki), as it affects really how the game works. It was originally designed to work together with X-Com: From the Ashes megamod, a lot of different rulesets become required for proper work, a lot of hardcoded behavior is activated and it makes the engine incompatible with vanilla or any other OXCE mod. Please, don't set this property `true` if you just want to activate some specific FtA feature. Without this only property set `true` (without any other required properties and data), you will get engine exception in form of segmentation failure even on an attempt to start a new game, with an unknown amount of bugs further to appear.

In its current state, FtA engine with `ftaGame: false` is completely compatible with vanilla and all OXC and OXCE mods and still has a number of interesting features. As in OXCE, each of those features and mechanics by default turned off and have to be turned on with a mod or user option. 

## Removed OXC/OXCE Features
Some features were completely removed/not merged:
* [Research Diary](https://openxcom.org/forum/index.php?topic=12355.0)

### Not used properties
* arc/event/mission scripts `pactCountryTriggers` - there are no countries in FtA

### Removed user options

