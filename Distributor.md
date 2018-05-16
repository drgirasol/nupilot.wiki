> "Alien life form. Looks like it's been dead a long time. Fossilized. Looks like it's growing out of the chair. Bones are bent outward, like he exploded from inside."

Auto-pilot ships (APS) using the **distributor module** search for planets with excess resources (sources) and deliver them to places where they lack (sinks).
## Distributor Modes
* Clans
* Neutronium
## Distributor Behavior

***

**Where will the pilot look for potential sink and source planets?**
* Scope Range: 
  * **Auto**: Depending on how many distributor are active within the default range (=max warp distance) of the current position, scope range is adjusted. If there are more than 4 active, the default range is doubled.
  * **User setting**: A general scope range can be set by the user (-> Dashboard -> nuPilot).

***

**Which sink planet will be selected?**
* Sink determination
  * All planets that are at least in demand of the minimum capacity of the selected resource are considered potential sinks and are categorized into two groups:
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
  

  * The first planet that passes subsequent tests (security, mission conflicts), will be selected as mission destination.

**Which source planet will be selected?**
* Source determination
  * Planets within scope range (=potential sources) will be categorized into three groups:
    1. Those that offer a full load of the requested resource
    2. Those that offer a minimum load (default= 50% capacity)
    3. Those that offer less than a minimum load
  * Planets of a group are sorted by turn-distance - from closest to furthest - and the groups are concatenated in the order mentioned above.
  * The first planet that passes subsequent tests (security, mission conflicts), will be selected as mission destination.

***

**What will be loaded?**
* Loading procedure
  * In case the destination planet offers a full load, cargo capacity will be filled with the requested resource.
  * In case the destination planet offers only a minimum load, available units of the requested resource will be loaded. If a mineral was requested, any free cargo capacity will be filled with other minerals in a sequence, that reflects the situation at base (e.g. if molybdenum was requested and there is plenty of tritanium at base, all molybdenum will be loaded and the remaining space will be filled with duranium. Only if that doesn't use up all cargo space, tritanium will also be loaded).
* Collectors always sell supplies (except if there are bovinoid natives) and load available megacredits at the destination planet.

* When a distributor is activated and a (primary) destination has been selected, the required amount of the object of interest (e.g. Clans) is known. If the planet at the current position provides enough excess of that object, it will be loaded and the ship proceeds to the (primary) destination. If the available excess is not enough, the distributor will determine a secondary destination where excess is available and proceed to this location. This will be repeated until either the full cargo capacity is used or the demand is present in the cargo hold. In both cases the distributor proceeds to the (primary) destination.