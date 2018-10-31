_Content_
+ [Requirements](#requirements)
+ [Installing UWGeodynamics](#local-installation)

## Docker Image / Container

We strongly encourage users to run UWGeodynamics using the docker images we provide on 
[Docker Hub](https://hub.docker.com/r/rbeucher/underworld2_geodynamics).

Docker containers provide and easy-way to set up and distribute applications. 
They also provide a safe and consistent environment which facilitate debugging and reproducibility of models.
The image we provide contains all the dependencies and configuration files required to run Underworld models. 
Users can start developping model as soon as they have downloaded the image, independently of the operating system running on their machine. 

## Docker container using [Kitematic](https://kitematic.com/)

## Getting UWGeodynamics docker image

1. Download and Install [Kitematic](https://kitematic.com/) 
The software is available for Windows, MacOsx and Linux.
Be aware that on linux the installation may differ depending on the distribution you are running.

2. Open Kitematic and search for the **underworld2_geodynamics** image.
3. Create a container by clicking on the *Create* button.

[[/img/kitematic.gif|alt=octocat]]

## Starting a container:

You should now have a container appearing on the left side of your kitematic window.
The first thing to do now is to create a link between a local directory (A directory on your physical hard drive) and a volume directory inside the docker container.
A volume is a special directory that can be accessed from outside the container. 
It is the location you will use to save your results.


