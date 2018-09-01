> "This is the captain. We have a little problem with our entry sequence, so we may experience some slight turbulence and then - explode."

Auto-pilot ships (APS) using the **collector module** have a fixed base to which a selected resource will be transported.
## Collector Modes
* Focus on Neutronium, Duranium, Tritanium, Molybdenum, Clans, Supplies OR Megacredits.

## Collector Behavior

### Base (sink) selection
By default, the planet where the ship you want to use as collector APS is activated will be selected as base (sink) of the. By selecting a planet as target of the current ship and activating collection mode, the chosen planet will be set as base and the collector APS will start to collect the corresponding resource for this planet.

***

**Where will the pilot look for potential source planets?**
* Scope Range: 
  * **Auto**: Depending on how many collectors are active within the default range (=max warp distance) of the base, scope range is adjusted. If there are more than 2 collectors active, the default range is doubled. If there are more than 4 active, the default range is tripled.
  * **User setting**: A general scope range can be set by the user (-> Dashboard -> nuPilot).

***

**Which source planet will be selected?**
* Source determination
  * Planets within scope range (=potential sources) will be categorized into three groups:
    1. Those that offer a full load of the requested resource
    2. Those that offer a minimum load (default= 50% capacity)
    3. Those that offer less than a minimum load
  * The first two groups are combined in one list and sorted by turn-distance while full load sources are always put before minimum load sources. The third group is sorted by turn-distance and appended to the former list.
  * The first planet of this combined list that passes subsequent tests (security, mission conflicts), will be selected as mission destination.

***

**What will be loaded?**
* Loading procedure
  * In case the destination planet offers a full load, cargo capacity will be filled with the requested resource.
  * In case the destination planet offers only a minimum load, available units of the requested resource will be loaded. If a mineral was requested, any free cargo capacity will be filled with other minerals in a sequence, that reflects the situation at base (e.g. if molybdenum was requested and there is plenty of tritanium at base, all molybdenum will be loaded and the remaining space will be filled with duranium. Only if that doesn't use up all cargo space, tritanium will also be loaded).
* Collectors always sell supplies (except if there are bovinoid natives) and load available megacredits at the destination planet.