> "This is the captain. We have a little problem with our entry sequence, so we may experience some slight turbulence and then - explode."

Auto-pilot ships (APS) using the **collector module** have a fixed base to which a selected resource will be transported.
### General Behavior
* [general settings](https://github.com/drgirasol/nupilot/wiki/General-Settings)
* fixed base planet (=sink)
* sources are planets with available resources 
 * excluding base planets of other APS (unless the resource of interest is not of interest to the other APS)
 * excluding planets with a star base unless planet is marked as fortress (note contains: "nup:fort")
* only planets with sufficient resources (e.g. 75 % of available cargo capacity) are potential destinations

### Priority Options
* all
 * considers amount of all building resources (dur, tri, mol) when looking for potential destinations
 * will load resources in a sequence reflecting the situation at base (i.e. load first what is most scarce)
* dur, tri, mol
 * considers only amount of specified resource when looking for potential destinations
 * always load specified resource first but fill available room with other building resources as well
* sup
* mcs
 * cargo capacity is not considered in regard of potential destination (mcs = null mass)
* cla
 * all planets having excess of clans are considered potential destinations