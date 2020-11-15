## Armor articles
If `ftaGame: true` set, in armor articles resistance entity would not be displayed if corresponded research is not discovered (they are linked by name). Thus, to define what to show to the player, and what to hide such researches should be defined (example):
```
research:
  - name: STR_DAMAGE_ARMOR_PIERCING
  - name: STR_DAMAGE_INCENDIARY
  - name: STR_DAMAGE_HIGH_EXPLOSIVE
  - name: STR_DAMAGE_LASER_BEAM 
    dependencies:
      - STR_LASER_WEAPONS
  - name: STR_DAMAGE_PLASMA_BEAM
    dependencies:
      - STR_TODOIUM  
  - name: STR_DAMAGE_STUN
  - name: STR_DAMAGE_MELEE
  - name: STR_DAMAGE_ACID
    dependencies:
      - STR_TODOIUM  
  - name: STR_DAMAGE_SMOKE 
  - name: STR_DAMAGE_10 # "EMP" 
    dependencies:
      - STR_TODOIUM  
  - name: STR_DAMAGE_11 # "ELECTRIC"
    dependencies:
      - STR_ELECTRIC_WEAPONS 
```

## Tech tree viewer
You can completely disable any sign of tech tree viewer by setting global property `researchTreeDisabled: true`, but it still can be opened in debug mode.