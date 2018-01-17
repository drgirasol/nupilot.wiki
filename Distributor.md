> "Alien life form. Looks like it's been dead a long time. Fossilized. Looks like it's growing out of the chair. Bones are bent outward, like he exploded from inside."

Auto-pilot ships (APS) using the **distributor module** primarily search for planets with excess resources (sources) and deliver them to places where they lack (sinks). The planet on which the module is initiated can be considered a fall-back base. In certain situations, the APS will return to this planet.

# General Behavior

* [general settings](https://github.com/drgirasol/nupilot/wiki/General-Settings)
* [selection of the primary destination](https://github.com/drgirasol/nupilot/wiki/Distributor:-Primary-Destination)
* [selection of the secondary destination](https://github.com/drgirasol/nupilot/wiki/Distributor:-Secondary-Destination)
* a distributor always tries to make good any other deficiency of the primary destination as well
* a fuel distributor currently (test) makes good the deficiency of any other planet that it encounters on its way to the primary destination (only if the deficiency is not already part of  a mission)
* fall-back base

# Priority Options

## neu
 * minimum amount each planet should have available: 
   * 150 default 
    * +400 if planet with starbase 
     * +400 if alchemy ship at planet 
      * +amount required by APS with insufficient fuel
 * toDo: classification of planets in regard of tactical value (e.g. border planets vs. core planets) and behaviour change accordingly
## mcs
 * considering the auto-build settings, we can calculate the required amount of megacredits that would be necessary to build corresponding structures
 * since megacredits have no mass, there is no minimum cargo capacity restriction when selecting potential destinations
## cla
 * a number of colonist clans is required to maintain structures, to collect taxes from natives and supplies from bovinoids, above that is excess
 * toDo: at what point is taxation of colonists (really) useful? 