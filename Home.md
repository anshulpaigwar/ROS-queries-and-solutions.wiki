Welcome to the ROS-queries-and-solutions wiki!

### Check frame_id of pointcloud:
Run the following on terminal but substitute <point_cloud_topic> with appropriate topic name:
```
$ rostopic echo -n 1 <point_cloud_topic>/header/frame_id
```
Create a new tf frame linked to /map:
```
$ rosrun tf static_transform_publisher 0 0 0 0 0 0 /map <point_cloud_frame_id> 100
```