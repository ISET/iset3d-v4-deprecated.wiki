These notes explain how to configure your computer and Matlab environment to render using a GPU on a remote machine.  We assume that you have access to a machine with a GPU and the a Docker container that will use it to render with PBRT.

*   You need key-validated ssh access to the remote machine (see how to below). 
*   You need to create a Docker context on your machine that points at your ssh endpoint  
    This is done by running 

`docker context create --docker host=ssh://\<username@hostname> remote-render`

*   You need to know what the appropriate docker image is on the rendering server. That gets plugged in to the render settings.  For example, Vistalab users on the machine in our distinguished colleague's room has digitalprodev/pbrt-v4-gpu-ampere-mux.  This is shown in the example below

"Help dockerWrapper" is one good place for making sure you have the right parameters.  We might shift to keeping the master in piRender.  The examples here are current as of January 24th, 2022.

If you get the parameters right, and the server is up and listening your renders should run there.

s_demoChess is a sample script that creates many images from the ChessSet scene, and generates an illlustrative video.


## Matlab setprefs for executing piRender

To run on a particular machine using the Docker GPU version you set up a Matlab 'pref' with the name 'docker'.  The basic look is this shown in this example for one user.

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

These docker prefs work with the method @dockerWrapper for defaults and for managing docker contexts and remote or local rendering.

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

## Create the docker context

This is a single docker command. The renderContext should be the same one that you set in setpref.

```
docker context create --docker host=ssh://username@machineaddress <renderContext>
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

## Usage Notes:

You may need to copy scene components like material/texture files to the scene's directory. Otherwise ISET3d may simply put full local pathnames for them into the relevant .pbrt file, but pbrt running on the remote machine won't have them. Everything in the scene's directory is copied to the rendering server by the remote rendering code automatically.

Also, while more than one client can render on a GPU at the same time, Nvidia GPUs don't page out memory for the non-running containers. So the total size (in GPU RAM) of the scenes being rendered can't exceed the size of the GPU's RAM. The nvidia-smi command will give you information about what is currently loaded and how much RAM it consumes.