# SLAM Module documentation
[SLAM demonstration](https://youtu.be/MLCrQq13dY8)

This document contains the basic information that should allow newcomers to become familiar with the MUR driverless slam package.

The slam package is primarily developed by Jack McRobbie. It contains a ROS-melodic based implementation of ekf-slam. Currently the best resource I know of to study the implementation of this slam algorithm is _Probabilistic robotics_ (Sebastian Thrun, Dieter Fox, Wolfram Burgard). You should be able to find a copy online. Reading it is worth your time.

## Prerequisites for getting up to speed. 
There are a few main things to get up to speed on. 
1. c++ (I recommend accelerated c++ as a good textbook for getting started here, you should be able to find a copy online)
2. ROS Learning ROS can be challenging for newcomers. Look at the tutorials and go through the installation process yourself. [ROS here](https://www.ros.org)
3. Linux, Linux is the platform of choice for our application, being familiar with how to use the terminal is a must.  
4. GIT - use of git is our tool for version controlling the software we write. You can use the command line, or a gui like [gitahead](https://gitahead.github.io/gitahead.com/). A tutorial for git can be found [here](https://rogerdudler.github.io/git-guide/) 

## ROS integration

The implementation of the SLAM algorithm is tightly coupled to the ROS environment. Some reworking would be required to make it run in an alternative framework. This ROS module makes use of a number of different ROS message types and configurations some are standard, some are not. 
**The main ones are**
* [PointCloud2](http://docs.ros.org/melodic/api/sensor_msgs/html/msg/PointCloud2.html)
* [cone_msg](https://github.com/MURDriverless/mur_common/blob/master/msg/cone_msg.msg) (custom - defined in the following section) 
* [Pose](http://docs.ros.org/melodic/api/geometry_msgs/html/msg/Pose.html)

### Structure of the cone_msg

```
# Ros header, contains time stamp and frame
Header header
# Array of values corresponding to each cone and its position and type
float32[] x
float32[] y
string[] colour
string frame_id
```
### Building and running

The code on the develop branch is the most up to date. The code on the master branch is the most stable and is intended for releases (currently no releases exist, so use the develop branch).

the repo should be set up as in a traditional ros workspace. Under the src directory you should include. 
* SLAM (this package)
* [mur_common](https://github.com/MURDriverless/mur_common) this is a dependency. 

The workspace can then be built by using `catkin build` or `catkin_make`.   

### SLAM itself

The purpose of this repository is to track and generate maps of the cones that make up the track. While simultaneously keeping track of the vehicles location within that map hence, Simultaneous Localization and mapping -SLAM. The study of SLAM is quite diverse and employs a number of different methods that can be used to address this issue. A number of materials do a better job of introducing SLAM to the uninitiated than this on-boarding document will, so I wont attempt to reinvent the wheel. Instead I will discuss some of the specific implementation details for mur slam, its shortcomings, and direct you to underlying theory that will be useful for pulling everything together. 

![SLam architecture](https://murdriverless.github.io/assets/img/slam/MUR-20D-ROS.png)

Slam sits in the conceptual centre of the autonomous software, tieing together all of the sensor information and feeding it to the control and optimization modules in the system. 
