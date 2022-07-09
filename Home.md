
**Beginning January 15, 2022, ISET3d development moved to PBRT Version 4 with GPU support**

Currently the Wiki pages are mostly a clone of the V3 versions (ISET3d-v3), so they have a lot of old information, but we're working on bringing them up to date. Please feel free to chip in.

NOTE: We are currently working actively on the 'dev' branch, so if you have an issue getting something to run using the master branch, it is worth doing a checkout of the dev branch to try it.

***

The **ISET3d** repository allows Matlab users to render PBRT V4 files into **ISETCam** (or **ISETBio**) scenes and optical images.  As an example here is a synthetic image rendered using ISET3d:

<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/drivingScene.png" width="500" height="281">
</p>

We are developing this toolbox to enable vision scientists and engineers to work with quantitative graphics methods, starting by specifying three-dimensional scenes with physical units. Further, because these scenes are synthetic they can be labeled precisely and accurately, and thus be used for machine learning applications. 

ISET3d provides the ability to create physically-realistic complex scenes -- with labels -- that accurately represent natural scene properties (illumination, surface reflectance, multiple bounces) which we hope will advance science and engineering. 

ISET3d is fully integrated with [ISETCam](https://github.com/isetcam/isetcam/wiki) and [ISETBio](https://github.com/isetbio/isetbio/wiki). 
A goal of the whole ISET software collection, just as with PBRT, is for the code to make the ideas clear. Computational efficiency is valuable, but a secondary concern.  

[NOTE: Please let us know if you have a clearer way to implement an idea, or please propose a clarifying comment in the code or wiki. Double thanks if you can speed up a calculation and still keep it clear!]

We assume that **ISET3d** will be used as a toolbox (library) placed on a user's Matlab path. Users should keep their projects in a separate directory or GitHub repository. 

## Docker

ISET3d ray traces using code based on Matt Pharr's PBRT V4 (Physical based ray tracing). Our modifications are encapsulated in a Docker image that can be launched as a container. The Docker image can run on some modern GPUs.  To do so requires an image generated for a specific Nvidia GPU architecture (e.g. Pascal, Turing, Volta, or Ampere).  See the tab at the right for more instructions.

## Workflow

The **ISET3d** function **piRead** reads a PBRT scene file, and parses the contents into a Matlab class we call a **recipe**.  The user can adjust the recipe properties using **recipe.set()** to specify how the scene will be rendered. This includes specifying the spatial resolution, number of rays per pixel, the multi-element optics, material properties, and the positions of objects. 

When the user is finished editing the recipe, we use **piWrite** to create an updated version of the PBRT files.  By default, these are written out into the iset3d/local folder. 

The **piRender** function calls a docker image to render the PBRT files. Rendering options include generating (a) the radiance or irradiance, (b) the depth map, and (c) pixel-by-pixel labels for the material or object.  Typically, we show the rendered data in an ISETCam (or ISETBio) window invoking sceneWindow() or a lens is specified, oiWindow().

The series of functions - write, render, show - is invoked very frequently.  We often use the function **piWRS(recipe)** to call the series of functions.

## ISETCam/Bio integration

When the recipe specifies pinhole optics, piRender returns the spectral radiance of a scene. If the recipe specifies a lens, the pRender output is the spectral irradiance at the surface of the sensor (aka film). The radiance and irradiance formats are those used by ISETBio and ISETCam (scene and optical image). 

## Tutorials

* [t_piIntro.html](https://htmlpreview.github.io/?https://github.com/ISET/iset3d/blob/main/tutorials/introduction/t_piIntro.html)
* [t_assets.html](https://htmlpreview.github.io/?https://github.com/ISET/iset3d/blob/main/tutorials/assets/t_assets.html)
* [t_materials.html](https://htmlpreview.github.io/?https://github.com/ISET/iset3d/blob/main/tutorials/materials/t_materials.html)

## Function naming Convention

We use the prefix pi<X> for functions in this repository. The two letters refer to **P**BRT and **I**SET. (The original name of this repository was pbrt2iset). This prefix acts as an informal version of a namespace.

### Ongoing activities

* December 2020 - We are using PBRT Version 3 as the default throughout ISET3d.  We no longer support the V2 legacy functions.   
* April 2021 - We reorganized the representation of graphics assets (objects and transformations) into a tree.
* October 2021 - Led by Zhenyi Liu, we are moving from PBRT V3 to PBRT V4. We have a working version of that implementation;  our current research still uses V3. 
* December, 2021 - We are working on remote rendering support using Nvidia GPUs and PBRT V4. Currently this work in progress is in the dockerDev branch of ISET3d-v4
* January, 2022 - Our default has been moved to pbrt v4. It can now be run locally or remotely, and on either a CPU or a Compute Capability 6 or better Nvidia GPU -- IF you have a Docker image built for that architecture.


