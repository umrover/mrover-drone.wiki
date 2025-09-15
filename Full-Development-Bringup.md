# Full Development Environment Startup
This is a tutorial and explanation on how to bringup the development environment from scratch. The following commands must be run in 3 different terminals. Note: if you use a different shell other than zsh, replace the `source /opt/ros/humble/setup.zsh` commands with `source /opt/ros/humble/setup.sh`.

1. Start the uXRCE-Agent
This reflects the 'airside' code. It starts a MicroXRCe instance listening on port 8888 (default)
```
cd ~/ros2_ws/src/mrover-drone/deps/PX4-Autopilot
source /opt/ros/humble/setup.zsh
MicroXRCEAgent udp4 -p 8888
```

2. Start the PX4-Sitl simulator
This is a software in the loop simulation of the code that will actually run on the PX4 flight controller. 
In the PX4-Autopilot dependency folder:
```
cd ~/ros2_ws/src/mrover-drone/deps/PX4-Autopilot
source /opt/ros/humble/setup.zsh
make px4_sitl gz_x500
```


2. b. [If testing base-station code] Connect mavros

This reflects how the groundstation code will interact with PX4. Fcu_url is the address of the flight controller.
Because we are running the software simulator locally, its the loopback address (127.0.0.1) at the default port of 14557.
```
cd ~/ros2_ws/src/mrover-drone/
source /opt/ros/humble/setup.zsh
ros2 launch mavros px4.launch fcu_url:="udp://:14540@127.0.0.1:14557"
```

3. Start QGroundControl
```
./QGroundControl-x86_64.AppImage
```

5. Take off in QGroundControl

6. Build drone code

```
cd ~/ros2_ws/src/mrover-drone/
source /opt/ros/humble/setup.zsh
colcon build --packages-select drone drone-gs drone-fc --symlink-install
```

7. Run demo
```
ros2 run drone setpoint_tracking_demo
```
Once the drone reaches 'Hold' mode, then choose the 'setpoint_tracking_demo' mode from the mode options. The drone should go in a square.

### Checking for issues

To make sure everything is working as expected, run:
```
ros2 topic list
```
You should see a series of topics prepended with 'mavros' and some with 'fmu'.

Now, side by side, run:
```
ros2 topic echo /mavros/global_position/global
ros2 topic echo /fmu/out/vehicle_global_position
```
You should see two different data formats, but if you check the latitude and longitude they should be the same.