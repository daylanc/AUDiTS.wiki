# Details
### [```gps_target.py```](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/src/clearpath_gz/gps_target.py) 
This script asks the user for Latitude and Longitude target coordinates. When an input is received, this script constantly publishes the target to a custom ros2 topic (/mors/gps_target). The script then waits for more inputs from the user.

- Input is in the form: latitude, longitude (ex. 40.129355, 18.349940)
- GPS target is published at 1 Hz, frequency can be modified [here](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/src/clearpath_gz/gps_target.py#L36)
- Starting coordinate must be copied from world file and modified [here](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/src/clearpath_gz/gps_target.py#L32)

To execute, run the following command:
```
ros2 run clearpath_gz gps_target.py
```

### [```gps_target_Racetrack.py```](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/src/clearpath_gz/gps_target_race_track.py)

This script takes in a .csv file consisting of a list of waypoints in the form: [Waypoint_Number, Latitude, Longitude] from the [/waypoints folder](https://github.com/daylanc/clearpath_simulator/tree/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/src/clearpath_gz/waypoints). These waypoints are read into a python pandas dataframe. The script iterates through the list and publishes the current waypoint target to a custom ros2 topic (/mors/gps_target) till the rover is close to the target. At this point, the next target is published. This process continues till the last waypoint is reached.

- Path to waypoints file can be modified [here](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/src/clearpath_gz/gps_target_race_track.py#L105)
- Distance tolerance can be modified [here](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/src/clearpath_gz/gps_target_race_track.py#L38). This distance determines how close the rover needs to be to the target for the script to move to the next waypoint.
- GPS target is published at 1 Hz, frequency can be modified [here](https://github.com/daylanc/clearpath_simulator/blob/c795aa54184b1e19c6a407190ebe6b19e6fa3ad1/clearpath_gz/src/clearpath_gz/gps_target_race_track.py#L45)

To execute, run the following command:
```
ros2 run clearpath_gz gps_target_race_track.py
```

To verify the scripts are running properly, look for ```/mors/gps_target``` topic:
```
ros2 topic list
ros2 topic echo /mors/gps_target
```
