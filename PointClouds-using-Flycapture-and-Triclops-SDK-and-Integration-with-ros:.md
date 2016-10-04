This tutorial describes how to get Realtime Pointcloud generation from bumblebee XB3 stereo camera using PointGrey's Flycapture and Triclops SDK. This tutorial also describes how to integrate these SDKs with ROS.

* **FlyCapture**: Is an SDk to control and acquire images from Point Grey USB 3.0, GigE, FireWire, and USB 2.0 cameras using the same API under 32- or 64-bit Windows or Linux.

* **Triclops**: The Triclops™ SDK is included with all Point Grey IEEE-1394 Stereo Vision products and is used to provide real-time depth range images using stereo vision technology.

# Installing Triclops and Flycapture SDK:
1) Download both the software packages from Point Grey website according to your camera model and operating system. [Link](https://www.ptgrey.com/support/downloads)

2) First install Flycapture SDK, follow this [link](https://www.ptgrey.com/tan/10548) for the tutorial.

3) Next install Triclops SDK. Follow the instructions for installation in README File included with the package.

I would encourage you to build and try running all the example programs included with Triclops SDK.

stereoto3dpoints.cpp captures a stereo image from bumblebee XB3, generate 3D pointcloud and write it into a file. Our main task would be to change the code to get stream of stereo images,generate pointcloud continuously and publish them as Sensor_msgs::pointcloud on a ROS topic.

# Integration with ROS:

* **PCL:**

We will be using PCL libraries for further processing of pointcloud we need to include PCL library and link it. Follow [this](http://wiki.ros.org/pcl/Tutorials) tutorial to link PCL library to your ROS package:

* **OpenCV:**

We will also be using OpenCV for pre-processing the stereo images before using them to generate pointcloud. Follow [this](http://wiki.ros.org/cv_bridge/Tutorials/UsingCvBridgeToConvertBetweenROSImagesAndOpenCVImages) tutorial to interface OpenCV with ROS.

* **Triclops and Flycapture:**

Triclops SDK is built using 'Make' file system and uses 'makefile' for the instructions to build the programs. While ROS use CMake file system and uses 'CMakeLists' for instruction to built the codes. Check the file below to interface Triclops and Flycapture wit ROS.

In your 'CMakeLists.txt':

* [CMakeLists.txt](https://github.com/anshulpaigwar/stereovision/blob/master/CMakeLists.txt)

```cmake

cmake_minimum_required(VERSION 2.8.3)
project(inria)

find_package(catkin REQUIRED COMPONENTS
  pcl_conversions
  pcl_ros
  rospy
  sensor_msgs
  std_msgs
  tf
  camera_info_manager
  image_transport
  roscpp
  cv_bridge
  laser_geometry
)

find_package(OpenCV REQUIRED)
find_package(Boost)
find_package(Boost REQUIRED COMPONENTS system filesystem thread)

find_package(PCL REQUIRED )
link_directories(${PCL_LIBRARY_DIRS})
add_definitions(${PCL_DEFINITIONS})
link_directories(/usr/local/lib)

include_directories(
  ${catkin_INCLUDE_DIRS}
  ${PCL_INCLUDE_DIRS}
)

include_directories(/usr/local/include/opencv)
include_directories(/usr/local/include/opencv2)

#Include triclops and flycapture directories
include_directories(/usr/include/triclops)
include_directories(/usr/include/flycapture)

add_executable(triclops_my_code src/stereo/triclops_my_code.cpp)
target_link_libraries(triclops_my_code ${catkin_LIBRARIES} ${roscpp_LIBRARIES} ${PCL_LIBRARIES} ${OpenCV_LIBS} ${Eigen3_LIBRARIES} ${Boost_LIBRARIES})
target_link_libraries(triclops_my_code /usr/lib/libtriclops.so /usr/lib/libflycapture.so 
                   /usr/lib/libflycapture2bridge.so /usr/lib/x86_64-linux-gnu/libpthread.so 
                  /usr/lib/x86_64-linux-gnu/libdl.so /usr/lib/libpnmutils.a)

```


![Stereo to pointcloud](https://github.com/anshulpaigwar/stereovision/blob/master/wiki/pointgrey1.png).

# The Code and explanation:

* Original code: [stereoto3dpoints.cpp]()

* Modified code: [triclops_stereo_pcl_live.cpp](https://github.com/anshulpaigwar/stereovision/blob/master/src/stereo/triclops_stereo_pcl_live.cpp)

### Modifications: 
**Includes:**
```cpp
// point grey specific  includes
#include <triclops.h>
#include <fc2triclops.h>
#include <stdio.h>
#include <stdlib.h>

// ros specific includes
#include <ros/ros.h>
#include <sensor_msgs/Image.h>
#include <image_transport/image_transport.h>
#include <sensor_msgs/image_encodings.h>

// PCL specific includes
#include <sensor_msgs/PointCloud2.h>
#include <pcl_conversions/pcl_conversions.h>
#include <pcl/stereo/stereo_matching.h>
#include <pcl/point_cloud.h>
#include <pcl/point_types.h>
#include <pcl/common/transforms.h> 
#include <boost/foreach.hpp>
#include <Eigen/Dense>
#include <math.h>
#include <pcl/ModelCoefficients.h>
#include <pcl/filters/extract_indices.h>
#include <pcl/filters/passthrough.h>
#define PI 3.14159265

using namespace Eigen;
using namespace sensor_msgs;
using namespace std;
```
**Main function:**
```cpp

int
main( int argc , char** argv )
{
	
	// Initialize ROS
	ros::init (argc, argv, "generate_pointcloud");
        ros::NodeHandle nh;
	// Create a ROS publisher for the output point cloud
	pub = nh.advertise<sensor_msgs::PointCloud2> ("/zoe/velodyne_points", 1);
  
	TriclopsInput triclopsColorInput, triclopsMonoInput;
	TriclopsContext triclops;
	
	FC2::Camera camera; // create a camera object to store camera info
	FC2::Image grabbedImage;
	
	// connect to available camera
	camera.Connect();
	
	// configure camera which baseline to use
	if ( configureCamera( camera ) )
	{
		return EXIT_FAILURE;
	}

   
   
	// generate the Triclops context i.e get the calibration file from camera and store in triclops variable
	if ( generateTriclopsContext( camera, triclops ) )
	{
		return EXIT_FAILURE;
	}
	
	// start capturing the images from camera and store them into buffer.
	FC2::Error fc2Error = camera.StartCapture();
	if (fc2Error != FC2::PGRERROR_OK)
	{
		return FC2T::handleFc2Error(fc2Error);
	}
	

	    
	while (ros::ok())
   {
		// Get the latest image from the buffer
		fc2Error = camera.RetrieveBuffer(&grabbedImage);
		
		if (fc2Error != FC2::PGRERROR_OK)
		{
			return FC2T::handleFc2Error(fc2Error);
		}
		
		
	    // Container of Images used for processing
	    ImageContainer imageContainer;
	
	    // generate triclops inputs from grabbed image
	    if ( generateTriclopsInput( grabbedImage, 
	                                imageContainer,
	                                triclopsColorInput, 
	                                triclopsMonoInput ) 
	       )
	    {
			return EXIT_FAILURE;
	    }
	    
	    // output image disparity image with subpixel interpolation
	    TriclopsImage16 disparityImage16;
	
	    // carry out the stereo pipeline 
	    if ( doStereo( triclops, triclopsMonoInput, disparityImage16 ) )
	    {
			return EXIT_FAILURE;
	    }
	
	
	    // clear the previously stored data in cloud
	    cloud->clear();
	
	
	    // push 3d points into cloud
	    if ( save3dPoints( grabbedImage, triclops, disparityImage16, triclopsColorInput ) )
	    {
			return EXIT_FAILURE;
	    }

		// Convert back to ros data type
		sensor_msgs::PointCloud2 output;
		pcl::toROSMsg(*cloud, output);
		output.header.frame_id = "bumblebee";

		// Publish the data
		pub.publish(output);
		
		ros::spinOnce();
  }


    // Close the camera and disconnect
    camera.StopCapture();
    camera.Disconnect();
   
    // Destroy the Triclops context
    TriclopsError te;
    te = triclopsDestroyContext( triclops ) ;
    _HANDLE_TRICLOPS_ERROR( "triclopsDestroyContext()", te );
         
    return 0;   
}

```

**Setting the baseline/ StereoCamera Mode  used of bumblebee XB3 :**

* **TWO_CAMERA = 1**
Two images are captured with Mono16 pixel format for monochrome cameras and Raw16 pixel format for color cameras. For two sensors cameras, images are transmitted in right-left order. If this mode is selected for three sensors cameras, it will be changed to TWO_CAMERA_NARROW mode. 
     
* **TWO_CAMERA_NARROW** 
Two images are captured with Mono16 pixel format for monochrome cameras and Raw16 pixel format for color cameras. This mode is available for three sensors cameras. The image are captured by the right and center sensors.
    
* **TWO_CAMERA_WIDE**  
Two images are captured with Mono16 pixel format for monochrome cameras and Raw16 pixel format for color cameras. This mode is available for three sensors cameras. The image are captured by the right and left sensors.
      
* **THREE_CAMERA**
Three images are captured with RGB8 pixel format for monochrome cameras and 8-bit Bayer interleaved pixel format for color cameras. 
      

```cpp
int configureCamera( FC2::Camera & camera )
{
	FC2T::ErrorType fc2TriclopsError;	      
	FC2T::StereoCameraMode mode = FC2T::TWO_CAMERA_WIDE; // change camera mode here
    fc2TriclopsError = FC2T::setStereoMode( camera, mode );
    if ( fc2TriclopsError )
    {
        return FC2T::handleFc2TriclopsError(fc2TriclopsError, "setStereoMode");
    }
    return 0;
}
```

**Save3dPoints as pcl::PointCloud<pcl::PointXYZ> format and then publish:**

```cpp
int save3dPoints( FC2::Image      const & grabbedImage, 
                  TriclopsContext const & triclops, 
                  TriclopsImage16 const & disparityImage16, 
                  TriclopsInput   const & colorData )
{
    TriclopsImage monoImage = {0};
    TriclopsColorImage colorImage = {0};
    TriclopsError te;

    float            x, y, z; 
    int              nPoints = 0;
    int	             pixelinc ;
    int	             i, j, k;
    unsigned short * row;
    unsigned short   disparity;

    // Rectify the color image if applicable
    bool isColor = false;
    if ( grabbedImage.GetPixelFormat() == FC2::PIXEL_FORMAT_RAW16 )
    {
        isColor = true;
        te = triclopsRectifyColorImage( triclops, 
                                        TriCam_REFERENCE, 
	                                    const_cast<TriclopsInput *>(&colorData), 
	                                    &colorImage );
        _HANDLE_TRICLOPS_ERROR( "triclopsRectifyColorImage()", te );
    }
    else
    {
        te = triclopsGetImage( triclops,
	                            TriImg_RECTIFIED,
	                            TriCam_REFERENCE,
	                            &monoImage );
        _HANDLE_TRICLOPS_ERROR( "triclopsGetImage()", te );
    }
    
    // Determine the number of pixels spacing per row
    pixelinc = disparityImage16.rowinc/2;
    
    
    //create pointXYZ container to store x y z values so as to push them into cloud
    pcl::PointXYZ point;
    
    // save to cloud
    for ( i = 0; i < disparityImage16.nrows; i++ )
    {
        row = disparityImage16.data + i * pixelinc;
        for ( j = 0; j < disparityImage16.ncols; j++ )
        {
            disparity = row[j];

            // do not save invalid points
            if ( disparity < 0xFF00 )
            {
                // convert the 16 bit disparity value to floating point x,y,z
                triclopsRCD16ToXYZ( triclops, i, j, disparity, &x, &y, &z );
                
                point.x = x;
                point.y = y;
                point.z = z;
                cloud->points.push_back(point);

            }
        }
    }

    return 0;

}

```