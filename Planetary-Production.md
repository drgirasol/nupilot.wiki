## General Behaviour
* 
## Options (default: build structures)
* build structures: mark planet to build structures and set auto build according to the managers plan
* sell supply: sells supplies to generate MCs

## Planetary Structures
### Factories
The planetary manager will set a build target for factories first.
* Planets with less than 50 factories:
  * On planets with less than 50 colonist clans, the build target is set to the number of colonist clans. 
  * On planets with 50 or more colonist clans, the build target is set to 50.
### Mines
The planetary manager will set the build target for mines if 
* no build target is set or the target has been reached 
AND
* there are 50 or more factories present or the maximum number of factories have been built

The planetary manager will categorize planets according to their mineral value into three classes.
* On planets of low mineral value, a maximum of 50 mines will be build
  * If there are less than 50 colonist clans, the build target is set to the number of colonist clans. 
  * If there are 50 or more colonist clans, the build target is set to 50.
* On planets of medium mineral value, the number of mines needed to produce at least 100 of the valuable mineral(s) per turn will be built
  * If there are less than 100 mines on the planet, the build target will be set to 100
  * If there are 100 or more mines on the planet, the build target will be adjusted to produce at least 100 of the valuable mineral(s) per turn
* On planets of high mineral value, the number of mines needed to produce at least 150 of the valuable mineral(s) per turn will be built