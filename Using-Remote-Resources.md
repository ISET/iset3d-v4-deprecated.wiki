(currently in the dev-resources branch)

When rendering large scenes, the sheer size of the textures, materials, skymaps, and geometry files becomes large. If running a batch process on many scenes (like that needed for AI training or evaluation), the size is often prohibitive for client machines and for client/server bandwidth.

To address that, we have added a new preference -- setpref('docker','remoteResources', true) that relies on those resources already being on the rendering server.
