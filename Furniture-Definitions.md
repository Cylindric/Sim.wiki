# General Settings

* `objectType` - The internal name that this element defines. Should not have been defined anywhere else, unless this replaces it.
* `<Name>` - the name of the object as it appears in the build-menu and hover-info tips.

# Structural Settings

* `<MovementCost>` - The movement modifier for moving through a tile with this furniture in it. For example, a value of 2 would mean it takes twice as long to traverse this tile. A value of 0 means the tile is not passable at all.
* `<LinkstoNeighbours>` - Whether this furniture joins onto neighbouring furniture. If set to True, the sprite will need elements for all variations of N,S,E and W tiles that might be connected. Used for things like walls, where a wall in the middle of a T-junction has a different shape to a corner.
* `<EnclosesRoom>` - Whether this furniture defines the perimeter of a room or not. If set to True, this item will split a room.

# Construction

* `time` - the time in seconds taken to build this item. If set to zero, the item is built as soon as someone gets on-site.
* `<Inventory>` - How many and what type of resources are needed to build this item, if any.


# Callbacks

These can be set in the XML file to specify Lua functions that will be called for various events.

* `<OnUpdate>` - called on every frame Update.
* `<IsEnterable>` - called whenever a character wants to move into this furniture's tile.

# Sample Definition

    <Furniture objectType="furn_door">
	<Name>Door</Name>
	<EnclosesRoom>False</EnclosesRoom>
	<Params>
		<Param name="openness">0</Param>
		<Param name="is_opening">0</Param>
	</Params>
	<BuildingJob time="1">
		<Inventory objectType="steel_plate" amount="1" />
	</BuildingJob>
	<OnUpdate>OnUpdate_Door</OnUpdate>
	<IsEnterable>IsEnterable_Door</IsEnterable>
    </Furniture>
