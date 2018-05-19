The ZED camera is a stereo camera that can be purchased off the shelf from [StereoLabs](http://stereolabs.com/). It is capable of generating depth maps as well as running a proprietary SLAM algorithm using any CUDA enabled GPU. Its SDK is available for the Jetson and is installed by `tools/installer/install-zed.yml`. There is a [ROS wrapper](https://github.com/stereolabs/zed-ros-wrapper) that we use that publishes the important parts for us.


### Depth images
The ZED publishes depth images as grayscale images to a topic. It publishes at a high rate, around 60 FPS.

### Odometry
The ZED provides the results of its visual odometry on `/zed/odom` which is the result of fusing the internal IMU data of the camera with the vision. The ZED publishes the odometry with the covariance matrix predetermined in the launch file.