### Operating systems

ISET3D-v4 has been tested on Ubuntu/Linux, MacOS, and Windows 10 and 11.

### Required

To get ready for ISET3d-v4 you need three things.  

1. MATLAB, along with the image processing, signal processing, and parallel computing toolboxes.

2. Docker (typically pre-installed on Mac & Linux, but needs to be downloaded on Windows).

3. The default Docker image. It should be pull automatically when needed, but just in case you can get also get it manually using:
    `docker pull camerasimulation/pbrt-v4-cpu`

Then you should be able to pull this repo, add it to your MATLAB path, and begin working. Typically it is also used in conjunction with either ISETCam or ISETBio.

#### ISETCam or ISETBio
We use ISET3d with ISETCam (for engineers working with cameras) or ISETBio (for scientists and engineers working with human vision).

ISETCam is downloaded using: `git clone http://github.com/ISET/isetcam.git`

ISETBio is downloaded using: `git clone https://github.com/isetbio/isetbio.git`

NOTE: ISET3d will not run when both are on your path. You can determine which is on your path using the ISET3d routine _ieCamOrBio_.

### Making use of GPU Support

ISET3d-v4 can make use of PBRT-v4's GPU support under certain conditions:

1. You'll need access to an Nvidia GPU with Compute Capability 6.0 or higher (local or remote)

2. You'll need to [make sure that there is an ISET3d-v4 Docker image for it](Docker-GPU)

3. Follow the [setup instructions here](Remote-Rendering-with-PBRT-v4) 

NOTE: GPU support is still quite new and has only been tested on a couple different GPUs. 

# Optional 

### ISETLens
The [ISETLens](https://github.com/ISET/isetlens/wiki) toolbox is used from time-to-time in ISET3d to visualize and edit lenses. The toolbox is not used often or required for most things. But it is often useful for understanding.

### Lightfield Toolbox

Donald Dansereau has written a very useful [Lightfield Toolbox for Matlab](https://github.com/doda42/LFToolbox).  We are organizing our data to take advantage of Donald's work, and we typically clone his repository into the external/ directory.  We suggest that you use Donald's directory rather than the one placed on github by [Hazirbas](https://github.com/hazirbas).








