This page provides with useful ROS tricks and tips:

### Good tutorials to read:
1. [http://correll.cs.colorado.edu/?p=2807](http://correll.cs.colorado.edu/?p=2807)
2. [https://www.clearpathrobotics.com/assets/guides/ros/](https://www.clearpathrobotics.com/assets/guides/ros/)
3. [ROS cheatsheet](http://www.clearpathrobotics.com/ros-cheat-sheet)

***

### Check frame_id of pointcloud:
Run the following on terminal but substitute <point_cloud_topic> with appropriate topic name:
```
$ rostopic echo -n 1 <point_cloud_topic>/header/frame_id
```
Create a new tf frame linked to /map:
```
$ rosrun tf static_transform_publisher 0 0 0 0 0 0 /map <point_cloud_frame_id> 100
```

***