# Introduction
Different tools are added by the framework.

## Hooking
You can utilize the various tools by accessing them with:
```lua
local <customToolName> = require "DoggyTools/<customToolName>"
```

## WorldTools
Custom tools related to the map.

**GetRoomID**
Retrieves a persistent ID of RoomDef.
```lua
local roomID = WorldTools.GetRoomID(roomDef)
```

**getBuildingID**
Retrieves a persistent ID of BuildingDef.
```lua
local buildingID = WorldTools.getBuildingID(buildingDef)
```

**getBuildingInfo**
Retrieves the coordinates used in `getBuildingID` to persistently ID the building.
```lua
local x, y, z = WorldTools.getBuildingInfo(buildingDef)
```

## BatteryHandler
Adds custom context menu options which add two options:
* Add battery, by showing every available batteries
* Remove battery

It does not utilize the crafting menu and instead uses custom TimedActions. It was made to counter act the issue with the badly implemented battery system in the vanilla game which simply does not work (see this [report](https://discord.com/channels/136501320340209664/1318920979581501502/1331433370474778715) in the official Discord).

**Usage**
Add a new item to be handled by the system by running the following code with your full type item ID (i.e. "Base.Radio"):
```lua
BatteryHandler.AddBatteryItem(itemFullType)
```

## NoiseMap
Retrieve noise map values based on a few settings. This can be used for any 2D coordinate system such as the chunks coordinates or simply squares.

**Usage**
Seeds are used to retrieve the noise map values
```lua
local value = NoiseMap.getNoiseValue(
    x,y,
    NOISE_MAP_SCALE,
    MINIMUM_NOISE_VECTOR_VALUE,MAXIMUM_NOISE_VECTOR_VALUE,
    X_SEED, Y_SEED, OFFSET_SEED
)
```

## FindersTools
Used to find specific squares with different ways.

**GetCircleOutwardDirections**
Used to create a list of circles associated to their radius. Used in FindNearestValidSquare.

```lua
-- a default range stored in the tool for most usages.
FindersTools.CIRCULAR_OUTWARD_DIRECTIONS = FindersTools.GetCircleOutwardDirections(75)
```

**FindNearestValidSquare**
Used to retrieve a square which returns true for the `isValid` function. Checks in a cylinder shape, starting from the bottom `min_h` to `max_h` and from the center `min_radius` outward to `max_radius`.

```lua
local square,distance = FindersTools.FindNearestValidSquare(startX, startY , min_radius, max_radius, min_h, max_h, directions, isValid)
```