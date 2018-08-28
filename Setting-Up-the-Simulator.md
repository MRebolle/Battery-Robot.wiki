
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
```
cd $SIM_HOME/revolve
mkdir -p build && cd build
cmake ../cpp \
      -DCMAKE_BUILD_TYPE="Release"
make -j4
```