## Builder Modes
* Planetary Development (stb)
  * building structures: mines, factories, defense posts
  * secure population benefits: taxes, supplies
* Orbital Development (bab)
  * building starbases
## Finding Construction Sites
To find a construction site, the planets populations, taxation and structure targets are taken into account. 
* If auto-build targets are set (either manually or by the planetary manager) and there is a difference between present structures and structures to be built, the Builder will recognize the deficiency and includes the planet as potential construction site. 
* Similarly, if the planet inhabits Bovinoids but does not have enough colonists to receive the full amount of supplies, the builder will recognize a deficiency in clans and include the planet as potential target.
* Using the [planetary manager](https://github.com/drgirasol/nupilot/wiki/Planetary-Manager) a planet can be marked to build a starbase. The builder will recognize any deficiency in minerals and MCs and include the planet as potential target.