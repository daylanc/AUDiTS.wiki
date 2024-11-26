### Setup
YOLOv8 from [ultralytics](https://docs.ultralytics.com/) is used to detect objects in a real-time, simulated camera video feed. A simulated [Intel Realsense](https://docs.clearpathrobotics.com/docs/ros/config/yaml/sensors/cameras/#intel-realsense) depth camera was added to the robot.yaml file in this repository, which provides a 640x480 RGB video feed to the ```/a200_0000/sensors/camera_0/color/image``` ROS2 topic. The dependencies for the ```target_detection.py``` and ```target_tracking.py``` scripts are listed below and need to be installed:

- Install Ultralytics package:
```
pip install ultralytics opencv-python
```
- Test install:
```
yolo --help
```
- **Note: May need to downgrade numpy and maplotlib if errors**
```
pip install numpy==1.24.3
pip install --force-reinstall matplotlib ultralytics
```
- Setup path
```
gedit ~/.bashrc
export PATH="$HOME/.local/bin:$PATH"
source ~/.bashrc
```
Due to file size, the ```yolov8n.pt``` file needs to be manually downloaded from the [Ultralytics website](https://github.com/ultralytics/assets/releases/download/v8.2.0/yolov8n.pt) and moved to a ```/yolov8_models``` folder in the ```/clearpath_ws``` directory.
```
cp /path/to/yolov8n.pt ~/clearpath_ws/yolov8_models 
```


### [target_detection.py](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/src/clearpath_gz/target_detection.py) 
This script opens a display window of the real-time RGB video feed and marks objects detected with a bounding box, label, and confidence level. Add objects/models into your custom world and manually move the rover around to observe the detections. 

To execute, first launch the simulation with ```world:=empty_world```. Then, in another terminal run the ```target_detection.py``` script:
```
ros2 launch clearpath_gz simulation.launch.py world:=empty_world
ros2 run clearpath_gz target_detection.py
```
- YOLOv8 model can be changed [here](https://github.com/daylanc/clearpath_simulator/blob/humble/clearpath_gz/src/clearpath_gz/target_detection.py#L32)

### [target_tracking.py](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/src/clearpath_gz/target_tracking.py)
This script commands the rover to follow a "person" and maintain a certain distance. When the script starts, the rover constantly rotates till a "person" is detected from the YOLOv8 object detection model. Once detected, the script uses a simple P controller to command the rover to move towards the target while keeping the target in the center of the camera feed. The rover will continue moving closer to the target till a specified distance to target is met. To implement properly, a "person" model or actor needs to be added to the custom world. This script publishes linear and angular velocity commands to the ```/a200_0000/cmd_vel``` ROS2 topic.

To execute, first run the simulation with ```world:=empty_world```, then run the ```target_tracking.py``` script:
```
ros2 launch clearpath_gz simulation.launch.py world:=empty_world
ros2 run clearpath_gz target_tracking.py
```
- Target to be tracked can be modified [here](https://github.com/daylanc/clearpath_simulator/blob/humble/clearpath_gz/src/clearpath_gz/target_tracking.py#L37)
- Distance to target can be modified [here](https://github.com/daylanc/clearpath_simulator/blob/humble/clearpath_gz/src/clearpath_gz/target_tracking.py#L39)
- P controller parameters can be modified [here](https://github.com/daylanc/clearpath_simulator/blob/humble/clearpath_gz/src/clearpath_gz/target_tracking.py#L42)
- YOLOv8 model can be changed [here](https://github.com/daylanc/clearpath_simulator/blob/humble/clearpath_gz/src/clearpath_gz/target_tracking.py#L50)