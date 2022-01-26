* s_metadataExamples.m  - illustrate how to calculate pixel-level metadata

***

There are applications, say machine-learning, in which we want to label the image content.  We have modified PBRT to be able to return pixel-wise labels of certain parameters at each pixel.  In **iset3d** these labels (also called metadata) can be returned using the *piRender* function has a key/value parameter 'renderType'.  Setting this parameter selects a specific type of label (metadata) at each pixel.

At present, the there are four 'renderType' values 

    {'depth','mesh','material','coordinates'}

In this case, the return is an image with numerical values of the metadata at each pixel. 

**NOTE: With pbrt-v4, typically we are returned either a Scene or an OI, so the depthmap is a slot in the returned object (struct). Depth is mostly working, but mesh and material aren't implemented as of January 25, 2022.**

Example calls for the metadata types are
```
depthImage    = piRender(thisR,'renderType','depth'); % This just returns a 2D image
meshImage     = piRender(thisR,'renderType','mesh'); % This just returns a 2D image
materialImage = piRender(thisR,'renderType','material'); % This just returns a 2D image
```
The 'coordinates' type is only implemented for PBRT-V3 at present. Unlike the previous types, it returns a 3D data structure (width x height x 3), where the first channel corresponds to the x-coordinates of the ray intersection, the second channel the y-coordinates, and the third channel the z-coordinates. 
```
coordImage = piRender(thisR,'renderType','coordinates'); 

```

## Example
The *s_metadataExamples.m* script computes the different types of metadata. You can try it with several scenes. This code segment creates the material metadata image.

```
ieInit;
if ~piDockerExists, piDockerConfig; end
fname = fullfile(piRootPath,'data','NumbersAtDepth','numbersAtDepth.pbrt');
thisR.set('camera','pinhole');

% Write out the recipe
[p,n,e] = fileparts(fname); 
thisR.set('outputFile',fullfile(piRootPath,'local',[n,e]));
piWrite(thisR);

% A 2D image whose integer values are the material index at each pixel
matImage = piRender(thisR,'renderType','material'); 

vcNewGraphWin;
imagesc(matImage); axis image;
title('Material'); colorbar;
```

The scene radiance, materials, mesh and data images are below.
<p align="center">
<img src="https://github.com/isetcam/iset3d/wiki/images/metadataScene.png" width="250" height="250">
<img src="https://github.com/isetcam/iset3d/wiki/images/metadataMaterial.png" width="250" height="250">
<img src="https://github.com/isetcam/iset3d/wiki/images/metadataMesh.png" width="250" height="250">
<img src="https://github.com/isetcam/iset3d/wiki/images/metadataDepth.png" width="250" height="250">
</p>

