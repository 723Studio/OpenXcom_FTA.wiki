## Random stats
`statsRandom` array is using arrey of unit `stats`, and determine the value of random spread for each stat on unit generation. For example, the unit has `tu: 60` in `stats` and `tu: 10` in `statsRandom`, then once it would be generated (spawned on the battlescape) it would roll its TU from 50 to 70 (60+-10).

## Mission-specific properties
`specialObjectiveType` - string, described [here](https://github.com/723Studio/OpenXcom_FTA/wiki/Mission-design-features)

#AI
`treatedByAI` - boolean, default `false`. If set `true`, AI units target the unit, no matter its side.