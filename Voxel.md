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
)	:	Dictionary<String, Variant>(voxel)	->	{ 'color': Color(0, 0, 1), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'data': { ... } }


# Textured voxel
Voxel.textured(
	texture		:	Vector2				=	Vector2(0, 2),
	textures	:	Dictionary<Vector3, Vector2>	=	{ Vector3.UP : Vector2(0, 3) },
	color		:	Color				=	Color(0, 0, 1),
	colors		:	Dictionary<Vector3, Color>	=	{ Vector3.UP : Color(0.3, 0, 0.66) },
	data		:	Dictionary<Variant, Variant>	=	{ ... }
)	:	Dictionary<String, Variant>(voxel)	->	{ 'color': Color(0, 1, 0), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'texture': Vector2(0, 2), 'textures': { Vector.UP : Vector2(0, 3) }, 'data': { ... } }
```

## Voxel data getting
```GDScript
# Getting color and color side
Voxel.get_color(
	voxel	:	Dictionary<String, Variant>(voxel)	 =	{ 'color': Color(0, 0, 1), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'data': { ... } }
)	:	Color	->	Color(0, 0, 1)

Voxel.get_color_up(
	voxel	:	Dictionary<String, Variant>(voxel)	 =	{ 'color': Color(0, 0, 1), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'data': { ... } }
)	:	Color	->	Color(0.3, 0, 0.66)

Voxel.get_color_side(
	voxel	:	Dictionary<String, Variant>(voxel)	=	{ 'color': Color(0, 0, 1), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'data': { ... } },
	side	:	Vector3					=	Vector3.UP
)	:	Color	->	Color(0.3, 0, 0.66)


# Getting texture and texture side
Voxel.get_texture(
	voxel	:	Dictionary<String, Variant>(voxel)	 =	{ 'color': Color(0, 1, 0), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'texture': Vector2(0, 2), 'textures': { Vector.UP : Vector2(0, 3) }, 'data': { ... } }
)	:	null|Vector2	->	Vector2(0, 2)

Voxel.get_texture_up(
	voxel	:	Dictionary<String, Variant>(voxel)	 =	{ 'color': Color(0, 1, 0), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'texture': Vector2(0, 2), 'textures': { Vector.UP : Vector2(0, 3) }, 'data': { ... } }
)	:	null|Vector2	->	Vector2(0, 3)

Voxel.get_texture_side(
	voxel	:	Dictionary<String, Variant>(voxel)	=	{ 'color': Color(0, 1, 0), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'texture': Vector2(0, 2), 'textures': { Vector.UP : Vector2(0, 3) }, 'data': { ... } }
	side	:	Vector3					=	Vector3.UP
)	:	null|Vector2	->	Vector2(0, 3)
```

## Voxel data setting
```GDScript
# Setting color and color side
Voxel.set_color(
	voxel	:	Dictionary<String, Variant>(voxel)	=	{ 'color': Color(0, 0, 1), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'data': { ... } },
	color	:	Color					=	Color(1, 0, 0)
)	:	void

Voxel.set_color_up(
	voxel	:	Dictionary<String, Variant>(voxel)	=	{ 'color': Color(0, 0, 1), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'data': { ... } },
	color	:	Color					=	Color(1, 0, 0)
)	:	void

Voxel.set_color_side(
	voxel	:	Dictionary<String, Variant>(voxel)	=	{ 'color': Color(0, 0, 1), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'data': { ... } },
	side	:	Vector3					=	Vector3.UP,
	color	:	Color					=	Color(1, 0, 0)
)	:	void


# Setting texture and texture side
Voxel.set_texture(
	voxel	:	Dictionary<String, Variant>(voxel)	=	{ 'color': Color(0, 0, 1), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'data': { ... } },
	texture	:	Vector2					=	Vector2(0, 1)
)	:	void

Voxel.set_texture_up(
	voxel	:	Dictionary<String, Variant>(voxel)	=	{ 'color': Color(0, 0, 1), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'data': { ... } },
	texture	:	Vector2					=	Vector2(0, 1)
)	:	void

Voxel.set_texture_side(
	voxel	:	Dictionary<String, Variant>(voxel)	=	{ 'color': Color(0, 0, 1), 'colors': { Vector3.UP : Color(0.3, 0, 0.66) }, 'data': { ... } },
	side	:	Vector3					=	Vector3.UP,
	texture	:	Vector2					=	Vector2(0, 1)
)	:	void
```

## Voxel data selection
```GDScript
# Flood select
Voxel.flood_select(
	position	:	Vector3				=	Vector3(-1, 2, 2),
	target		:	int|String|Color		=	Color(1, 0, 0),
	voxels		:	Dictinary<Vector3, Variant>	=	{ ... }
)	:	Array<Vector3>	->	[ ... ]
```

## Voxel data generation
```GDScript
# Generate voxel data from Image
Voxel.image_to_voxels(
	image	:	Image	=	[Image]
)	:	Dictionary<Vector3, Variant>	->	{ ... }


## Generate voxel data from Vox file
Voxel.vox_to_voxels(
	file	:	File	=	[File]
)	:	Dictionary<Vector3, Variant>	->	{ ... }
```

## Voxel face generation
```GDScript
# Generate without UV mapping
Voxel.generate_right(
	ST	:	SurfaceTool				=	[SurfaceTool],
	voxel	:	Dictionary<String, Variant>(voxel)	=	{ ... },
	g1	:	Vector3					=	Vector(1,2),
	g2	:	null|Vector3				=	Vector(3,2),
	g3	:	null|Vector3				=	null,
	g4	:	null|Vector3				=	Vector(4, -3)
)	:	void

Voxel.generate_side((
	direction	:	Vector3					=	Vector.UP,
	ST		:	SurfaceTool				=	[SurfaceTool],
	voxel		:	Dictionary<String, Variant>(voxel)	=	{ ... },
	g1		:	Vector3					=	Vector(1,2),
	g2		:	null|Vector3				=	Vector(3,2),
	g3		:	null|Vector3				=	null,
	g4		:	null|Vector3				=	Vector(4, -3)
)	:	void


## Generate with UV mapping
Voxel.generate_right_with_uv(
	ST		:	SurfaceTool				=	[SurfaceTool],
	voxel		:	Dictionary<String, Variant>(voxel)	=	{ ... },
	g1		:	Vector3					=	Vector(1,2),
	g2		:	null|Vector3				=	Vector(3,2),
	g3		:	null|Vector3				=	null,
	g4		:	null|Vector3				=	Vector(4, -3)
	uvscale		:	float					=	0.25
)	:	void

Voxel.generate_side_with_uv((
	direction	:	Vector3					=	Vector.UP,
	ST		:	SurfaceTool				=	[SurfaceTool],
	voxel		:	Dictionary<String, Variant>(voxel)	=	{ ... },
	g1		:	Vector3					=	Vector(1,2),
	g2		:	null|Vector3				=	Vector(3,2),
	g3		:	null|Vector3				=	null,
	g4		:	null|Vector3				=	Vector(4, -3),
	uvscale		:	float					=	0.25
)	:	void
```

[*Looking for detailed documentation of properties and functions?*](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/src/Voxel.gd)