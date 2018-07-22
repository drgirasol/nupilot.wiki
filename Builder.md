## Builder Modes
* Planetary Development (stb)
  * delivers resources to build planetary structures: mines, factories, defense posts
  * delivers clans to secure population benefits: taxes, bovinoid supplies
* Orbital Development (bab)
  * delivers resources to construct a starbase
  * delivers resources to fortify a starbase
* Fleet Development (shb + fib)
  * delivers resources to starbases expected to build ships (shb)
  * will produce fighters using "lfm" friendly-code and fill starbases and other carriers (corresponding races only)
## Finding Construction Sites
To find a construction site, the planetary manager, the planet's populations, taxation and structure targets are taken into account.
### Planetary Development Builders
* If auto-build targets are set (either manually or by the planetary manager) and they haven't been met yet, corresponding planets will be included as potential construction site.
* Similarly, if the planet inhabits natives and does not have enough colonists to receive the full benefits (taxes or supplies), corresponding planets will be included as potential targets.
### Orbital Development Builders
* Using the [planetary manager](https://github.com/drgirasol/nupilot/wiki/Planetary-Manager) a planet can be marked to build a starbase. Any deficiency in minerals and MCs will be recognized and corresponding planets will be included as potential targets.
* Using the [planetary manager](https://github.com/drgirasol/nupilot/wiki/Planetary-Manager) a planet can be marked to be fortified. If a starbase is present any deficiency in minerals and MCs will be recognized and corresponding planets will be included as potential targets.
### Fleet Development Builders
* currently any planet with starbase not marked as fort will be recognized as potential target.
## Prioritizing
### Planetary Development Builders
Currently, potential targets for **Planetary Development Builders** are prioritized in the following order:
1. Planets with natives (except amorphous) with government higher than feudal
2. Planets rich in minerals (i.e. at least one mineral above the k-75-percentile-mean of all owned planets)
3. Planets with technologically advanced natives
4. Planets with other natives (those excluded by 1. and 3.)
5. Planets moderate in minerals (i.e. at least one mineral above the k-50-percentile-mean of all owned planets)
6. Planets low in minerals (those excluded by 2. and 5.)
### Orbital & Fleet Development Builders
Currently, potential targets for **Orbital & Fleet Development Builders** are prioritized in the following order:
1. Rich mineral area (the builder scope range around the target planet contains 50 % or more of each mineral)
2. Moderate mineral areas (the builder scope range around the target planet contains between 25 and 50 % of at least one mineral)
3. Poor mineral areas (the builder scope range around the target planet contains between 10 and 25 % of at least one mineral)