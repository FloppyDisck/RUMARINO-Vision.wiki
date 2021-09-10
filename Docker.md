# About
RUMARINO Vision currently works on maintaining and optimizing a docker image to make our members life easier when setting up our complex dependencies. This serves us as a build environment where we don't have to worry about setup process or be concerned with reproducibility 

[Link to dockerhub](https://hub.docker.com/repository/docker/xv1r/hydrus-build-env)

### Installation
In order for docker to be able to detect the required NVIDIA drivers, nvidia-docker must be installed. The script below installs **both** docker and nvidia-docker. For more detailed information, see the [Installation Guide](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)

For WSL users, see the [WSL user guide for setting up cuda](https://docs.nvidia.com/cuda/wsl-user-guide/index.html) as a reference for getting WSL to identify your drivers. 

#### Script

> #!/bin/bash
>
> #docker convenience script
>
> curl https://get.docker.com | sh && sudo systemctl --now enable docker
>
> #harcoded ubuntu20.04 to avoid Pop_Os! issues

> distribution=$(. /etc/os-release;echo ubuntu20.04) \ 
>       && curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add - \
>       && curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
>
> sudo apt-get update
> sudo apt-get install -y nvidia-docker2
>
> #restart the docker daemon to complete installation
>
> sudo systemctl restart docker
>
> #test if installed
>
> sudo docker run --rm --gpus all nvidia/cuda:11.0-base nvidia-smi

### Dependencies
Currently we aim to have one Dockerfile containerize all dependencies but the required NVIDIA drivers to run the project. This means the Dockerfile builds:
* OpenCV
* ZED SDK
* Darknet
* CUDA/CUDNN 
* [cpp-httplib](https://github.com/yhirose/cpp-httplib)
* [nlohmann's json](https://github.com/nlohmann/json)

# User guide
In order for members to use the docker without having to learn its internals or quirks in detail, we've made a small python CLI to interact with basic functionality. These commands are simply wrappers around calling the docker directly.

When first using the script, you can see its help message to get familiar with its parameters

`hydrus --help`

The docker primarily concerns itself with building the project, so when you wish to build it in your current directory. 

`hydrus build` 

If you wish to use another directory, you can use it's designated parameter

`hydrus build -d {directory}`

> `docker container run --name hydrus --publish 8080:8080 -i -v {args.directory}:/RUMARINO {image}`

The script also offers an interactive mode, giving you a shell into the docker container for whatever purpose the user wants. 

`hydrus interactive -d {directory}` 

> `docker container run --name hydrus --rm --publish 8080:8080 -it -v {args.directory}:/RUMARINO {image} bash`

Finally, the docker offers a run mode, where it runs as if you were calling it from regular use.

**CURRENTLY NOT IMPLEMENTED**
