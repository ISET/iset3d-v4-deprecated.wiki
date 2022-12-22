## Relevant tutorials

* [**t_cameraLightField.mlx**](https://htmlpreview.github.io/?https://github.com/ISET/iset3d/blob/master/tutorials/camera/t_cameraLightField.html) - Illustrates how to build a light field camera with microlenses.
* [**Lightfield Tutorial Video**](https://youtu.be/4kVZOgUorRg) - A video walkthrough of the Lightfield Tutorial.

We can simulate light field cameras based on a microlens array with multiple pixels behind each microlens.  This relies on the omni camera model and special tools for adding a microlens array to the lens model.

***

**Note**: We updated the methods for combining a lens with a microlens array.  It now relies on this function.  How to set this up is described in the light field script t_cameraLightField (not the video) above.

```
[combinedLensFile, info] = piMicrolensInsert(uLens,iLens,...
    'n microlens',nMicrolens, 'offset method','linear', ...
    'max offset',maxMLXY);
```

