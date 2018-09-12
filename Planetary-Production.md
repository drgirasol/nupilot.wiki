## General Behaviour
* 
## Options (default: build structures)
* build structures: mark planet to build structures and set auto build according to the managers plan
* sell supply: sells supplies to generate MCs

## Planetary Structures
### Factories
The planetary manager will set the build target for factories if
* no build target is set or the target has been reached

The planetary manager will set an initial target of 
* to the number of colonist clans if there are less than 50 clans
* 50 factories if there are 50 or more colonist clans

Subsequently, the planetary manager will set the build target only after 50 or more mines have been built
* by 25 factories / turn up to 100 factories: default
* by 25 factories / turn up to maximum amount of factories: in case of planets with starbases or marked as fort

If the necessary resources are present to build more than 25 per turn, the build target will be set accordingly.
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
### Defense Posts