# Introduction 
This page aims to provide complete instructions for installing the three most useful software components on Ubuntu 16.04. It might work on other versions as well, but it's easy to run into library dependency problems.

The instructions tell how to build and install to a local folder, which makes it much easier to remove or replace with other versions of the software (e.g. if you want to try another version of the gazebo simulator, or just clean up your installed mess).

## Gazebo 6.5
```
sudo apt install git \
                 make \
                 cmake \
                 build-essential \
                 doxygen \
                 pkg-config \
                 libfreeimage-dev \
                 libprotobuf-dev protobuf-compiler libprotoc-dev \
                 libboost-all-dev \
                 libgdal-dev \
                 libtinyxml-dev \
                 libtar-dev \
                 libtbb-dev \
                 libogre-1.9-dev \
                 qt4-default \
                 libignition-math2-dev \
                 mercurial
```

## revolve
TODO: fill in
Note that TOL-revolve by default installs the revolve python module from GitHub, so the python source here is not relevant. You do however need some of the scripts and to build some C code for Gazebo.
If you want to edit the python source and see the changes: TODO

## TOL-revolve 
TODO: fill in
