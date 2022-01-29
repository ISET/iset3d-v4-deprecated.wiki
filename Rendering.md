Once a recipe is fully defined, we use piWrite() and piRender() to create the scene or optical image. 

There is also a handy "macro" piWRS(<recipe>) that writes out the recipe object, renders it using pbrt, and then displays it in the appropriate window (scene or oi). The type of result is determined by whether the camera used to render includes a lens. If it does, then the return value is an oi (an optical image of the scene displayed through the lens). If there is no lens (e.g. a pinhole/perspective camera), then the returned value is a scene object.

## Notes

Some computational notes might go here.  For example, here is the HTML summary of a live script that includes the rendering noise analysis

*  [tls_renderingNoise.mlx](https://htmlpreview.github.io/?https://github.com/ISET/iset3d-v4/blob/dev/scripts/renderingnoise/tls_renderingNoise.html)

***

## Radiance

## Irradiance

## Depth

## Metadata

Link to here.
[Advanced rendering](Rendering-advanced)
