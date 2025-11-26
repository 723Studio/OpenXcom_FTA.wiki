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
* `type` - required
* `hackingDefence` - int - if greater than 0, object is used as hacking target. Actually, used also for sampling as difficulty
* alterationMCDNumber - int - number in tileset (not the whole terrain), that will be replaced with its ALT version (usually ALT versions are used to open doors). 
* alterationMCDRadius - int - radius in tiles, that will define area for the game to look for tile, specified with alterationMCDNumber.
* samplingDefence - int - if greater than 0, object is used as sampling target.
* spawnedItem - string - this item will be spawned in object's tile after successful sampling (does not work for hacking).
* spawnedEvents - vector of strings, geoscape events, that will be spawned after the object was successfully hacked or sampled.
* useType - define if the object is
   0 #BATTLE_OBJECT_HACKING_TERMINAL, default, requires hacking device and use hacking skill
   1 #BATTLE_OBJECT_BIOLOGY_SAMPLING, requires sampling device and use biology skill
   2 #BATTLE_OBJECT_ANOMALY_SAMPLING, requires sampling device and uses avg of physics, chemistry and alientech skills


Battle objects can be placed on a map (ufo, craft or terrain block) just like items with:
```yml
      mapBlocks:
        - name: UFO_110
          width: 10
          length: 10
          objects: #TODO - test data!
            STR_CATTLE_SAMPLING_SITE:
              - [5, 5, 0]
```
Once placed, it is linked to the tile in the same position. It has no own visual representation, so some MCD object should be placed to highlight it. If the MCD object in the linked tile was destroyed, `BattleObject` is removed from the game.
Valid visible hacking targets are shown as new type of target with gray color, visible sampling targets highlighted with blue arrow.
