# Introduction
This wiki contains the instructions for running different scripts as well as modifying the UGV digital twin and simulation environment. 

## Clearpath Robotics Husky Setup
Different UGV platforms from Clearpath Robotics can be simulated. For this project, the Husky (A200) platform was used along with an IMU, GPS, and Depth camera. The platform, attachments, and sensors can be modified in the robot.yaml (**<ins>ADD ROBOT.YAML FILE LINK</ins>**) file. Here's a [list](https://docs.clearpathrobotics.com/docs/ros/#terminology) of the supported UGV platforms and supported sensors.

This project used the following simulated sensors:
- [Microstrain IMU](https://docs.clearpathrobotics.com/docs/ros/config/yaml/sensors/imu/)
- [Garmin 18X GPS](https://docs.clearpathrobotics.com/docs/ros/config/yaml/sensors/gps/#garmin-18x)
- [Intel Realsense Depth Camera](https://docs.clearpathrobotics.com/docs/ros/config/yaml/sensors/cameras/#intel-realsense)

All sensors were attached to a [sensor_arch_300](https://docs.clearpathrobotics.com/docs/ros/config/yaml/platform/attachments/a200/#sensor-arch-300)

[PS4](https://docs.clearpathrobotics.com/docs/ros/config/yaml/platform/controller/#joystick-controller) controller was enabled for control

After modifying robot.yaml file, run the following to build the platform:
```
ros2 run clearpath_generator_common generate_bash -s ~/clearpath
source ~/clearpath/setup.bash
cd ~/clearpath_ws
colcon build
```

## Gazebo Simulator setup
Custom worlds can be used by adding the .world files to [/world](https://github.com/daylanc/clearpath_simulator/tree/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/worlds) folder and launched by adding ```world:=custom_world``` parameter to launch command

For this project, a [gazebo topic was bridged to ROS2](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/launch/gz_sim.launch.py#L121) to obtain the "ground truth" position of the UGV in real time. 
- List all active gazebo topics: ```ign topic -l```
- Show gazebo message type: ```ign topic -i --topic <gazebo_topic>```
- Echo gazebo topic: ```ign topic -e -t <gazebo_topic>```
- ROS2 bridged topic: ```ros2 topic echo /model/a200_0000/robot/pose```

[Models](https://gazebosim.org/docs/latest/sdf_worlds/#adding-models) from the [Gazebo Fuel website](https://app.gazebosim.org/fuel) can be added to the simulation by including the uri link to the world.sdf file
```
<include>
    <name>Coke0</name>
    <pose>0 0 0 0 0 0</pose>
    <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Coke</uri>
</include>
```

[Actors](https://gazebosim.org/docs/fortress/actors/), moving person animation, can be added to the simulation by including actor and path waypoints to the world.sdf file (example: [empty_world.sdf](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/worlds/empty_world.sdf))

After modifying world.sdf file, run the following to build the simulation environment:
```
cd ~/clearpath_ws
colcon build
```


## PS4 Controller setup
A [PS4 controller](https://docs.clearpathrobotics.com/docs/ros/config/yaml/platform/controller/#joystick-controller) can be added to the robot.yaml file to enable control via a physical joystick. To connect:
1. Hold "PS button" and "Share button" till rapid blinking
2. Connect laptop to "Wireless Controller" via bluetooth
3. Check if ```js0``` and ```ps4 -> js0``` appear when running ```ls -l /dev/input``` in terminal
4. If ```ps4 -> js0``` does not appear, create a 41-playstation.rules file: ```sudo gedit /etc/udev/rules.d/41-playstation.rules```
5. Add the following to the file:
```
KERNEL=="js*", SUBSYSTEM=="input", ATTRS{name}=="Wireless Controller", MODE="0666", SYMLINK+="input/ps4"
```
6. Reload udev:
```
sudo udevadm control --reload-rules
sudo udevadm trigger
```
7. Verify ```ps4 -> js0``` appears in ```ls -l /dev/input```

To control the rover, ensure PS4 controller is connected to laptop. Use L1 + Left joystick or R1 + Left joystick to move rover.

## ROSbag
[Rosbag](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html) can be used to save data on a ros2 topic. These bag files can then be converted to .csv files using ros2bag_convert, which needs to be installed:
```
sudo pip install git+https://github.com/fishros/ros2bag_convert.git
https://github.com/fishros/ros2bag_convert.git
cd ros2bag_convert
python3 setup.py bdist_wheel
sudo pip install dist/ros2bag_convert-0.1.0-py3-none-any.whl
mkdir bag_files
``` 

To save data, run:
```
ros2 bag record -o ~/ros2bag_convert/bag_files/[FILENAME] [TOPIC_1] [TOPIC_2]
```

To convert bag files, run:
```
cd ~/ros2bag_convert/bag_files/[FILENAME]
ros2bag-convert [FILENAME].db3
```

## PlotJugger
[PlotJuggler](https://github.com/facontidavide/PlotJuggler) can be used to visualize data on a ros2 topic in real time. To install:
```
sudo snap install plotjuggler
```

To launch plotjuggler, run the following from a terminal window:
```
plotjuggler
```

## RViz Satellite Map
A [satellite map plugin](https://github.com/nobleo/rviz_satellite) can be installed to enable a satellite image of your rover's location in RViz. To install:
```
sudo apt install ros-humble-rviz-satellite
```

In RViz, do the following to enable satellite map:
1. Add -> AerialMap
2. Topic: /a200_0000/sensors/gps_0/fix
3. Object URI: https://tile.openstreetmap.org/{z}/{x}/{y}.png
4. Zoom: 19

## Scripts
Custom python scrips were written to accomplish the following simple navigation techniques. Please refer to each wiki page for explanations on what each scrip does and details on how to properly execute each script.
#### - [GPS Target](https://github.com/daylanc/AUDiTS/wiki/GPS-Target#details)
#### - [Waypoint Navigation](https://github.com/daylanc/AUDiTS/wiki/Waypoint-Navigation)
#### - [Target Tracking]()
#### - [Path Following]()
