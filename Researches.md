## General changes
With `ftaGame: true` the game process ongoing researchers not every day, but every hour. This means, `cost` property now means hours, not days.

Also, there is a new property `hidden` (default `false`). It would tell, if this research is hidden from manual research and can't be obtained by itself, but would be discovered with special condition, like geoscape event, deployment or covert operation reward, YS effect and from any such source. It would not be shown for manual research and would not be discovered if all it met all dependencies (or have none of it). It meant to split `needItem: true` to handle it with linker and to not expand ruleset with dependency on unlockable researches.

Research is overhauled with Soldier role feature, more about it [here](https://github.com/723Studio/OpenXcom_FTA/wiki/Soldier-roles#scientist).

Some research projects can be shared across multiple bases. When calculated hourly progress, effort from scientists, working on another base towards the same project is also taken into account with 50% effectivity for the current base's project. Before that, all bases research their projects independently. 