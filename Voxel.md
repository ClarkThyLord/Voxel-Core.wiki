# About
## Description
Voxel, inherits [Reference](https://docs.godotengine.org/en/latest/classes/class_reference.html), is an improvised static class that is not intended to be instanced, it provides a set of properties and static methods which help and assist in the creation/setting/getting/selection/sorting of voxel data and mesh creation.

To clarify, Voxel is not what represents a voxel, but an auxiliary class for the creation of voxels, the voxels themselves are dictionaries(*each voxel is a dictionary, not all dictionaries are voxels*) that follow a defined schema, [**Voxel Schema**](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/src/Voxel.gd#L14).

**Tip:** *Voxel is declared with `class_name Voxel`, which means that while Voxel-Core is active, you can access Voxel from anywhere without having to load it.*

# Examples

## Voxel data creation
```GDScript
# Colored voxel
Voxel.colored(
	color		:	Color				=	Color(0, 0, 1),
	colors		:	Dictionary<Vector3, Color>	=	{ Vector3.UP : Color(0.3, 0, 0.66) },
	data		:	Dictionary<Variant, Variant>	=	{ ... }
)	->	{ 'color': Color(0, 0, 1), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'data': { ... } }

# Textured voxel
Voxel.textured(
	texture		:	Vector2				=	Vector2(0, 2),
	textures	:	Dictionary<Vector3, Vector2>	=	{ Vector3.UP : Vector2(0, 3) },
	color		:	Color				=	Color(0, 0, 1),
	colors		:	Dictionary<Vector3, Color>	=	{ Vector3.UP : Color(0.3, 0, 0.66) },
	data		:	Dictionary<Variant, Variant>	=	{ ... }
)	->	{ 'color': Color(0, 1, 0), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'texture': Vector2(0, 2), 'textures': { Vector.UP : Vector2(0, 3) }, 'data': { ... } }
```

## Voxel data getting
```GDScript
# Getting color and color side
Voxel.get_color({ ... })                     ->   Color(1, 0, 0)
Voxel.get_color_right({ ... })               ->   Color(0.33, 0, 0)
Voxel.get_color_side({ ... }, Vector.UP)     ->   Color(0, 0.1, 0.4)

# Getting texture and texture side
Voxel.get_texture({ ... })                   ->   Vector2(0, 1)
Voxel.get_texture_right({ ... })             ->   Vector2(2, 3)
Voxel.get_texture_side({ ... }, Vector.UP)   ->   Vector2(0, 0)
```

## Voxel data setting
```GDScript
# Setting color and color side
Voxel.set_color({ ... }, Color(1, 0, 0))
Voxel.set_color_down({ ... }, Color(0.33, 0, 0))
Voxel.set_color_side({ ... }, Vector.RIGHT, Color(0, 0.1, 0.4))

# Setting texture and texture side
Voxel.set_texture({ ... }, Vector2(0, 1))
Voxel.set_texture_down({ ... }, Vector2(2, 3))
Voxel.set_texture_side({ ... }, Vector2(0, 0))
```

## Voxel data selection
```GDScript
# Flood select
Voxel.flood_select(Vector3(-1, 2, 2), Color(1, 0, 0), { ... }) -> [ ... ]
```

## Voxel face generation
```GDScript
# Generate without UV mapping
Voxel.generate_right([SurfaceTool], { ... }, Vector(1,2), Vector(3,2), null, Vector(4, -3))
Voxel.generate_side(Vector3.RIGHT, [SurfaceTool], { ... }, Vector(1,2), Vector(3,2), null, Vector(4, -3))

## Generate with UV mapping
Voxel.generate_right_with_uv([SurfaceTool], { ... }, Vector(1,2), Vector(3,2), null, Vector(4, -3), 0.13215)
Voxel.generate_side_with_uv(Vector3.RIGHT, [SurfaceTool], { ... }, Vector(1,2), Vector(3,2), null, Vector(4, -3), 0.23)
```

## Voxel data generation
```GDScript
# Generate voxel data from Image
Voxel.image_to_voxels([Image])   ->   { ... }

## Generate voxel data from Vox file
Voxel.vox_to_voxels([File])      ->   { ... }
```

[*Looking for detailed documentation of properties and functions?*](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/src/Voxel.gd)