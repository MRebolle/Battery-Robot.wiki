
# Build Gazebo

```
git clone https://github.com/ci-group/gazebo.git -b gazebo6-revolve
```
```
cd $SIM_HOME/gazebo

mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE="Release" \
         -DCMAKE_INSTALL_PREFIX=/usr/local \
         -DENABLE_SSE4=True \
         -DENABLE_TESTS_COMPILATION:BOOL=False
make -j4 
make install
```

# Build Revolve

1. Clone the project locally:
```
git clone https://github.com/ci-group/revolve.git -b refactoring
```

2. Build the C++ part of the project:
```
cd $SIM_HOME/revolve
mkdir -p build && cd build
cmake ../cpp \
      -DCMAKE_BUILD_TYPE="Release"
make -j4
```

3. Create a Python virtual environment:
```
cd $SIM_HOME/tol-revolve
virtualenv .venv
. .venv/bin/activate
pip install -r requirements.txt
```

4. Verify the build
```
python start.py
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
