## Relevant tutorials

To get started quickly, walk through the scripts in the sub-directory 'Introduction' of the V4/tutorials folder. 

***

## ISET3d recipe
The most important ISET3d object is a rendering **recipe**, a Matlab class that has many different methods. The tutorial **t_piIntro** calls **piRecipeDefault** to read a very simple scene, the sphere, and return a recipe (**thisR**).

```
thisR = piRecipeDefault('scene name','sphere');
Read 1 materials
Reading C4D geometry information. 
```

The function piRecipeDefault('scene name','sphere') calls **piRead** to open the PBRT scene file called 'sphere'.  piRead parses the scene file contents and stores them in thisR.  

The listing of thisR shows its main slots, describing the camera (optics), sensor (film), rendering properties, and scene contents (assets, materials, lights, textures).  

```
>> thisR

thisR = 

  recipe with properties:

            camera: [1×1 struct]
           sampler: [1×1 struct]
              film: [1×1 struct]
            filter: [0×0 struct]
        integrator: [1×1 struct]
          renderer: []
            lookAt: [1×1 struct]
             scale: []
             world: {5×1 cell}
            lights: {1×0 cell}
    transformTimes: [0×0 struct]
         inputFile: '/Users/wandell/Documents/MATLAB/iset3d/data/V3/sphere/sphere.pbrt'
        outputFile: '/Users/wandell/Documents/MATLAB/iset3d/local/sphere/sphere.pbrt'
      renderedFile: ''
           version: 3
         materials: [1×1 struct]
          textures: [1×1 struct]
            assets: [1×1 tree]
          exporter: 'C4D'
             media: []
          metadata: []
         recipeVer: 2

>> 
```

In addition to storing parameters, the recipe class has many methods. The most important ones are the 'set' and 'get' methods, as in

```
thisR.get('parameter name')
thisR.set('parameter name',val)
```

This type of object-oriented programming makes the code relatively easy to read and modify.

## Writing a recipe

To render the scene, you write the recipe to disk using **piWrite**. By default the output file is placed in a 'local' directory of ISET3d.
```
piWrite(thisR);
```

## Rendering a recipe

**piRender** calls the PBRT Docker container to render the scene that is in ISET3d/local/
```
scene = piRender(thisR);
```

By default the piRender function returns the radiance (or irradiance if the recipe includes a lens) as well as a depth map.  These are in the format used by ISETCam (or ISETBio if you're using that instead).

You can view the scene and its parameters in a window using
```
sceneWindow(scene);
```
<p align="center">
<img src="https://github.com/iset/iset3d/wiki/images/workflow/sphere.png" width="600" >
</p>

This sequence of operations is used so often (write, render, show) that there is special function that bundles them
```
scene = piWRS(thisR);
```

That's it.   On to [ISET3d editing](ISET3d-editing).

