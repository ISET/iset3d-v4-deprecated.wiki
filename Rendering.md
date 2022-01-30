In many ways, rendering is at the center of the 3D version of ISET. A recipe, that includes descriptions of objects, materials, lights, cameras, textures, and a set of instructions, is turned into a multi-channel (.exr) output that can include scene radiance, irradiance at the film plane, depth information, object labels, and other metadata. Combining ISET3d-v4 with a customized version of pbrt-v4 means that radiance and irradiance can be calculated per wavelength band, and that irradiance calculations include a sophisticated optics model. The good news is that all this "under the hood" power is relatively easy to access.

## Rendering a Recipe

Once a recipe is fully defined, we use piWrite() and piRender() to create the scene or optical image. 

There is also a handy "macro" piWRS(<recipe>) that writes out the recipe object, renders it using pbrt, and then displays it in the appropriate window (scene or oi). The type of result is determined by whether the camera used to render includes a lens. If it does, then the return value is an oi (an optical image of the scene displayed through the lens). If there is no lens (e.g. a pinhole/perspective camera), then the returned value is a scene object.

## Notes

Some computational notes might go here.  For example, here is the HTML summary of a live script that includes the rendering noise analysis

*  [tls_renderingNoise.mlx](https://htmlpreview.github.io/?https://github.com/ISET/iset3d-v4/blob/dev/scripts/renderingnoise/tls_renderingNoise.html)

***
The type of object and data returned by piRender() is determined based on the 'render type' parameter, and whether or not you are using an 'omni' camera with a lens.

## Radiance

By default the scene's Radiance is returned as part of a scene object. e.g. 'render type', 'radiance'.

## Irradiance

If your recipe includes a camera with non-pinhole optics, then an oi object is returned with the irradiance falling on the film plane.

## Depth

If you also want a depthmap of the scene, 'filmtype', {'radiance', 'depth'} will populate a depthmap in the returned object, if depth information is available. In v4, depth, along with radiance, is returned by default.

`t_piIntro_Chess` provides an example of rendering both radiance and depth for a scene

## Metadata

There are other types of metadata (like object labels) that we will be able to retrieve in future, but that haven't been implemented yet.

Link to here.
[Advanced rendering](Rendering-advanced)
