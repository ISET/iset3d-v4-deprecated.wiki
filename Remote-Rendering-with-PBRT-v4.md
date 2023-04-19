This page explains how to configure ISET3d-V4 for remote execution. The reason for remote execution is to provide access to faster hardware (e.g., Nvidia GPUs) on the remote machine. We refer to the user's machine as **Local** and the remote machine as **Remote**. 

## Overview

Rendering with ISET3d normally operates by reading a base PBRT scene file into a Matlab recipe, editing the recipe, and then writing out a modified version of the base scene into ISET3d/local.  When running locally, a Docker container mounts the local data and executes PBRT, and writes out the result in the local directory.

To run remotely, we rsync the local directory to the user's account on Remote.  The relevant Docker image on Remote mounts this directory and executes.  We then rsync the result back to the local directory on Local. For remote rendering to work requires several permissions.

*   The user account information must be specified,
*   The user needs key-validated ssh access from Local to Remote (see how-to below),
*   The user needs to be part of the docker group on Remote,
*   The @dockerWrapper method must specify the PBRT Docker images installed on Remote.

## Storing the remote rendering parameters

Individuals set default parameters for remote rendering using the Matlab 'pref' method. The defaults are stored in a Matlab preference variable 'docker'.  An example of the 'docker' remote rendering parameters for one user is:

```
>> getpref('docker')

ans = 

  struct with fields:

       gpuRendering: 1
        localRender: 0
    remoteResources: 1
      renderContext: 'remote-mux'
      remoteMachine: 'muxreconrt.stanford.edu'
        remoteImage: 'digitalprodev/pbrt-v4-gpu-ampere-mux'
           whichGPU: 0
          verbosity: 1
     defaultContext: 'default'
         localImage: ''
         remoteUser: ''
         remoteRoot: '~'
    localVolumePath: '/Users/wandell/Documents/MATLAB/iset3d-v4/local'
          localRoot: ''

```

These parameters answer the questions about how to execute on Remote.  The parameters include the user's account, the user's home directory, and the name of the machine.  The @dockerWrapper class already contains the names of the relevant docker images on Remote, so these are not stored explicitly in the prefs.  There is a slot for the remoteImage, however, for special cases.

The @dockerWrapper methods reads these parameters from the Matlab preference setting, which is stored across sessions, when @dockerWrapper creates an instance.

## Setting up the ssh key

On your local computer, you need to be able to issue the command 

```
ssh <username>@<remote-machine-name-here>
```

and get logged in to <machinename> without being asked for a password. ISET3d uses the ssh to connect you to the server for rsync of data files and for running the Docker with PBRT.

Many people who connect using ssh already have the first element of this - just a key.  In that case you don't need to do this step. But if not, then you should generate a key.

In this example we assume you do not have a key on your local computer, and we invoke ssh-keygen.  Important:  we do not to overwrite what might already be there.  Also important: if you are asked for a password, just hit enter and DO NOT enter a password.  If you enter a password, you will defeat the purpose.

```
wandell % ssh-keygen 
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/wandell/.ssh/id_rsa): 
/Users/wandell/.ssh/id_rsa already exists.
Overwrite (y/n)? n
```

Then we need to copy the key for the machine we use.

```
wandell % ssh-copy-id wandell@<remote-machine-name-here>
```
**Note:** If you re-invoke ssh-keygen on your computer, you will need to re-do the ssh-copy-id for your remote machine. <br>

**Windows Note:** There isn't a simple ssh-copy-id on Windows, so something like this might be needed:

```
cat ~/.ssh/id_rsa.pub | ssh user@123.45.67.89 "cat >> ~/.ssh/authorized_keys" 
```

where user is your username (sometimes "root", or whatever you may have set up), and replace 123.45.67.89 with your machine / host / VPS's IP address.

If the directory .ssh is not yet created on the host machine, use this small variation:
```
cat ~/.ssh/id_rsa.pub | ssh user@123.45.56.78 "mkdir ~/.ssh; cat >> ~/.ssh/authorized_keys"
```

## Set up on the remote machine

* You will need an account (with a password) on the remote machine.  Ask Doug/Dave/Brian for the machines we use at Vistalab.
* You will need to have a directory tree set up for ISET3d in your account on the remote machine
    * The path to that directory is stored in Matlab prefs
    * The directories need to be writable and owned by the user

## Setting a render context

A context defines the connection parameters and authentication credentials for a Docker host. It is a way to manage multiple Docker environments from a single terminal session. By creating and switching between contexts, we can work with different Docker environments (at vistalab, for example, on mux and orange).

The @dockerWrapper method creates a default rendering context for each remote machine.  If you have a context failure when rendering, this can create the appropriate context using the command

```
thisD = dockerWrapper;
thisD.getRenderContext('orange');  % or mux
```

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

## Docker images for pbrt with GPU support:

We have built only a few Docker images with PBRT GPU support.  These are:

* camerasimulation/pbrt-v4-gpu-t4 (for Zhenyi's cloud machine)  
* digitalprodev/pbrt-v4-gpu-ampere-bg (for the UPenn machine)
* digitalprodev/pbrt-v4-gpu-mux (for the Vistalab machine)  

## Usage Notes:

Also, while more than one client can render on a GPU at the same time, Nvidia GPUs don't page out memory for the non-running containers. So the total size (in GPU RAM) of the scenes being rendered can't exceed the size of the GPU's RAM. The nvidia-smi command will give you information about what is currently loaded and how much RAM it consumes.