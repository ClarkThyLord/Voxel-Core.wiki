# What does Voxel-Core offer?

## Features:

In-Engine VoxelEditor,

Imports, 

## Classes:

VoxelObject, inherits MeshInstance, is an improvised abstract class that is not intended to be instantiated, it provides a set of properties and virtual methods which normalize objects that visualize voxels, some who inherit it are: VoxelMesh

VoxelMesh, inherits VoxelObject, it can be considered the most basic visualizer of voxels, can be used to display

VoxelEditor, is an improvised abstract class that is not intended to be instantiated, it provides a set of properties and virtual methods which systematize the VoxelObject editing process, the in-engine editor inherits this class.