# About
VoxelObject, extends MeshInstance, is a makeshift interface class that is not intended to be instanced, it provides a set of properties and virtual methods that normalize objects used to display voxels. You can easily extend and create custom objects used to display voxels by creating classes that extend VoxelObject.

**Note:** *When modifying voxel content within VoxelObjects the mesh won't be updated until `update_mesh` is called.*

## [Source Code](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/classes/VoxelObject.gd)

# VoxelMesh
The most basic voxel visualization object, use for moderate amount of voxels.

**Note:** *VoxelMesh is declared with `class_name VoxelMesh`, which means that while Voxel-Core is active, you can access VoxelMesh from anywhere without having to load it.*

## [Source Code](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/classes/VoxelMesh.gd)