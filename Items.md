## Overview
There is no a lot of new items properties in FtA yet, here is a list:

`costDispose` - an integer value (default 0) that defines the cost of disposal (new FtA-only mechanic of removing items and personnel from the base that can be used if selling it to any faction is not an option).

## Mission specific properties
These properties work is described [here](https://github.com/723Studio/OpenXcom_FTA/wiki/Mission-design-features#item-properties), but just for the full picture:
`alienArtifact: false` - FtA-specific property, does not work if `ftaGame: false`.
`missionObjective: false` - define if that item is a mission objective to recover.

[Demo video](https://www.youtube.com/watch?v=EVHZ6APvNQM)

## Cone lightning
There is a new way to calculate lightning from the item. If it is held in hand (not in inventory or on the ground) it produces light in the cone (like flashlight should do) if it is defined as a light source properly and `coneSize` > 0.

[Demo video](https://www.youtube.com/watch?v=bdNblLpYTQU)

## Reputation requirements
The items it FtA could have specific requirements for faction's reputation to buy - `reputationRequirements` - map of strings to integer with faction name and desired reputation level.

## Other
[extendedItemReloadCost](https://github.com/723Studio/OpenXcom_FTA/tree/extendedItemReloadCost) integer - updates `extendedItemReload` for weapon, `0` (default) uses `extendedItemReload` global, `1` - is true, `2` - false

