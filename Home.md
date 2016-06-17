Welcome to the ROS-queries-and-solutions wiki!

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

### Remove directory contents:
To remove the folder with all its contents(including all interior folders):

`rm -rf /path/to/directory`

To remove all the contents of the folder(including all interior folders) but not the folder itself:

`rm -rf /path/to/directory/*`

To remove all the "files" from inside a folder(not removing interior folders):

`rm -f /path/to/directory/*`

rm - stands for "remove"

-f - stands for "force" which is helpful when you don't want to be asked/prompted if you want to remove an archive, for example.

-r - stands for "recursive" which means that you want to go recursively down every folder and remove everything.
***
###Copy all content from one directory to another:
You can copy the content of a folder /source to another existing folder /dest with the command

`cp -a /source/. /dest/`
***
### Convert sensor_msg/pointcloud2 to  pcl::PointCloud\<pcl::PointXYZ> and vise versa:

```c++
// Convert to PCL data type from ros msg type to pcl/PointCloud<T>  and not the pcl/PointCloud2
pcl::PointCloud<pcl::PointXYZ>::Ptr cloud (new pcl::PointCloud<pcl::PointXYZ> ());
pcl::fromROSMsg (*cloud_msg, *cloud);

// Convert back to ros data type
sensor_msgs::PointCloud2 output;
pcl::toROSMsg(*cloud, output);
output.header.frame_id = "velodyne";
```