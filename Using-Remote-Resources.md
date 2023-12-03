
In ISET3d, we separate the files for a PBRT rendering into two types.  There are the main files that describe the scene, geometrical assets, and materials.  These files have names such as kitchen.pbrt, kitchen_geometry.pbrt, and kitchen_materials.pbrt. These files usually have Include statement that refer to resource files.  These files describe the meshes, materials, and skymaps.

Large scenes often have many sizable resource files (e.g., many cars, trees, roads). Scenes are typically rendered many times (say as we move the camera). The main PBRT files do change as we manipulate the ISET recipe to control object positions, camera position, lighting, and material properties. But the resource files do not typically change. Repeatedly copying the resources from client to server is slow. To avoid the repeated transfer of resource files, on first usage we store the resource file on the remote server. 

The system works as follows.  The resource files are specified by an include statement in one of the main files. The resources are stored in subdirectories with one of a few specific names (geometry, skymap, materials).  During remote rendering, the main files are copied to the server. The Docker container that executes on the remote server mounts the remote directories onto a subdirectories with these names.  It runs pbrt on the main files, and mount satisfies the include statement that references a resource file. 

A consequence is that many resources from many different scenes are stored in the remote server directories. (BW is worried about name overlaps between different scenes).

A preference setting named remoteResources has been added to dockerWrapper to enable this functionality. This flag is true, by default.  The user can set the preference to false, and a user-specific preference for this flag can be stored in the Matlab setpref.
