**Gazebo** is a general-purpose robotic simulator, capable of simulating populations of robots in outdoor and indoor environments.
Revolve is using a custom-altered Gazebo 6.5 version and it requires installing several dependencies and building from the source.

# Install prerequisites on Ubuntu

Make sure you have removed the Ubuntu pre-compiled binaries before installing from source:

```
sudo apt-get remove '.*gazebo.*' \ 
                    '.*sdformat.*' \
                    '.*ignition-math.*' \
                    '.*ignition-msgs.*' \
                    '.*ignition-transport.*'
```

**TBD** by @portaloffreedom

# Install prerequisites on Mac OS X

