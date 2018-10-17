A _world model_ is how an RPG models the in-game universe. 

### Things Encompassed by World Models
 * Division of the world into areas/zones.
 * Terrain type in the area, typically divided into cells/tiles.
 * Appearance and position of objects (including characters) in the area
 * Random encounter tables, if applicable to the design
 * Triggers for scripts (e.g. textual room descriptions, sounds, traps, puzzles)
 * Usually an event system, to coordinate object-object and object-environment interactions / scripts


## NSE World Model

### Zones
The game world is divided into _zones_. A zone is some rectangular region of this world. Scripts can change the active zone. For example, when the player character walks onto a door, the door's scripted actions could include changing the zone from an outdoor area to an indoor one.

Zones include
 * A 2D array of tile identifiers, representing which floors/walls/static objects (e.g. trees) are present and where. Note that the tiles here are _logical_ tiles which may be composites of several different art assets, and which have walkability information associated with them.
 * A zone-specific handler for events, for scripting purposes. Including, e.g. a zone-entry script that would do things like set the background music and ambient sound configuration, or scripts that trigger upon entering a certain area.
 * An object list of dynamic objects (items, characters, most interactable features of the world) possibly including randomization, and supporting nested objects (character inventories, contents of containers.)