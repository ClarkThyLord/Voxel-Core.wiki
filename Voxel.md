# About
## Description
Voxel, inherits [Reference](https://docs.godotengine.org/en/latest/classes/class_reference.html), is an improvised static class that is not intended to be instanced, it provides a set of properties and static methods which help and assist in the creation/setting/getting/selection of voxel data and mesh creation.

To clarify, Voxel is not what represents a voxel, but an auxiliary class for the creation of voxels, the voxels themselves are dictionaries(*each voxel is a dictionary, not all dictionaries are voxels*) that follow a defined schema, [**Voxel Schema**](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/src/Voxel.gd#L14).

# Examples

## Voxel data creation
```GDScript
# Colored voxel
Voxel.colored(Color(0, 0, 1), { Vector.UP : Color(0.3, 0, 0.66) }, { ... })             ->   { 'color': Color(0, 0, 1), 'colors': { Vector.UP : Color(0.3, 0, 0.66) }, 'data': { ... } }

# Textured voxel
Voxel.textured(Vector2(0, 2), { Vector.UP : Vector2(0, 3) }, Color(0, 1, 0), { Vector.UP : Color(0.3, 0, 0.66) }, { ... })   ->   { 'color': Color(0, 1, 0), 'colors': { Vector.UP : Color(0.3, 0, 0.66) }, 'texture': Vector2(0, 2), 'textures': { Vector.UP : Vector2(0, 3) }, 'data': { ... } }
```

## Voxel data getting
```GDScript

```

## Voxel data setting
```GDScript
```

## Voxel data selection
```GDScript

```

[*Looking for detailed documentation of properties and functions?*](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/src/Voxel.gd)