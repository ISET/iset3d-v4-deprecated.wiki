\## NOTE: Some of this is still tied to iset3d-v3, so caveat emptor.   

\[WORK IN PROGRESS, so this is just nooding\]

Ray tracing describes how rays from a light source interact with the objects in a scene. There are important differences in these interactions that depend on the object's material - just consider the difference between glass, a mirror, and wood. Thus, the ray tracing software is guided by a model of the object's material.

In many cases the object surface has a texture pattern, rather than being a solid material.

ISET3d represents the material properties of object by following the PBRT material models. Each of these models has multiple parameters. The combination of choosing a model and setting the parameters produces a variety of visual effects. This page is an overview, and we will add more examples in other pages.

PBRT has many built-in classes of materials you can use and customize, or you create your own. We have developed, and continue to expand, a library of both common and interesting materials you can add to your scene via piMaterialsInsert(\<recipe>). We cover it in the t\_piIntro\_MaterialsInsert tutorial script.

We demonstrate the creation of several different materials as well as setting and using their property values in the tutorial livescript: tls\_materials.mlx.

....

\[Types of Reflections, although that is also in another page\]

\[Categories of materials\]

(Uber, ...)