### Waypoint Navigation
```
ros2 launch clearpath_gz simulation.launch.py world:=waypoint_world # La Conga Go-Kart Race Track World
ros2 run clearpath_gz gps_target_race_track.py
ros2 run clearpath_gz waypoint_navigation.py
```

### Target Tracking
```
ros2 launch clearpath_gz simulation.launch.py world:=empty_world
ros2 run clearpath_gz target_tracking.py
```

### Path Following
```
ros2 launch clearpath_gz simulation.launch.py world:=path_following_world
ros2 run clearpath_gz path_following.py
```

### Obstacle Avoidance (*Still in Development*)
```
ros2 launch clearpath_gz simulation.launch.py world:=waypoint_world rviz:=true
ros2 run clearpath_gz pointcloud_publisher.py
ros2 run clearpath_gz obstacle_avoidance.py
```

### Save Data
```
ros2 bag record -o ~/ros2bag_convert/bag_files/[FILENAME] [TOPIC_1] [TOPIC_2]
cd ~/ros2bag_convert/bag_files/[FILENAME]
ros2bag-convert [FILENAME].db3
```