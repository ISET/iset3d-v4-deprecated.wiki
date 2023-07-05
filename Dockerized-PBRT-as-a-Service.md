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
*   Built images for pascal, tesla, volta, and ampere.

ISSUES:

*   ISET3d uses rsync to push the recipe & supporting files to the server. It relies on having a path
    such as ~/iset/iset3d-v4, available and writable. If you get a permission error it might be because
    the Docker daemon created the needed directory as root, so you'll need to chown it to yourself.

Windows-specific Note:

*   Requires wsl2 on Windows -- This seems reasonable since the Docker image is built for Linux and
    Docker on Windows runs a lot better with wsl2. Really we mostly just need rsync for the Matlab portion.
*   Requires that you have Linux VMs as the backend for Docker, and that you have Docker configured to use wsl2 (which it has been for a couple years 
    by default, but hasn't always been).