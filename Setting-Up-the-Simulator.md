This page describes how to set up your first Revolve project.

For the reasons of simplicity of navigating between the projects, we will make a joint directory for the Gazebo and Revolve and refer to it under the variable `$SIM_HOME`.
Otherwise, it is not necessary to keep the Gazebo source after the successful installation.
```bash
mkdir -p ~/projects/revolve-simulator
cd ~/projects/revolve-simulator

export SIM_HOME=`pwd`
```

# Build Gazebo

1. Clone the Gazebo 6.5 project locally:
```bash
git clone https://github.com/ci-group/gazebo.git -b gazebo6-revolve
```

2. Build the project:
```bash
cd $SIM_HOME/gazebo

mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE="Release" \
         -DCMAKE_INSTALL_PREFIX=/usr/local \
         -DENABLE_SSE4=True \
         -DENABLE_TESTS_COMPILATION:BOOL=False
make -j4 
```

3. Install Gazebo on your machine:
```bash
make install
```

# Build Revolve

1. Clone the Revolve project locally:
```bash
git clone https://github.com/ci-group/revolve.git -b refactoring
```

2. Build the C++ part of the project:
```bash
cd $SIM_HOME/revolve
mkdir -p build && cd build
cmake ../cpp \
      -DCMAKE_BUILD_TYPE="Release"
make -j4
```

3. Create a Python virtual environment:
```bash
cd $SIM_HOME/tol-revolve
virtualenv .venv
source .venv/bin/activate
(venv) pip install -r requirements.txt
```

4. Verify the build
```bash
(venv) python start.py
```

The result of this command should be:

![](images/gazebo-start.png?raw=true) 
```
Created Supervisor with:
        - manager command: None None
        - gazebo command: gazebo ['--verbose']
        - world file: worlds/gait-learning.world
        - gazebo plugin dir: /Users/milanjelisavcic/projects/revolve-simulator-upgraded/revolve/build/lib
        - gazebo models dir: /Users/milanjelisavcic/projects/revolve-simulator-upgraded/revolve/models
Launching Gazebo...
Gazebo multi-robot simulator, version 6.5.1
Copyright (C) 2012-2015 Open Source Robotics Foundation.
Released under the Apache 2 License.
http://gazebosim.org

Gazebo multi-robot simulator, version 6.5.1
Copyright (C) 2012-2015 Open Source Robotics Foundation.
Released under the Apache 2 License.
http://gazebosim.org

[Msg] transport::init() host:0
[Msg] transport::init() hostlocalhost:11345
[Msg] Waiting for master.
[Msg] Connected to gazebo master @ http://127.0.0.1:11345
[Msg] Publicized address: 192.168.1.47
World plugin loaded.
libpng warning: iCCP: known incorrect sRGB profile
```
