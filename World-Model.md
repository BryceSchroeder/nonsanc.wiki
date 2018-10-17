A _world model_ is how an RPG models the in-game universe. 

### Things Encompassed by World Models
 * Division of the world into areas/zones.
 * Terrain type in the area, typically divided into cells/tiles.
 * Appearance and position of objects (including characters) in the area
 * Random encounter tables, if applicable to the design
 * Triggers for scripts (e.g. textual room descriptions, sounds, traps, puzzles)
 * Usually an event system, to coordinate object-object and object-environment interactions / scripts

The world model must account for both the initial state, and the saved game state.

## NSE World Model

### Zones
The game world is divided into _zones_. A zone is some rectangular region of this world. Scripts can change the active zone. For example, when the player character walks onto a door, the door's scripted actions could include changing the zone from an outdoor area to an indoor one.

Zones include
 * A 2D array of tile identifiers, representing which floors/walls/static objects (e.g. trees) are present and where. Note that the tiles here are _logical_ tiles which may be composites of several different art assets, and which have walkability information associated with them. This information is generally static and does not in principle need to be retained as part of the saved game. (Limited map dynamism can be achieved with objects that simulate the appearance of tiles, or by changing the relevant zone ports so that the player encounters different zones to represent major changes to the area depicted.)

 * A zone-specific handler for events, for scripting purposes. Including, e.g. a zone-entry script that would do things like set the background music and ambient sound configuration, or scripts that trigger upon entering a certain area. Some things, like the triggered-state of one-time events and possibly other persistence data for scripts, should be retained in the saved game.

 * An object list of dynamic objects (items, characters, most interactable features of the world) possibly including randomization, and supporting nested objects (character inventories, contents of containers.) This list of objects present in the zone will need to be retained in the saved game, including accounting for things like the player transporting objects to another zone and leaving them there.