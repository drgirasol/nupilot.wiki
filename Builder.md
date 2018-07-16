## Builder Modes
* Planetary Development (stb)
  * delivers resources to build planetary structures: mines, factories, defense posts
  * delivers clans to secure population benefits: taxes, bovinoid supplies
* Orbital Development (bab)
  * delivers resources to construct a starbase
  * delivers resources to fortify a starbase
* Fleet Development (shb)
  * delivers resources to starbases expected to build ships
## Finding Construction Sites
To find a construction site, the planetary manager and the planets populations, taxation and structure targets are taken into account. 
* If auto-build targets are set (either manually or by the planetary manager) and there is a difference between present structures and structures to be built, **Planetary Development Builders** will recognize the deficiency and includes the planet as potential construction site. 
* Similarly, if the planet inhabits Bovinoids but does not have enough colonists to receive the full amount of supplies, **Planetary Development Builders** will recognize a deficiency in clans and include the planet as potential target.
* Using the [planetary manager](https://github.com/drgirasol/nupilot/wiki/Planetary-Manager) a planet can be marked to build a starbase. **Orbital Development Builders** will recognize any deficiency in minerals and MCs and include the planet as potential target.
* Using the [planetary manager](https://github.com/drgirasol/nupilot/wiki/Planetary-Manager) a planet can be marked to be fortified. If a starbase is present **Orbital Development Builders** will recognize any deficiency in minerals and MCs and include the planet as potential target.
* **Fleet Development Builders** currently recognize any planet with starbase not marked as fort as potential target.
