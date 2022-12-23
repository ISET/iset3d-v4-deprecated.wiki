## How to render using human eye models

There is now a working human eye model inside of PBRT V4.  The code is only implemented for the CPU. But the code is present in the 'latest' tagged PBRT V4.

Example scripts for running two of the models have been checked, and will continue to be tested.  

* t_eyeNavarro
* t_eyeArizona

To execute with the CPU rather than the GPU version, set the dockerWrapper object this way:

```
thisDWrapper = dockerWrapper;
thisDWrapper.remoteCPUImage = 'digitalprodev/pbrt-v4-cpu';
thisDWrapper.gpuRendering = 0;
```

And then when you use a sceneEye object to render you can specify the docker wrapper

```
scene = thisSE.render('docker wrapper',thisDWrapper);
```


