
For large scenes the resources - including textures, materials, skymaps, and geometry files - can be sizable. Scenes are typically rendered many times, and these resources do not typically change between renders. Repeatedly copying the same resources from client to server is inefficient. 

The he main PBRT files (scene, geometry, and materials) do change. These files are changed as we manipulate the ISET recipe to control object positions, camera position, lighting, and material properties.

To avoid the repeated transfer of the resource files, on first usage we store the resource on the remote server. The resource files are specified by an include statement in one of the main files, and for this approach to work the resources must be stored in subdirectories with specific names (geometry, skymap, materials).  During remote rendering, the main files are copied to the server. The Docker container mounts the remote directories onto a subdirectories with these names and executes pbrt on the main files. This satisfies the include statement, from the main files, when they reference a resource file. This allopws us to only copy the main files to the server each time we render. We do not copy the resources because they are already there.

A consequence is that many resources from many different scenes are stored in the remote server directories. (BW is worried about name overlaps between different scenes).

A preference setting named remoteResources has been added to dockerWrapper to enable this functionality. This flag is true, by default.  The user can set the preference to false, and a user-specific preference for this flag can be stored in the Matlab setpref.
