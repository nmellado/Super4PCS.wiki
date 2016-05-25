The Super4PCS library provides its own IO module, to load and save 3D point clouds and meshes. Two formats are now supported:
* Point-clouds: PTX, PLY,
* Meshes: OBJ.

Several improvements are planned, to support more file formats and header types (see [milestone](https://github.com/nmellado/Super4PCS/milestones/IO%20Improvements)). 

### PTX (added at [84d079e](http://github.com/nmellado/Super4PCS/commit/84d079e8ec0b2c79c82e167164d103ffb6e40f18))
[Cyclone pointcloud export](http://w3.leica-geosystems.com/kb/?guid=5532D590-114C-43CD-A55F-FE79E5937CB2) format, available only to **load** range maps as point-clouds.

Currently, the scanner position and the cloud transformations are ignored, and only the first range map is considered.
 
### PLY
The [PoLYgon file format](http://en.wikipedia.org/wiki/PLY_%28file_format%29) (.ply) is used to load/save **point-clouds** exclusively. Both ASCII and Binary encoding are supported, but ASCII encoding is in general preferred.

A limited set of property list is supported. Using other formats will **not** trigger any error, but will prevent the algorithm to find a solution.

The supported property lists are (any other property type will cause the program to run on wrong data!):
####Position only
    property float x
    property float y
    property float z

####Position + Normals
    property float x
    property float y
    property float z
    property float nx
    property float ny
    property float nz

####Position + Colors (RGB)
    property float x
    property float y
    property float z
    property uchar red
    property uchar green
    property uchar blue

####Position + Colors (RGBA)
    property float x
    property float y
    property float z
    property uchar red
    property uchar green
    property uchar blue
    property uchar alpha

####Position + Normals + Colors (RGB)
    property float x
    property float y
    property float z
    property float nx
    property float ny
    property float nz
    property uchar red
    property uchar green
    property uchar blue

####Position + Normals + Colors (RGBA)
    property float x
    property float y
    property float z
    property float nx
    property float ny
    property float nz
    property uchar red
    property uchar green
    property uchar blue
    property uchar alpha

### OBJ
[Wavefront OBJ](http://en.wikipedia.org/wiki/Wavefront_.obj_file) files are used to load/save meshes. 
Faces lists are required, and textures are supported (per-vertex color fetched from the texture).
 
