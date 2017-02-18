> "Alien life form. Looks like it's been dead a long time. Fossilized. Looks like it's growing out of the chair. Bones are bent outward, like he exploded from inside."

Auto-pilot ships (APS) using the **distributor module** primarily search for planets with excess resources (sources) and deliver them to places where they lack (sinks). The planet on which the module is initiated can be considered a fall-back base. In certain situations, the APS will return to this planet.

###General Behavior

* [general settings](https://github.com/drgirasol/nupilot/wiki/General-Settings)
* [selection of the primary destination](https://github.com/drgirasol/nupilot/wiki/Distributor:-Primary-Destination)
* [selection of the secondary destination](https://github.com/drgirasol/nupilot/wiki/Distributor:-Secondary-Destination)
* fall-back base
* sources are planets with excess resources (excluding base planets of other APS)
* only planets with sufficient resources (e.g. 50 % of available cargo capacity) are potential destinations

###Priority Options

* neu
 * minimum amount each planet should have available: 100
 * toDo: minimum amount each planet should have available each turn for x turns
 * toDo: classification of planets in regard of tactical value (e.g. border planets vs. core planets)
* mcs
 * considering the auto-build settings, we can calculate the required amount of megacredits that would be necessary to build corresponding structures
 * since megacredits have no mass, there is no minimum cargo capacity restriction when selecting potential destinations
* cla
 * a number of colonist clans is required to maintain structures, to collect taxes from natives and supplies from bovinoids, above that is excess
 * toDo: at what point is taxation of colonists (really) useful? 