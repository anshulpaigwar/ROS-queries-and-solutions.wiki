This page provides with useful ROS tricks and tips:

## Good tutorials to read:
1. [http://correll.cs.colorado.edu/?p=2807](http://correll.cs.colorado.edu/?p=2807)
2. [https://www.clearpathrobotics.com/assets/guides/ros/](https://www.clearpathrobotics.com/assets/guides/ros/)
3. [ROS cheatsheet](http://www.clearpathrobotics.com/ros-cheat-sheet)
4. [Ros tutorial robohow](https://robohow.eu/_media/meetings/first-integration-workshop/ros-tutorial.pdf)

***
## Rosbag tips:
Rosbag is a set of tools for recording from and playing back to ROS topics. To underderstand how to record and playback bagfiles and also other various features check [this](http://wiki.ros.org/rosbag/Commandline) command line tutorial on ROS website.

1. Always play bag file with --clock to avoid the issues with time stamps:
````
$ rosparam set use_sim_time true
$ rosbag play bagfile.bag --clock --loop
````

2.You want to playback only few topics from the bagfile, well to achieve that you can remap the names of those topics to something that your nodes won't subscribe.
````
rosbag play bagfile.bag topic_name_to_remap:=my_topc_dev_null_no_one_will_subscribe_this
````

3.You want to create another bag containing only few filtered essential topics to reduce the size of bag and load on your PC causing freezing of bag:
````
rosbag filter old_bag.bag new_bag.bag "topic == '/stereo/left/image_rect' or topic == '/stereo/right/image_rect' or topic == '/stereo/left/camera_info' or topic ==  '/stereo/right/camera_info'"
````
***
## Convert sensor_msg/pointcloud2 to  pcl::PointCloud\<pcl::PointXYZ> and vise versa:

```c++
// Convert to PCL data type from ros msg type to pcl/PointCloud<T>  and not the pcl/PointCloud2
pcl::PointCloud<pcl::PointXYZ>::Ptr cloud (new pcl::PointCloud<pcl::PointXYZ> ());
pcl::fromROSMsg (*cloud_msg, *cloud);

// Convert back to ros data type
sensor_msgs::PointCloud2 output;
pcl::toROSMsg(*cloud, output);
output.header.frame_id = "velodyne";
```
***
## Check frame_id of pointcloud:
Run the following on terminal but substitute <point_cloud_topic> with appropriate topic name:
```
$ rostopic echo -n 1 <point_cloud_topic>/header/frame_id
```
Create a new tf frame linked to /map:
```
$ rosrun tf static_transform_publisher 0 0 0 0 0 0 /map <point_cloud_frame_id> 100
```
***