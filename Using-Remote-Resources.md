(currently in the dev-resources branch)

When rendering large scenes, the sheer size of the textures, materials, skymaps, and geometry files becomes large. If running a batch process on many scenes (like that needed for AI training or evaluation), the size is often prohibitive for client machines and for client/server bandwidth.

Fortunately, the top-level .pbrt files needed for scenes (and for 'assets' that are structured like scenes) are very small, and can be part of the github repository and added to the Matlab path. For example, the scenes included with ISET3d are located in <ISET3d>/data/scenes. 

By default, those scenes and other downloaded scenes, still have their textures, materials, skymap, and geometry files located in sub-directories underneath the main .pbrt file. When remote rendering, they are written by piWrite() to <ISET3d>/local, and then synced to the rendering server where the docker container runs pbrt on the full recipe.

However, as geometry and texture files, along with other re-usable assets, have continued to grow in size, we have implemented a way to make use of a copy that already resides on the rendering server, instead of having to copy over a new one.

To enable the use of remote resources, we have added 

[TBD Best way to do this. Per dockerWrapper, or a pref?a new preference -- setpref('docker','remoteResources', true) that relies on those resources already being on the rendering server.]

QUESTION: We copy local resources & add them to the /Resources on the server under what conditions?

TODO: Clarify where and how to specify where Resources should be located on the rendering server


There is also work on ISETAuto to build on this for Auto assets.