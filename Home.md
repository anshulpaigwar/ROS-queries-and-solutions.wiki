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
***

### Configuring ubuntu for a better user experience:

#### Here are few things you should do while installing ubuntu: 

1. If you are a newbie and installing ubuntu first time you should do some study before start with watch few videos example:[video_1](https://www.youtube.com/watch?v=hOz66FC0pWU) [video_2](https://www.youtube.com/watch?v=mOtMOws7GJg) [video_3](https://www.youtube.com/watch?v=K6CXT7spLxg).
2. While creating partition during ubuntu installation process important things are to keep swap_area twice the size as your ram and I would also recommend you to manually allocate space for root(/) and home directories (/home). 20 Gb is enough for root (place where ubuntu is installed and all your libraries reside here ) but you should allocate more space to home (place where all your media files exist).
3. If you are new to linux file system you should read this:[link-1](http://askubuntu.com/questions/138547/how-to-understand-the-ubuntu-file-system-layout) [link-2](https://www.quora.com/What-is-the-purpose-of-each-folder-in-the-root-of-an-Ubuntu-installation).
4. If you are new to ubuntu command line you should go through [this](https://help.ubuntu.com/community/UsingTheTerminal) first.

#### Following things are my personal recommendations are optional but these things would surely make your life easy: 
1. An extremely handy tool :: Incremental history searching:

In terminal enter:
````
gedit  ~/.inputrc
````
Then copy paste and save:

````
"\e[A": history-search-backward
"\e[B": history-search-forward
"\e[C": forward-char
"\e[D": backward-char
````
From now on, and many agree this is the most useful terminal tool, it saves you a lot of writing/memorizing...

All you need to do to find a previous command is to enter say the first two or three letters and upward arrow will take you there quickly:

Say I want:

````
for f in *.mid ; do timidity "$f"; done
````
All I need to do is enter:
````
fo
````
And hit upward arrow command will soon appear.
***

2. Go to software center and install following:
 * Chromium browser (definetly the best browser)
 * Synaptic Package manager (very useful to check broken packages and repair them)
 * VLC player (yeah supports all kind of video and music file)
 * Record my desktop (very handy tool to record screen results of your project)
 * Geany (very lightweight and easy to use ide for all your codes)
 * UGet (IDM for ubuntu)

3. Another thing you might consider to install is Foxit_reader for pdfs. If you read lot of research paper this supports annotations and text highlighting. (similar to adobe reader) Foxit reader is not available on software center but you can get it from its official website.

***
### Rosbag tips:
1. Always play bag file with --clock to avoid the issues with time stamps:
````
$ rosparam set use_sim_time true
$ rosbag play bagfile.bag --clock --loop
````