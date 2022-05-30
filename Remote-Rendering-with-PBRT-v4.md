This page explains how to configure ISET3d-V4 for remote execution. We refer to the user's machine as **Local** and the remote machine as **Remote**. We assume that the user has an account on Remote, and that Remote has the Docker containers installed to execute PBRT.  The necessary containers depend on the hardware on Remote, as explained below.

## Overview

Rendering with ISET3d normally operates by reading a base PBRT scene file into a Matlab recipe, editing the recipe, and then writing out a modified version of the base scene into ISET3d/local.  When running locally, a Docker container mounts the local data and executes PBRT, and writes out the result in the local directory.

When running remotely, the data from the local directory are sync'd (rsync) to a directory on Remote.  The Docker container is executed on the remote machine.  Finally, the output is rsync'd back to the local directory on Local.  The reason for remote execution is to provide access to faster hardware (e.g., Nvidia GPUs) on the remote machine.

*   The user needs key-validated ssh access from Local to Remote (see how-to below). 
*   The user needs to be part of the docker group on Remote
*   The @dockerWrapper method may need to be modified to specify properties of the Remote machine, including
    *  PBRT Docker images installed on Remote.  
    *  User name and home directory

## Default rendering parameters

Individuals set default parameters for remote rendering using the Matlab 'pref' method. The defaults are stored in a variable 'docker'.  The basic look of 'docker' for one user is:

'''

\> getpref('docker')

ans = 

  struct with fields:

          verbosity: 0
         remoteUser: 'wandell'
       gpuRendering: 1
     remoteImageTag: 'latest'
           whichGPU: 0
          localRoot: '/mnt/c'
         remoteRoot: '/home/wandell'
        localRender: 0
      localImageTag: 'latest'
      remoteMachine: 'muxreconrt.stanford.edu'
        remoteImage: ''
      renderContext: 'remote-mux'
         localImage: ''
    localVolumePath: '/Users/wandell/Documents/MATLAB/iset3d-v4/local/'
'''

The method @dockerWrapper reads these defaults when executing remote or local rendering.

## Setting up the ssh key

You need to be able to issue the command 

```
ssh <username>@<machinename> 
```

and not get asked for a password. The ssh connects to the Docker daemon on the server and for the rsync of data files.

Many people who connect using ssh already have the first element of this - just a key.  So you don't need to do this, but in this example we did it told ssh-keygen not to overwrite what was there.

```
wandell % ssh-keygen 
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/wandell/.ssh/id_rsa): 
/Users/wandell/.ssh/id_rsa already exists.
Overwrite (y/n)? n
```

Then we need to copy the key for the machine we use.

```
wandell % ssh-copy-id wandell@<machine-name-here>
```

Windows Note: There isn't a simple ssh-copy-id on Windows, so something like this might be needed:

cat ~/.ssh/id_rsa.pub | ssh user@123.45.67.89 "cat >> ~/.ssh/authorized_keys" where user is your username (sometimes "root", or whatever you may have set up), and replace 123.45.67.89 with your machine / host / VPS's IP address.

If the directory .ssh is not yet created on the host machine, use this small variation:
cat ~/.ssh/id_rsa.pub | ssh user@123.45.56.78 "mkdir ~/.ssh; cat >> ~/.ssh/authorized_keys"

You will be asked for a password for that machine.  Ask Brian/Zheng/Dave for the machines we use.

## Useful commands

To get list of running containers:

`docker [--context <context-name>] ps `

To see what's up on your Nvidia GPUs:

`nvidia-smi`

To keep track of things on a remote server:

`ssh <remote-user>:<remote-server>`
`nvidia-smi -l`

Once you've created a dockerWrapper object, you can use its gpuStatus() method to check the status of the remote GPU:
```
% For Example:
renderPrefs = getpref('docker','renderString', {'gpuRendering', false});
ourDocker = dockerWrapper(renderPrefs{:});
[status, result] = ourDocker.gpuStatus();
```

There is also a class-level command to clean up the current remote docker context. You'll need to run it before changing your renderString preferences:
```
dockerWrapper.reset();
```
ISET3d-v4 will try and find the right docker container to use for piRender and dockerWrapper.render, but in case you need to find one yourself:

## Existing Docker images for pbrt with GPU support:

camerasimulation/pbrt-v4-gpu-t4 (for Zhenyi's cloud machine)  
digitalprodev/pbrt-v4-gpu-ampere-bg (for the UPenn machine)

digitalprodev/pbrt-v4-gpu-mux (for the Vistalab machine)  
...

## Usage Notes:

Also, while more than one client can render on a GPU at the same time, Nvidia GPUs don't page out memory for the non-running containers. So the total size (in GPU RAM) of the scenes being rendered can't exceed the size of the GPU's RAM. The nvidia-smi command will give you information about what is currently loaded and how much RAM it consumes.