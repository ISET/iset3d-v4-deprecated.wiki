PBRT is a Physically-Based Ray-Tracing program designed to transform 3D descriptions of scenes -- including objects, their materials and textures, and lights, into a ray-traced representation of the scene. 

The purpose of **ISET3d** is to enable the user to programmatically control how PBRT renders scenes from within Matlab. ISET3d relies heavily on the Recipe class. Recipes encapsulate PBRT scenes that have been read in, along with information about how they should be modified and then rendered through an optical system.

The ISET3d workflow is:

* Read a PBRT scene text file into an ISET3d recipe (piRead)
  [By convention we use the variable name **thisR** for the current recipe.]
* Inspect and edit the scene and rendering properties (thisR.set/get)
* Write the recipe into a set of PBRT scene files (piWrite)
* Render the files, returning ISETCam scene and oi structs that can include radiance, depth, labels, illumination (piRender)

The PBRT scene text file syntax and properties are readable and well-described in the [PBRT v3 Book](https://www.pbr-book.org/). 

### Limitations
PBRT scenes files created in the wild can be very complex. Parsing those files to transform their assets and rendering parameters into a recipe is not straightforward. At this moment we can read files that are exported from a [Cinema 4d](Cinema4d) plugin which is part of the PBRT distribution, as well as files that are exported from [Blender](Blender). 

We are working on continuing to expand the range of PBRT scenes we are able to read into recipes.

## Reading

ISET3d processing starts by reading a scene file (in text format) using **piRead**, returning a recipe (@Recipe) that contains the information needed to render the PBRT output files. ISET3d methods are then used to edit the recipe, including adjusting the rendering, geometry, material, and lighting parameters.

The syntax of PBRT scenes is specified in the PBRT book. A simple PBRT scene file is **ISET3d/data/V4/sphere/sphere.pbrt**. 

```
# Example PBRT code

Transform [ 1 0 0 0 0 1 0 0 0 0 1 0 0 0 500 1  ]
Camera "perspective"
    "float lensradius" [ 0 ]
    "float focaldistance" [ 2000 ]
    "float fov" [ 72.45731 ]
Sampler "halton"
    "integer pixelsamples" [ 32 ]
Film "rgb"
    "integer yresolution" [ 720 ]
    "integer xresolution" [ 1280 ]
    "string filename" [ "sphere.exr" ]
Integrator "path"
    "integer maxdepth" [ 1 ]
    "integer maxdepth" [ 5 ]


WorldBegin
Include "sphere_materials.pbrt"
Include "sphere_geometry.pbrt"

```

This scene file contains information about the camera, rendering, and film. The file also Includes auxiliary files describing the assets (sphere_geometry), materials and textures (sphere_materials).  Sometimes there is an Include about lights.  The Include files contain information that can be very large (geometry) or information that applies to the whole scene (materials, textures, and lights).

## Editing
ISET3d stores the information from the PBRT scene files in a Matlab class we call a **recipe**. The [Quick Start](https://github.com/ISET/iset3d/wiki/ISET3d-Quick-Start) and related workflow sections provide information about how you can inspect and edit the recipe parameters.  We are trying to make all edits available via the thisR.set and thisR.get methods.

## Writing

The function **piWrite** creates new versions of the original PBRT files with the modified parameters.  These files are usually written out in the ISET3d local/ directory. These files will be rendered.  

## Rendering
The modified PBRT files in the ISET3d/local directory are rendered by **piRender**.  The piRender parameters specify the data to be returned, which can include radiance or irradiance, a depth map, and metadata labels about the scene objects and materials. 

If the recipe includes a lens, then the returned data are irradiance in the format of an ISETCam optical image (oi).  If the recipe specifies a pinhole, then the returned data are radiance in the format of an ISETCam scene (scene).

Over time [the scenes we create](https://scarlet.stanford.edu/~brian/papers/ise/2019-EI-Automotive-Cameras.pdf) have become increasingly elaborate.  In addition to expanding the set of PBRT scenes we can read, we are also working towards building a database of graphics assets and related resources for experimental testing.  Here is an example of a fairly complicated scene rendered using ISET3d.

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/drivingScene2.png" width="500" height="281">
</p>

