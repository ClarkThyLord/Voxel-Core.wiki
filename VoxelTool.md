# About
VoxelTool is used to construct voxel Meshes using provided voxel data and VoxelSet.

Using VoxelTool you can create custom voxel content without using VoxelObjects.

**Note:** *VoxelTool is declared with `class_name VoxelTool`, which means that while Voxel-Core is active, you can access VoxelTool from anywhere without having to load it.*

# Usage
```gdscript
var node := MeshInstance.new()
var vt := VoxelTool.new()
var voxel := Voxel.uvd(Vector2(3, 2), {}, Color.green)

vt.begin([VoxelSet], true)

for face in Voxel.Faces:
   vt.add_face(voxel, face, Vector3.ZERO)

node.mesh = vt.commit()
```

# [Source Code](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/classes/VoxelTool.gd)