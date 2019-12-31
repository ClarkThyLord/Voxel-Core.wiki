# About
VoxelMesh, inherits [VoxelObject](https://github.com/ClarkThyLord/Voxel-Core/wiki/VoxelObject), it's considered the most basic visualizer of voxels.

**Tip:** *Use VoxelMesh when planning to model a moderate amount of voxels.*

# Example
## Loading data from a Vox(MagicaVoxel) file
```GDScript
var voxelobject := VoxelMesh.new()
voxelobject.set_voxels(Voxel.vox_to_voxels([File]))
add_child(voxelobject)
```

[*Looking for detailed documentation of properties and functions?*](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/src/VoxelMesh.gd)