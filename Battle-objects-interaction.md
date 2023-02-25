# General overview
Battle object is a new interactive entity, defined with rules like:
```yml
objects:
  - type: STR_TERMINAL
    hackingDefence: 1
    alterationMCDNumber: 16
    alterationMCDRadius: 5
  - type: STR_CATTLE_SAMPLING_SITE
    samplingDefence: 1
    spawnedItem: STR_FIRE_EXTINGUISHER
    spawnedEvents: []
```
* type - required
* hackingDefence - int - if greater than 0, object is used as hacking target.
* alterationMCDNumber - int - number in tileset (not the whole terrain), that will be replaced with its ALT version (usually ALT versions are used to open doors). 
* alterationMCDRadius - int - radius in tiles, that will define area for the game to look for tile, specified with alterationMCDNumber.
* samplingDefence - int - if greater than 0, object is used as sampling target.
* spawnedItem - string - this item will be spawned in object's tile after successful sampling (does not work for hacking).
* spawnedEvents - vector of strings, geoscape events, that will be spawned after the object was successfully hacked or sampled.

Ba