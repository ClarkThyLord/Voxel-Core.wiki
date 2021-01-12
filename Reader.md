# About
Static utility class that recognizes all supported file extensions.

## [Source Code](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/classes/Reader.gd)

# Vox
MagicaVoxel file reader, returns voxels and palette.

## [Source Code](https://github.com/ClarkThyLord/Voxel-Core/blob/rework/addons/Voxel-Core/classes/Readers/Vox.gd)

# Image
Image file reader, returns all non transparent pixels as voxels and indexes colors to palette. (*supports all Godot supported raster formats*)

## [Source Code](https://github.com/ClarkThyLord/Voxel-Core/blob/rework/addons/Voxel-Core/classes/Readers/Image.gd)

# GPL
GIMP color palette file reader, unlike other readers, only returns palette.

## [Source Code](https://github.com/ClarkThyLord/Voxel-Core/blob/rework/addons/Voxel-Core/classes/Readers/GPL.gd)

# Usage
```gdscript
Vox.read_file("C:\Bridge.vox")       -> { "voxels": Dictionary<Vector3, int>, "palette": Array<Dictionary> }
Image.read_file("C:\Sword.jpg")      -> { "voxels": Dictionary<Vector3, int>, "palette": Array<Dictionary> }
GPL.read_file("C:\Palette.gpl")      -> { "palette": Array<Dictionary> }

Reader.read_file("C:\Bridge.vox")    -> { "voxels": Dictionary<Vector3, int>, "palette": Array<Dictionary> }
Reader.read_file("C:\Sword.vox")     -> { "voxels": Dictionary<Vector3, int>, "palette": Array<Dictionary> }
Reader.read_file("C:\Palette.vox")   -> { "palette": Array<Dictionary> }
```

**Note:** *All these Readers are declared with `class_name`, which means that while Voxel-Core is active, you can access them from anywhere without having to load them.*