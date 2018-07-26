> "Alien life form. Looks like it's been dead a long time. Fossilized. Looks like it's growing out of the chair. Bones are bent outward, like he exploded from inside."

Auto-pilot ships (APS) using the **distributor module** search for planets with excess resources (sources) and deliver them to places where they lack (sinks).
## Distributor Modes
* Distribute colonist clans to planets with natives
* Distribute neutronium
## Distributor Behavior

***

**Where will the pilot look for potential sink and source planets?**
* Scope Range: 
  * **Auto**: Depending on how many distributor are active within the default range (=max warp distance) of the current position, scope range is adjusted. If there are more than 4 active, the default range is doubled.
  * **User setting**: A general scope range can be set by the user (-> Dashboard -> nuPilot).

***

**Which sink planet will be selected?**
* Sink determination
  * All planets that are in demand of the selected resource are considered potential sinks and are categorized into two groups:
    1. Those that are within scope range
    2. Those that are outside the scope range
  * Each group is sorted by turn-distance - from closest to furthest.
  * The first list of potential sinks is used to check if an adequate source planet exists. If there is no potential sink within scope range the second list will be used.
  * The first planet for which an adequate source could be determined and that passes subsequent tests (security, mission conflicts), will be selected as mission destination.

***

**Which source planet will be selected?**
* Source determination
  * Planets that offer excess of the resource in demand at the sink planet are considered potential sources and are categorized in two groups:
    1. Those that offer excess that will satisfy the demand of the sink
    2. Those that offer excess that won't satisfy the demand, but the excess fits or surmounts the minimum capacity
  * The route distance (ship -> source -> sink) is calculated for each source and the groups are sorted by ascending distance.
  * The first planet that passes subsequent tests (security, mission conflicts), will be selected as secondary mission destination.

***

**What will be loaded?**
* Loading procedure
  * A distributor will load at least as much of the resource to reach minimum cargo capacity. If the demand of all planets within scope range of the sink planet is higher, the corresponding amount will be loaded. If the demand of the sink planet is higher, the corresponding amount will be loaded. Upper limit is the cargo capacity of the ship.