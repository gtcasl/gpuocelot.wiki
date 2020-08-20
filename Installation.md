== updated 08/20/2020==
There are two paths to using ocelot for trace generation:
 1. Use a prebuilt Docker image. This can be used on any linux system
 2. Compile ocelot natively. Since ocelot has specific dependencies on old packages, you might have some package conflicts. 

# 1. Use the docker image
- Install docker. For RHEL 7, sudo yum install docker. For Ubuntu, follow the steps in https://docs.docker.com/engine/installation/linux/ubuntulinux/
- The ocelot docker image is about 4.5 GB. So make sure that your local hard drive has space. 
- **sudo service docker start**
- **sudo docker pull hparch/gpuocelot** 
- This will download the image, which could take about 10 minutes.
- A docker image is like the blue print. A container is a running instance created from the image. 
- *sudo docker images* will list all the images on the system
- *sudo docker ps -a* will show all the containers on the system. 
- *sudo docker stop container_id* stops a running container, *sudo docker rm container_id* removes it, and *sudo docker rmi image_id* removes the docker image. Refer to docker documentation for other details. 
- Now that we have the image, we need to launch a container from the image. We'll expose the /home directory and /trace2 directory from the host to the container in this example. You can customize this according to your needs.
- Call *id* on the terminal on your host. Note down the uid and the gid. For example, it would show something like uid=1234(username) gid=7001(hparch)
- **sudo docker run --privileged -i -t -v /home/username:/home/username -v /trace2:/trace2 hparch/gpuocelot /bin/bash**
- This will drop you to the container's root shell. Now, we create a user here with the **same uid and gid as host**. 
  
    ```
    addgroup --gid 7001 hparch
    adduser --no-create-home --uid 1234 --gid 7001 username
    adduser username sudo
    su - username
    ```
- Now you should be able to see your nfs home
- This is a barebones ubuntu installation. So it won't have many packages that you are used to. You'll have to install them yourself using apt-get. 
- ocelot is located at /usr/local/src/gpuocelot, and it has already been installed. You can link your application to it directly.
- **Important: Root inside the privileged container has total access to the host too. Use it with caution. For development, use the user you created and use sudo for system commands. It should be possible to launch the container in unpriveleged mode, but it probably needs some SELinux changes, at least on RHEL. On Ubunutu, the unprivileged mode might just work out of the box.** 
- The docker image is updated whenever someone pushes changes to our fork of gpuocelot on github. You'll have to do a docker pull to get the latest image when that happens. 
- gpuocelot needs gcc/g++ 4.6 for compilation. However, gpu applications that link against ocelot have better compatibility with gcc/g++ 4.4. 
- When you drop into the docker container, the default gcc/g++ version is set to 4.4 since the assumption is that you are using this container to generate traces. If you want to modify and recompile ocelot itself, you should change it to 4.6 first by calling "update-alternatives --set gcc "/usr/bin/gcc-4.6" && update-alternatives --set g++ "/usr/bin/g++-4.6" as the root user. Change it back to 4.4 before you compile your applications. 

# Basic Docker Management #
- To see all your running containers, run sudo docker ps
- If you have a running container, you would see something like 

 ```
 CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
 43a1f1e80ffc        hparch/gpuocelot    "/bin/bash"         5 weeks ago         Up 4 minutes                             stupefied_feynman
 ```
- You can attach to this container by calling
- sudo docker exec -i -t stupefied_feynman bash
- This will drop you to the root shell. Change to your local user by calling su - username.
- If you stopped your container, it won't show up when you call sudo docker ps. Howerver, it will show up if you call sudo docker ps -a. The status would show "Exited". For example,

 ```
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                     PORTS               NAMES
43a1f1e80ffc        hparch/gpuocelot    "/bin/bash"         5 weeks ago         Exited (0) 3 minutes ago                       stupefied_feynman
0ceeab137ff5        hparch/gpuocelot    "/bin/bash"         6 weeks ago         Exited (130) 6 weeks ago                       clever_mccarthy
fed37ca26a79        hparch/gpuocelot    "/bin/bash"         6 weeks ago         Exited (0) 6 weeks ago                         kickass_leakey
 ```
- Before you can attach to an exited container, you need to start it first. For example, sudo docker start stupefied_feynman
- Then you can follow the same instructions as before to attach to it.
- If you want to delete old containers, first stop them, and then call sudo docker rm container_name. For example, sudo docker rm kickass_leakey in the previous list of exited containers. 
- If you want to delete the main docker image from which the containers were created, first stop and remove all the containers, and then call sudo docker rmi image_name.
- Use docker's documentation for more details.

# 2. Compile ocelot natively
- Start with an Ubuntu 14.04 system, and mimic the steps from *apt-key adv* onwards in the dockerfile located at https://github.com/gthparch/gpuocelot/blob/master/docker/Dockerfile.
- If you already have conflicting versions of packages, uninstall them first.



================ Previous version (left for reference) =====================

# Introduction

This page provides instructions for installing Ocelot on various platforms.

You may want to have a look [here](http://barefeg.wordpress.com/2012/06/16/how-to-install-gpuocelot-in-ubuntu-12-04/) for a short installation guide.

## Requirements

### Compiler Tools

The following compiler tools are required (tested):

  * C++ Compiler (GCC 4.7.3)
    * GCC 4.8 version can be supported, but may CUDA 4.2 may not work with GCC 4.8
  * Lex Lexer Generator (Flex 2.5.35)
  * YACC Parser Generator (Bison 2.5.1)
    * The default version of bison in Ubuntu 14.04 is higher than 2.5.1 which is not supported by GPUOcelot.
  * SCons
  * CUDA 4.2
    * CUDA 5.0 and CUDA 5.5 can be supported, but regression tests may fail.

### Libraries

The following libraries are required to be installed:

  * boost\_system (1.49)
    * Ocelot does not work with boost version > 1.49
  * boost\_filesystem (1.49)
  * boost\_serialization (1.49)
  * GLEW (optional for GL interop) (1.5)
  * GL (for NVIDIA GPU Devices)

### Library Headers

The following external library headers are required to be on your search path:

  * boost (http://www.boost.org/)

### Comments

We require a compiler that supports parts of the upcoming C++0x standard.

Ocelot is rigorously tested on 64-bit Ubuntu 12.04.1 LTS using GCC-4.6.3. We strive to be ANSI C++ compliant, but only the specified systems is actively tested.

### CPU Target

The CPU target requires LLVM to be installed. Ocelot has been tested with [LLVM release 3.4](http://llvm.org/releases/download.html#3.4). Anything newer than 3.4 won't work, see [#102](https://github.com/gtcasl/gpuocelot/issues/102).

### GPU Target

The GPU target requires a CUDA enabled driver to be installed and on your library search path.

## Installing

### Ocelot

#### From Github

Checkout Ocelot from github:
  * git clone https://github.com/gtcasl/gpuocelot.git

Checkout Hydrazine submodule under /path/to/gpuocelot:
  * git submodule init; git submodule update;

_Optionally_: Install boost
  * sudo apt-get install libboost-all-dev

_Optionally_: Install compiler tools
  * sudo apt-get install flex bison g++ scons

Enter the gpuocelot/ocelot directory
  * cd gpuocelot/ocelot

Run the build script.
  * sudo ./build.py --install

This will install the Ocelot development headers and libraries:
  * libocelot.so

Create the necessary system links to the Ocelot library so the dynamic linker will find it:
  * sudo ldconfig

This library can be used to access the tools within ocelot or linked against a CUDA application compiled with NVCC to emulate a CUDA device.

Alternatively, there is a new utility, **OcelotConfig** that is intended simply the process of linking against Ocelot.

To link a program against Ocelot:

  * g++ -o my\_program my\_program.o ```OcelotConfig -l```

### Regression Tests

Ocelot comes with the NVIDIA CUDA SDK 2.2 and 2.3 as regression tests and as examples of how to correctly build and link programs.

#### Installing

  1. Download the sdk from subversion or the download page
  1. Extract the archive
  1. Configure with: ./configure LDFLAGS="-Lpath\_to\_ocelot\_libs -Lpath\_to\_cublas\_and\_cufft\_libs"
  1. Run **make check** to build all of the sdk tests
  1. Run **make test** to run all of the sdk examples and verify the outputs.

## Windows Build (Experimental)

### Tools
  * Boost (http://www.boost.org/doc/libs/1_46_1/more/getting_started/windows.html)
  * MinGW (http://www.mingw.org/)
  * Visual Studio 2010
  * SCons
  * Python 2.7

#### Building
  * Open a visual studio command line prompt
  * Go to the Ocelot trunk
  * Put MinGW/bin on your path (make sure it has flex/bison)
  * python.exe build.py --install --path C:\Ocelot -w