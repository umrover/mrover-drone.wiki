## Clone Drone Repository
```
mrover
cd ../
```
Running `pwd` should tell you you're in the folder `ros2_ws/src`

After confirming this, clone the repository:
```
git clone git@github.com:umrover/mrover-drone.git --recurse-submodules mrover_drone
```

If submodules / dependencies change:
```
git submodule update --recursive
```