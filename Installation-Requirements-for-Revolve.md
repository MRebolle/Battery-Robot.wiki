**Revolve** is a wrapper for general-purpose simulators designed to support Triangle of Life related experiments. 

[ **[Ubuntu][instructions-ubuntu]** . **[Mac OS X][instructions-mac]** ]

# Install prerequisites on Ubuntu

1. Install the required dependencies for Revolve:
    ```bash
    sudo apt-get install cmake           \
                         libprotoc-dev                \
                         protobuf-compiler            \
                         libboost-thread-dev          \
                         libboost-signals-dev         \
                         libboost-system-dev          \
                         libboost-filesystem-dev      \
                         libboost-program-options-dev \
                         libboost-regex-dev           \
                         libboost-iostreams-dev       \
                         python          
    ```
---
*See next: [Installation instructions for Revolve][installation-revolve]*

---

# Install prerequisites on Mac OS X

1. Install most of the dependencies using `brew`:
    ```bash
    brew install boost \
                 cmake \
                 protobuf protobuf-c \
                 python@2
    ```

---
*See next: [Installation instructions for Revolve][installation-revolve]*

---

[instructions-ubuntu]: #install-prerequisites-on-ubuntu
[instructions-mac]: #install-prerequisites-on-mac-os-x

[installation-revolve]: ./Installation-Instructions-for-Revolve
