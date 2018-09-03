This page describes how to set up your first Revolve project.
If you installed all the necessary prerequisites described in [[Installation Requirements for Gazebo]] and [[Installation Requirements for Revolve]], then you can proceed with the setup instructions on this page.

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
cd $SIM_HOME

git clone https://github.com/ci-group/gazebo.git -b gazebo6-revolve

cd $SIM_HOME/gazebo
```

2. Disable `gz` target on **Linux**, it won't compile for some weird reason.

***Note***: This is only for the Linux build; Mac OS X does not run into the same issue.
```bash
echo >tools/CMakeLists.txt 'include ( ${QT_USE_FILE} )
 add_definitions(${QT_DEFINITIONS})

 include_directories(
   ${tinyxml_INCLUDE_DIRS}
   ${PROTOBUF_INCLUDE_DIR}
   ${SDFormat_INCLUDE_DIRS}
 )

 link_directories(
   ${CCD_LIBRARY_DIRS}
   ${SDFormat_LIBRARY_DIRS}
   ${tinyxml_LIBRARY_DIRS}
 )

 if (HAVE_BULLET)
   link_directories(${BULLET_LIBRARY_DIRS})
 endif()

 if (HAVE_DART)
   link_directories(${DARTCore_LIBRARY_DIRS})
 endif()

 if (CURL_FOUND)
   include_directories(${CURL_INCLUDEDIR})
   link_directories(${CURL_LIBDIR})
   if (WIN32)
     add_definitions(-DCURL_STATICLIB)
   endif()
 endif()


 set (test_sources
   gz_log_TEST.cc
   gz_TEST.cc
 )

 gz_build_tests(${test_sources})

 #add_executable(gz gz.cc gz_topic.cc gz_log.cc)
 #target_link_libraries(gz
 # libgazebo_client
 # gazebo_msgs gazebo_common gazebo_transport gazebo_gui gazebo_physics
 # gazebo_physics_ode gazebo_sensors ${QT_LIBRARIES} ${Boost_LIBRARIES})
 #
 #if(HAVE_BULLET)
 #  target_link_libraries(gz gazebo_physics_bullet)
 #message("HAVE BULLET")
 #endif()
 #if (HAVE_SIMBODY)
 #  target_link_libraries(gz gazebo_physics_simbody)
 #message("HAVE SIMBODY")
 #endif()
 #if(HAVE_DART)
 #  target_link_libraries(gz gazebo_physics_dart)
 #message("HAVE DART")
 #endif()
 #
 #if (UNIX)
 #  target_link_libraries(gz pthread)
 #endif()
 #
 #gz_install_executable(gz)
 #
 #if (NOT WIN32)
 #  roffman(gz 1)
 #endif()

 install (PROGRAMS gzprop DESTINATION ${BIN_INSTALL_DIR})

 if (NOT WIN32)
   manpage(gzprop 1)
 endif()
'
```

3. Build the project:
```bash
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE="Release" \
         -DCMAKE_INSTALL_PREFIX=/usr/local \
         -DENABLE_SSE4=True \
         -DENABLE_TESTS_COMPILATION:BOOL=False
make -j4 
```

4. Install Gazebo on your machine:
```bash
make install
```
***Note***: After installing Gazebo, you can remove its source code directory to free up disk space.

# Build Revolve

1. Clone the Revolve project locally:
```bash
cd $SIM_HOME

git clone https://github.com/ci-group/revolve.git -b refactoring

cd $SIM_HOME/revolve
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
