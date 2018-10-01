Here we explain the installation instructions for Ubuntu and Mac OS X.

[ **[Ubuntu][instructions-ubuntu]** . **[Mac OS X][instructions-mac]** ]

# Install Gazebo on Ubuntu

For the reasons of simplicity of navigating between the projects, we will make a joint directory for the Gazebo and Revolve and refer to it under the variable `$SIM_HOME`.
Otherwise, it is not necessary to keep the Gazebo source after the successful installation.
```bash
mkdir -p ~/projects/revolve-simulator
cd ~/projects/revolve-simulator

export SIM_HOME=`pwd`
```

1. Clone the Gazebo 6.5 project locally:
    ```bash
    cd $SIM_HOME
    git clone https://github.com/ci-group/gazebo.git -b gazebo6-revolve
    ```

2. Disable `gz` target on **Ubuntu** (on other distros it works just fine), it won't compile for some weird reason.

    ***Note***: This is only for the Linux build; Mac OS X does not run into the same issue.
    ```bash
    cd $SIM_HOME/gazebo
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
    
     install (PROGRAMS gzprop DESTINATION ${BIN_INSTALL_DIR})
    
     if (NOT WIN32)
       manpage(gzprop 1)
     endif()
    '
    ```

3. Build the project:
    ```bash
    cd $SIM_HOME/gazebo
    mkdir -p build && cd build
    cmake .. -DCMAKE_BUILD_TYPE="Release" \
             -DCMAKE_INSTALL_PREFIX=/usr \
             -DENABLE_SSE4=True \
             -DENABLE_TESTS_COMPILATION:BOOL=False
    make -j4 
    ```

4. Install Gazebo on your machine:
    ```bash
    sudo make install
    ```

5. Test if the installation was successful. You can do this in two ways.
  * First, if you run `gzserver` in verbose mode:
    ```bash
    gzserver --verbose
    ```
    The result of this command should be:
    ```bash
    Gazebo multi-robot simulator, version 6.5.1
    Copyright (C) 2012-2015 Open Source Robotics Foundation.
    Released under the Apache 2 License.
    http://gazebosim.org
    
    [Msg] transport::init() host:0
    [Msg] transport::init() hostlocalhost:11345
    [Msg] Waiting for master.
    [Msg] Connected to gazebo master @ http://127.0.0.1:11345
    [Msg] Publicized address: 192.168.1.72
    ```
  * Second, if `gzserver` works as expected you can run `gazebo`:
    ```bash
    gazebo
    ```
    The result of this command should be:
    ![](images/gazebo-start.png?raw=true)

***Note***: After installing Gazebo, you can remove its source code directory to free up disk space.

---
*See next: [Installation requirements for Revolve][revolve-linux-requirements]*

---

# Install Gazebo on Mac OS X

For the reasons of simplicity of navigating between the projects, we will make a joint directory for the Gazebo and Revolve and refer to it under the variable `$SIM_HOME`.
Otherwise, it is not necessary to keep the Gazebo source after the successful installation.
```bash
mkdir -p ~/projects/revolve-simulator
cd ~/projects/revolve-simulator

export SIM_HOME=`pwd`
```

1. Clone the Gazebo 6.5 project locally:
    ```bash
    cd $SIM_HOME
    git clone https://github.com/ci-group/gazebo.git -b gazebo6-revolve
    ```

3. Build the project:
    ```bash
    cd $SIM_HOME/gazebo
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

5. Test if the installation was successful. You can do this in two ways.
  * First, if you run `gzserver` in verbose mode:
    ```bash
    gzserver --verbose
    ```
    The result of this command should be:
    ```bash
    Gazebo multi-robot simulator, version 6.5.1
    Copyright (C) 2012-2015 Open Source Robotics Foundation.
    Released under the Apache 2 License.
    http://gazebosim.org
    
    [Msg] transport::init() host:0
    [Msg] transport::init() hostlocalhost:11345
    [Msg] Waiting for master.
    [Msg] Connected to gazebo master @ http://127.0.0.1:11345
    [Msg] Publicized address: 192.168.1.72
    ```
  * Second, if `gzserver` works as expected you can run `gazebo`:
    ```bash
    gazebo
    ```
    The result of this command should be:
    ![](images/gazebo-start.png?raw=true)

***Note***: After installing Gazebo, you can remove its source code directory to free up disk space.

---
*See next: [Installation requirements for Revolve][revolve-linux-requirements]*

---

[instructions-ubuntu]: #install-gazebo-on-ubuntu
[instructions-mac]: #install-gazebo-on-mac-os-x

[revolve-linux-requirements]: ./Installation-Requirements-for-Revolve