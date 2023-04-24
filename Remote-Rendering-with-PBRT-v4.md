This page explains how to configure ISET3d-V4 for remote execution. The reason for remote execution is to provide access to faster hardware (e.g., Nvidia GPUs) on the remote machine. We refer to the user's machine as **Local** and the remote machine as **Remote**. 

## Overview

Basic rendering with ISET3d operates by reading a base PBRT scene file into a Matlab recipe, editing the recipe, and then writing out a modified version of the base scene into ISET3d/local.  When running on a local machine, say called Local, a Docker container mounts the local data and executes PBRT, and writes out the result in the local directory.

At Vistalab, since the release of PBRT V4, we frequently run remotely on machines with installed Nvidia GPUs. The basic method for running remotely, say on a machine called Remote, is to use rsync to place the files on Local to the user's account on Remote. We then invoke a Docker image on Remote that mounts the Remote directory and executes PBRT.  Finally, we invoke rsync again to return the rendered files (EXR) to Local. We control the process - including rsync and the Docker containers on Remote - through an ISET3d class, @dockerWrapper.

This method requires that several permissions be established.

*   The user account on Remote must be specified,
*   The user needs key-validated ssh access from Local to Remote (see how-to below),
*   The user needs to be part of the docker group on Remote,
*   The @dockerWrapper method parameters must specify the user information and PBRT Docker images on Remote.

Finally, we (Dave Cardinal) has recently implemented a more advanced version of the remote rendering that assumes that all of the key auxiliary files (meshes, skymaps, spds, lenses) are present in specific folders on Remote.  This further speeds rendering for complex scenes because these files do not need to be sync'd even once over the network.  Some of our scenes contain thousands of assets, and they are rendered only once, so the savings can be substantial.

## Rendering remotely

At Vistalab, we typically render remotely on either 'mux' or 'orange'.  In this section, we assume that you have accounts on one or both of those systems and the account is set up to have a directory tree that looks like this  

`/home/wandell/iset/iset3d-v4/local`.  

In that case, once you build a recipe and render

```
thisR = piRecipeCreate('Chess Set');           % One of our default recipes
scene = piWRS(thisR,'remote resources',true);  % Write, Render, and Show the scene
```

The parameters that specify how you render are stored in your Matlab prefs under 'docker'.  We explain those next.

## Remote rendering parameters

Individuals store their default parameters for remote rendering using the Matlab 'setpref' method. The ISET3d rendering defaults are stored in a Matlab preference variable named 'docker'.  The saved parameters answer the questions about where and how to render. An example of the rendering parameters for one user is:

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
         remoteUser: 'wandell'
         remoteRoot: '/home/wandell'
    localVolumePath: '/Users/wandell/Documents/MATLAB/iset3d-v4/local'
          localRoot: ''

```

The parameters include the name of the machine, the user's account, and the user's home directory.  

The rendering function piRender(), also called by piWRS(), reads these parameters by creating a @dockerWrapper.  This is a class that builds the strings used to run the appropriate Docker image on Remote, and on a specific GPU. Creating a @dockerWrapper instance initializes the class parameters from the Matlab preference setting.  At vistalab, you can also configure the preferences for 'mux' or 'orange' from the dockerWrapper.  If you alter the dockerWrapper variables, you can also save these in your Matlab prefs.  For example

```
thisD = dockerWrapper;                % Create an instance of a Docker wrapper
thisD.preset('orange');               % Configure parameters for 'orange'
piWRS(thisR,'docker wrapper',thisD);  % Will run on 'orange'
thisD.prefsave;                       % Save the configuration in Matlab prefs
thisD.preset('mux');                  % Configure to run on 'mux'
piWRS(thisR,'docker wrapper',thisD);  % Will run on 'mux'
piWRS(thisR);                         % Will create a dockerWrapper read from saved prefs and run from 'orange'
```

With this

## Communicating with the remote computer: Setting up the ssh key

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

## Requirements on the remote machine

* You will need an account (with a password) on the remote machine.  Ask Doug/Dave/Brian for the machines we use at Vistalab.
* You will need to have a directory tree set up for ISET3d in your account on the remote machine
    * The path to that directory is stored in Matlab prefs
    * The directories need to be writable and owned by the user

## The Docker context for rendering

A docker context defines the connection parameters and authentication credentials for a Docker host. It is a way to manage multiple Docker environments from a single terminal session. By creating and switching between contexts, we can work with different Docker environments (at vistalab, for example, on mux and orange).

The @dockerWrapper method creates a default rendering context for each remote machine.  If you have a context failure when rendering, this can create the appropriate context using the command

```
thisD = dockerWrapper;
thisD.getRenderContext('orange');  % or mux
```
## Resetting the dockerWrapper

Sometimes docker communications get tangled and you need to reset. You can use the class-level command to clean up the current remote docker context.
```
dockerWrapper.reset();
```


## Useful commands

To get list of running containers:

`docker [--context <context-name>] ps `

To see what's up on your Nvidia GPUs:

`nvidia-smi`

To keep track of things on a remote server:

`ssh <remote-user>:<remote-server>`
`nvidia-smi -l`

Once you've created a dockerWrapper object, you can use the gpuStatus() method to check the status of the remote GPU:
```
% For Example:
thisD = dockerWrapper;
[status, result] = thisD.gpuStatus();
```

## Docker images for pbrt with GPU support:

We have built only a few Docker images with PBRT GPU support.  These are:

* camerasimulation/pbrt-v4-gpu-t4 (for Zhenyi's cloud machine)  
* digitalprodev/pbrt-v4-gpu-ampere-bg (for the UPenn machine)
* digitalprodev/pbrt-v4-gpu-mux (for the Vistalab machine)  

## Usage Notes:

Also, while more than one client can render on a GPU at the same time, Nvidia GPUs don't page out memory for the non-running containers. So the total size (in GPU RAM) of the scenes being rendered can't exceed the size of the GPU's RAM. The nvidia-smi command will give you information about what is currently loaded and how much RAM it consumes.