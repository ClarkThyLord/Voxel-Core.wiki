# About
Reader is a static utility class that that automatically recognizes Voxel-Core supported file extensions and reads them accordingly.

```gdscript
Reader.read_file("C:\Bridge.vox")  -> { "voxels": Dictionary<Vector3, int>, "palette": Array<Dictionary> }
Reader.read_file("C:\Sword.jpg")   -> { "voxels": Dictionary<Vector3, int>, "palette": Array<Dictionary> }
Reader.read_file("C:\Palette.gpl") -> { "palette": Array<Dictionary> }
```

**Note:** *All Readers are declared with `class_name`, which means that while Voxel-Core is active, you can access them from anywhere without having to load them.*

## [Source Code](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/classes/Reader.gd)

# Vox (_[Source](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/classes/Readers/Vox.gd)_)
MagicaVoxel file reader, returns voxels and palette.

```gdscript
VoxReader.read_file("C:\Bridge.vox") -> { "voxels": Dictionary<Vector3, int>, "palette": Array<Dictionary> }
```

# Image (_[Source](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/classes/Readers/Image.gd)_)
Image file reader, returns all non transparent pixels as voxels and indexes colors to palette. (*supports all Godot supported raster formats*)

```gdscript
ImageReader.read_file("C:\Sword.jpg") -> { "voxels": Dictionary<Vector3, int>, "palette": Array<Dictionary> }
```

# GPL (_[Source](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/classes/Readers/GPL.gd)_)
GIMP color palette file reader, unlike other Readers, only returns palette.

```gdscript
GPLReader.read_file("C:\Palette.gpl") -> { "palette": Array<Dictionary> }
```