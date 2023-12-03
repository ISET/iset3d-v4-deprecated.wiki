
For large scenes the resources - including textures, materials, skymaps, and geometry files - can be sizable. Repeatedly moving the resources from client to server is inefficient.  It is also unnecessary because these resources do not typically change between renders.

Rather, what changes are the main .pbrt files (scene, geometry, and materials). These are files the files that change as we manipulate the recipe to change object positions, lighting, and material properties.

To avoid the excessive transfer of files, we implemented a system in which the resource files from most scenes are stored on the remote server. The specific resource files are specified by an include statement in one of the main files. The resources are kept in one of several subdirectories relative to the main files. During remote rendering, the main files are copied to the server. The resource files are expected to be on the remote computer in the appropriate subdirectories. The Docker container mounts the remote directories and executes pbrt on the main files.  The include statements bring in the resource files. Thus, we only copy the small set of main files to the server each time we render. We do not copy the resources because they are already there.

This means that the resources from many different scenes are stored in the remote server directories. There are many reusable assets on the remote machine.  (BW is worried about name overlaps between different scenes).

A preference setting named remoteResources has been added to dockerWrapper to enable this functionality. This flag is true, by default.  The user can set the preference to false, and a user-specific preference for this flag can be stored in the Matlab setpref.
