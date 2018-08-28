
# Build Gazebo

```
git clone https://github.com/ci-group/gazebo.git -b gazebo6-revolve
git clone https://github.com/ci-group/revolve.git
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
1. Build the C++ part of the project:
```
cd $SIM_HOME/revolve
mkdir -p build && cd build
cmake ../cpp \
      -DCMAKE_BUILD_TYPE="Release"
make -j4
```

2. Create a Python virtual environment:
```
cd $SIM_HOME/tol-revolve
virtualenv .venv
. .venv/bin/activate
pip install -r requirements.txt
```

3. Verify the build
```
python start.py
```
The result of this command should be:

| Terminal      | GUI                   | 
| ------------- | ----------------------- | 
| <pre>Created Supervisor with:<br>        - manager command: None None<br>        - gazebo command: gazebo ['--verbose']<br>        - world file: worlds/gait-learning.world<br>Launching Gazebo...<br>Gazebo multi-robot simulator, version 6.5.1<br>Copyright (C) 2012-2015 Open Source Robotics Foundation.<br>Released under the Apache 2 License.<br>http://gazebosim.org<br><br>Gazebo multi-robot simulator, version 6.5.1<br>Copyright (C) 2012-2015 Open Source Robotics Foundation.<br>Released under the Apache 2 License.<br>http://gazebosim.org<br><br>[Msg] transport::init() host:0<br>[Msg] transport::init() hostlocalhost:11345<br>[Msg] Waiting for master.<br>[Msg] Connected to gazebo master @ http://127.0.0.1:11345<br>[Msg] Publicized address: 192.168.1.47<br>World plugin loaded.<br>libpng warning: iCCP: known incorrect sRGB profile | ![](images/gazebo-start.png?raw=true) | 