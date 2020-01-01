# What's the in-engine VoxelEditor, and how do I use it?
The in-engine VoxelEditor allows for editing of [VoxelObjects](https://github.com/ClarkThyLord/Voxel-Core/wiki/VoxelObject) in-engine, offering a variety of tools and features.

- Raw data, able to handle raw voxel data, or [VoxelSet](https://github.com/ClarkThyLord/Voxel-Core/wiki/VoxelSet) IDs when appropriate
- Individual or area operations
- Palettes, a primary and secondary palette
	- Color, when a Voxel isn't set, it's the color of the voxel to use with operations
	- Voxel, the voxel to use with operations
- Tools, perform specific operations
	- Pan, move around the editor
	- Add, add voxels
	- Sub, erase voxels
	- Swap, replace voxels
	- Pick, select a voxel and set it as your current palette
	- Fill, swap a bunch of targeted voxels with selected palette
- Mirror, you're able to mirror operations over the x, y and z-axis
- Shortcut Keys, almost everything has it's appropriate shortcut key
- Undo and Redo all operations

# Usage
Simply add or select any single VoxelObject in the 3D Scene, and the VoxeEditor will appear in the bottom panel of the engine.

# [Example Video](https://youtu.be/CLgzs6Z6BhA)

[*Looking for detailed documentation of properties and functions?*](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/engine/VoxelEditor.engine.gd)