## How to render using human eye models

There is now a working human eye model inside of PBRT V4.  The code is only implemented for the CPU. But the code is present in the 'latest' tagged PBRT V4.

Example scripts for running three human eye models have been checked, and will continue to be tested.  

* t_eyeNavarro
* t_eyeArizona
* t_eyeLeGrand

These models only execute on the CPU.  We hope to implement a GPU version.

To run with the CPU, you can set the dockerWrapper object this way:

```
humanD = dockerWrapper.humanEyeDocker;
```

Using a sceneEye object from ISETBio to render, specify the docker wrapper

```
scene = thisSE.piWRS('docker wrapper',humanD);
```



