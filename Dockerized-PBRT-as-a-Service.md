The Docker image for pbrt-v4-gpu(\*) is over 8GB, largely due to the Nivida layers. The startup time on our Remote machine is about 20 seconds. To avoid spending this time on each render, we launch the user's image as a persistent container that can be called via "docker exec".  This enables the user to run PBRT multiple times from the same image.

To do this, we have undertaken the following:

*   Add a non-ending task to the pbrt docker container, to prevent it from ending
*   Give the container a per-user container name, so it can be called again by that user
*   Uplevel the volume mounts so that all of iset3d-v4/local is mounted, making a single container usable for multiple scenes
*   Add a @dockerWrapper class with methods that will start a GPU container based on current GPU architecture and availability
    * as well as fall back to CPU rendering when no adequate GPU is found
    * replace the "guts" of piRender and its calls to piRunCommand with a .render() function
    * (separately) wrap appropriate paths with dockerWrapper.pathToLinux() for the Windows case.
    * Various not-quite-documented ways for generating a Docker image that can be accessed remotely.

ISSUES:

*   Probably quite a few rough-edges
*   pbrt-v4-gpu in our docker image is very brittle when it comes to updating any nvidia software (ouch!)
