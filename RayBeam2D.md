# Introduction
`RayBeam2D` is a Lua object defined by the library to provide 2D (horizontal plan) ray casting tools to modders. Currently, this raycast only takes into account tiles in its path.

# Usage
Create a new `RayBeam2D` instance with the usage of `new`.
```lua
---Create a new RayBeam2D instance.
---@param startPoint {x:number, y:number, z:number}
---@param vectorBeam Vector2
---@param raysCollisions RaysCollisionsProperties
---@param _ignoredObjects? table<IsoObject, true>|nil
---@param _deltaLength? number|nil
---@return RayBeam2D o instance
function RayBeam2D:new(startPoint, vectorBeam, raysCollisions, _ignoredObjects, _deltaLength)
```

This function has 5 parameters, with 2 of them being optional:
- `startPoint` : XYZ coordinates defining the origin point of the raycast.
- `vectorBeam` : a [Vector2](https://demiurgequantified.github.io/ProjectZomboidJavaDocs/zombie/iso/Vector2.html) instance defining the directly of the raycast as well as the distance it needs to travel thanks to the `Vector2`'s length.
- `raysCollisions` : a [`RaysCollisionsProperties`](#rayscollisionsproperties) dictionary defining how the ray should interact with the world, notably the tiles it can collide with.
- `_ignoredObjects` : a look-up table of [IsoObject](https://demiurgequantified.github.io/ProjectZomboidJavaDocs/zombie/iso/IsoObject.html) instances to ignore collision from, with values being only true-like types (just use `true`).
- `_deltaLength` : how much distance the beam travels per beam iteration. Increasing this value can improve performances by reducing the overall amount of checking points from the beam, but will reduce the beam accuracy, possibly missing objects in its travel.

```lua
local beamObject = RayBeam2D:new(startPoint, vectorBeam, raysCollisions, ignoredObjects)
```

You can update the beam to a new [Vector2](https://demiurgequantified.github.io/ProjectZomboidJavaDocs/zombie/iso/Vector2.html) by using the function `setBeam` on the instance. This is useful to not create new `RayBeam2D` instances everytime a new ray direction is needed.
```lua
beamObject:setBeam(vector2)
```

To cast the ray, simply use the function `castRaySquares` which will output the squares in the path of the ray. The `squares` table has the squares as the keys and the value is true when the square didn't have any intersectObject, or is the instance of the object that intersected with the ray.
```lua
local squares = beamObject:castRaySquares()
```

If you want an example application of it, see Check Around [ISCheckBehindObjects](https://github.com/SirDoggyJvla/Check-Around/blob/main/Contents/mods/Check%20Around/42/media/lua/shared/CheckAroundTimedActions/ISCheckBehindObject.lua).

# Properties
## `ObjectType`
`ObjectType` is a type of property used by the `RayBeam2D` class to identify tiles. It is a `string` which is either an [IsoFlagType](https://demiurgequantified.github.io/ProjectZomboidJavaDocs/zombie/iso/SpriteDetails/IsoFlagType.html) enum (for example: `WallN`, `WindowN`, `DoorN`) or [IsoObjectType](https://demiurgequantified.github.io/ProjectZomboidJavaDocs/zombie/iso/SpriteDetails/IsoObjectType.html) enum (for example: `stairsMN`, `stairsBN`, `stairsTW`).

## `StructureType`
A custom type for the `RayBeam2D` class which is defined by the modders in their `RaysCollisionsProperties`. An `ObjectType` is associated to a `StructureType`, such that for example `WallN` and `WallW` are both considered `Wall`s while `WindowN` and `WindowW` are both considered `Window`s.

## `RaysCollisionsProperties`
This defines the collision properties of the ray cast. It is a dictionary which needs to contain 3 informations given by the modder:
- `propertyToStructureType`: a look-up table with keys `ObjectType` and the value its `StructureType`.
- `objectValidChecks` : a look-up table of behaviors to verify for `StructureType` if needed. The key is a `StructureType` entry and the value a table of function with the parameters [IsoObject](https://demiurgequantified.github.io/ProjectZomboidJavaDocs/zombie/iso/IsoObject.html) and [PropertyContainer](https://demiurgequantified.github.io/ProjectZomboidJavaDocs/zombie/core/properties/PropertyContainer.html) that if the return is true-like, the object gets ignored. Entries for the different `StructureType`s is optional, no entries can be given if not needed. This can be used for example to check if `WorldTools.CanSeeThroughWindow` for `Window` structure types. Here is a list of provided functions from the library to use for behavior check:
    - `WorldTools.CanSeeThroughWindow`
    - `WorldTools.CanSeeThroughDoor`
- `propertyToSegments` : a look-up table which gives the segments that define the collision hitbox of tiles. The key needs to be an `ObjectType` and the value a table of segments defined by a table with the following key-value combination:
    - Numerical `1` : x length.
    - Numerical `2` : y length.
    - `x_offset` : offset applied on x.
    - `y_offset` : offset applied on y.




