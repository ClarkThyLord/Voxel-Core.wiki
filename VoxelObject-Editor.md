# About
The VoxelObject editor allows you to create and modify voxel content within Godot, offering various features and options to do so.

# Usage ([Video](https://youtu.be/d85DMiwnIFI))
Once you have selected a VoxelObject in the scene tree, the VoxelObject editor will become visible. The editor has many keyboard shortcuts and tooltip hints to help navigate, as well as built-in support for undo redo. You will also notice that the VoxelObject editor is divided into three sections.

**Note:** You won't be able to edit voxel content until you've toggled on **editing**, _keyboard shortcut `Space`_.

## Tool panel _(leftmost)_
If there is no VoxelSet attached to the selected VoxelObject, you will be prompted to either attach one or create a new one.

- **Tools**, _keyboard shortcut `1`_, operation to be committed
   - **Add**, add voxels
   - **Sub**, subtract voxels
   - **Swap**, swap present voxels with selected palette
   - **Fill**, fill selected voxels with selected palette
   - **Pick**, pick selected voxel for palette

- **Palette**, _keyboard shortcut `2`_, voxel with which to commit operations

- **Selection mode**, _keyboard shortcut `3`_, manner by which operations are committed
   - **Individual**, operations are committed individually; _pressing `shift` will make continues stokes_
   - **Area**, operations are committed with selected area(s)
   - **Extrude**, operations are committed with selected face(s); _pressing `shift` will select similar voxel face(s)_

- **Color picker**, _keyboard shortcut `4`_, quickly add voxel of color to attached VoxelSet

- **VoxelSet viewer**, browse voxels in attached VoxelSet and select voxel for current palette

## Edit panel _(middle)_
Here you will find various options and effects that will be applied to all voxels in the VoxelObject.

- **Move**, move voxels by the set translation
- **Center**, center voxels by the set alignment; _a value of 1.0 means align with the positive of that axis_
- **Flip X, Y, Z**, flip voxels over axis
- **Clear**, remove all voxels
- **Import**, import voxels from file; _supports all Reader formats_

## Config panel _(rightmost)_
Configure the VoxelObject editor to your preference, such as: cursor color, grid color, grid visibility, etc.


# [Source Code](https://github.com/ClarkThyLord/Voxel-Core/tree/master/addons/Voxel-Core/engine/VoxelObjectEditor)
The VoxelObject editor is designed to be easily extended, you can quickly modify and add tools, selection modes and more; See the source code for more information.