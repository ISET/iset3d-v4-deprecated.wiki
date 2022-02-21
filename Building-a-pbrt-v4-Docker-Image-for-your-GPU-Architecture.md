## Monsters, Ahoy!

We hope that almost all users can take advantage of a pbrt-v4-gpu Docker container that has already been built. Our assumption is that a single container can serve all GPUs of an architecture (Kepler, Pascal, Tesla, Volta, and Ampere (??)). But if you are in the unenviable position of needing to create a Docker container for your GPU, here are our notes on what has worked so far. This adventure isn't for the faint of heart, unfortunately.

## Requirements:

*   Nvidia GPU with compute capability of at least 5.3 (might even need 6.0+, but not sure)  
    (needed for Optix 7.2+, and for half-precision math support)
*   Linux/Ubuntu 20.04LTS (not a hard requirement, but the only one we've tested)
*   Python 3
*   Docker & docker.io (tyically via sudo apt get) -- Make sure and add yourself to the Docker group

```
sudo groupadd docker (might already have been created)
sudo usermod -aG docker $USER
newgrp docker
```

Test via:

```
Docker run hello-world
```

## Verify your Build Environment

You need a gcc, g++, etc. that support C++ 17. Version 9.3 that ships with Ubuntu 20.04 should work.

## Getting Started:

For simplicity, we recommend creating a dedicated 'iset' directory, unless you already have one you can use. You can then change to that directory and work through the steps we outline here:

*   Clone isetcam

```
git clone https://github.com/iset/isetcam
```

*   Clone iset3d-v4

```
git clone https://github.com/iset/iset3d-v4
```

*   Checkout the Dev branch of iset3d-v4 -- it includes a docker/build/gpu sub-directory already
*   cd to docker/build/gpu
*   [MIGHT NOT BE NEEDED?] Clone Spectral version of pbrt-v4 into that folder

```
git clone --recursive https://github.com/scienstanford/pbrt-v4 
```

## Setting Up the Nvidia Environment:

This gets pretty tricky and isn't for the faint of heart.

*   We've primarily tested with the 470.57 and 470.103  drivers for Linux from Nvidia with CUDA & CUDA toolkit 11.4
*   We've also built from driver 510 with CUDA 11.6, but only on a dev machine.

Some of those are not the current version, so you need to dig them up. 

*   For the Nvidia drivers, you should be able to select them from the Software/Additional Drivers app of your Ubuntu distribution. If not, you'll need to download and install from the Nvidia site.
*   CUDA 11.4 is not the current version any more. A newer version might work, but would require a newer driver, which causes other complications. You can find the archived version of CUDA 11.4.1 using:

```
wget https://developer.download.nvidia.com/compute/cuda/11.4.1/local_installers/cuda_11.4.1_470.57.02_linux.run
chmod +x cuda_11.4.1_470.57.02_linux.run
sudo ./cuda_11.4.1_470.57.02_linux.run
```

Note: This will likely complain that you already have cuda & a driver installed. This is one of the 'monster-ridden' areas. ... By default you usually have package installed drivers that you need to un-install first. Here is a thread that might help: [apt - Ubuntu 18.10 : How can I install a specific NVIDIA drivers version? - Ask Ubuntu](https://askubuntu.com/questions/1097433/ubuntu-18-10-how-can-i-install-a-specific-nvidia-drivers-version)

### Set Docker to Nvidia Runtime

Install nvidia-container-runtime:

First, add the needed repo:

```
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) \
  && curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add - \
  && curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
```

Then, update your package list:

```
sudo apt-get update
```

`sudo apt-get install nvidia-container-runtime`

Edit/create the /etc/docker/daemon.json with content:

```
{
    "runtimes": {
        "nvidia": {
            "path": "/usr/bin/nvidia-container-runtime",
            "runtimeArgs": []
         } 
    },
    "default-runtime": "nvidia" 
}
```

Restart docker daemon:

`sudo systemctl restart docker`

## Setting up Optix

We've only tested with Nvidia Optix 7.2 and 7.3, which you can download from their developer site (although it may require you signing up for a developer account): [NVIDIA OptiX™ Legacy Downloads | NVIDIA Developer](https://developer.nvidia.com/designworks/optix/downloads/legacy).

You can then place the un-zipped Optix release in your pbrt-v4 folder. Building requires a cmake process.

Even once made there can be some wrinkles, per this note from the pbrt-v4 Readme: The build scripts automatically attempt to find a CUDA compiler, looking in the usual places; the cmake output will indicate whether it was successful. It is necessary to manually set the cmake `PBRT_OPTIX7_PATH` configuration option to point at an OptiX installation.

## Getting the Correct Version of OpenEXR

```
% Use this version openexr2.5.3:
%
wget https://github.com/AcademySoftwareFoundation/openexr/archive/refs/tags/v2.5.3.zip
unzip openexr-2.5.3.zip % (or it may have downloaded as v.2.5.3.zip)

%% This might not be needed any more as it might get done in the Dockerfile!
cd openexr-2.5.3
% To install, download and unzip and in a terminal run
mkdir build
cd build
cmake ../
make
sudo make install
```

## Building the Docker Image:

Use the Dockerfile_<GPUARCH> & build_<GPUARCH>.sh from the iset3d-v4 repo that are in the build folder

Running "sh ./build_<GPUARCH>.sh" should invoke the baseline Docker image context and compile the CUDA Architecture-specific portions.

## Other Notes:

We have had no luck building a GPU version under Windows, and so far have not been able to use a pbrt-v4-gpu Linux container under WSL2.


# BELOW ARE TASKS THAT I EITHER THOUGHT WERE NEEDED, OR WERE NEEDED WHEN BUILDING WITH OLDER VERSIONS OF the DOCKERFILE & BASE CONTAINER

They're (hopefully) only here in case they pop up again.

## LEGACY: Build a Custom Version of assimp

This is now part of the Dockerfile, so these instructions are here "just in case."

Build assimp from source using:

`git clone https://github.com/Zhenyi-Liu/assimp.git`

To build the binaries: Change to the assimp directory and install using:

```
`mkdir build`
`cd build`
`cmake ..`
`make`
`make install`
```

## `LEGACY: Update to v10 build system`

This is something I tried when getting compiler crashes, but not clear it helped. The Docker Ubuntu image seems to use v9 anyway!

You can check to see if you have gcc & g++ v10 or later using:

```
sudo apt-get update
apt list libstdc++-10*
apt list gcc-10*
apt list g++-10*
```

If you do not find the packages, you might need to run the following commands to add the Ubuntu Toolchain repository:

```
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt-get update
```

Once updated the apt, you can install them with the following command:

```
sudo apt install gcc-10 gcc-10-base gcc-10-doc g++-10
sudo apt install libstdc++-10-dev libstdc++-10-doc 
```

After they are installed, you'll also need to make the new versions the default version. For reference, the steps are available here: [How to switch between multiple GCC and G++ compiler versions on Ubuntu 20.04 LTS Focal Fossa - Linux Tutorials - Learn Linux Configuration](https://linuxconfig.org/how-to-switch-between-multiple-gcc-and-g-compiler-versions-on-ubuntu-20-04-lts-focal-fossa)

N.B: I noticed that this doesn't update cpp. Testing whether that matters.

## LEGACY? Verify or Install GSL (GNU Scientific Library)

Needed by our version of pbrt, but is now installed inside the Dockerfile

```
sudo apt-get install libgsl-dev
```