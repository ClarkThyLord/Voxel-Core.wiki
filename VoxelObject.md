# About
VoxelObject, inherits [MeshInstance](https://docs.godotengine.org/en/latest/classes/class_meshinstance.html), is an improvised abstract class that is not intended to be instanced, it provides a set of properties and virtual methods which normalize objects that visualize voxels, some who inherit it are: [VoxelMesh](https://github.com/ClarkThyLord/Voxel-Core/wiki/VoxelMesh)

When modifying the voxel data, you will have the option to call on a update in each modification or, once all the modifications have been made, you can call `update` yourself; the latter is preferred. Once `update` is called, the mesh will be generated, and if set accordingly, so will the [StaticBody](https://docs.godotengine.org/en/latest/classes/class_staticbody.html).

- MeshType, type of mesh to genereate
	- Naive/Culled, fast but mildly optimized, draws all visible faces
	- Greedy, slow but greatly optimized, joins and reduces all possible faces and vertices
- UVMapping, when active UV mapping shall take place according to voxel data
- BuildStaticBody, when active a StaticBody will be added and maintained

# VoxelMesh

**Tip:** *If you plan to create your own VoxelObject, be sure to inherit this class to use other Voxel-Core features.*

[*Looking for detailed documentation of properties and functions?*](https://github.com/ClarkThyLord/Voxel-Core/blob/master/addons/Voxel-Core/src/VoxelObject.gd)