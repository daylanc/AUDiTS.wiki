### [waypoint_navigation.py](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/src/clearpath_gz/waypoint_navigation.py)

This script obtains GPS target waypoints and commands the rover to move to the waypoint using a simple P controller. This script subscribes to the following topics:
- Ground Truth position: ```/model/a200_0000/robot/pose```
- GPS target waypoints: ```/mors/gps_target```
- EKF filtered position (*Not currently being used*): ```/a200_0000/platform/odom/filtered```

This script publishes to the following topic:
- Command Velocity: ```/a200_0000/cmd_vel```

GPS targets are converted to Gazebo X and Y positions. Current X and Y positions of the UGV are obtained from the ```/model/a200_0000/robot/pose``` topic. X and Y distance errors are calculated and a simple P controller is used to reduce the error to 0.

- To execute waypoint navigation, first launch the simulation with ```world:=waypoint_world```, then run ```gps_target.py``` or ```gps_target_racetrack.py``` in a second terminal. Finally, in a third terminal run ```waypoint_navigation.py```:
```
ros2 launch clearpath_gz simulation.launch.py world:=waypoint_world
ros2 run clearpath_gz gps_target_racetrack.py
ros2 run clearpath_gz waypoint_navigation.py
```

- To verify the script is running properly, look for ```waypoint_nav_controller``` node and data being published on ```/mors/gps_target``` and ```/a200_0000/cmd_vel``` topics:
```
ros2 node list
ros2 topic echo /mors/gps_target
ros2 topic echo /a200_0000/cmd_vel
```

- [Controller Parameters](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/src/clearpath_gz/waypoint_navigation.py#L52) can be modified to tune linear and angular P controllers as well as max linear and angular velocities
- [Starting coordinates](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/src/clearpath_gz/waypoint_navigation.py#L161) can be modified. Needs to be same as starting coordinates in world file.