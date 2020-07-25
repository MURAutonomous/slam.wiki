# SLAM Module documentation

This document contains the basic information that should allow newcomers to become familiar with the MUR driverless slam package.

The slam package is primarily developed by Jack McRobbie. It contains a ROS-melodic based implementation of ekf-slam. Currently the best resource I know of to study the implementation of this slam algorithm is _Probabilistic robotics_ (Sebastian Thrun, Dieter Fox, Wolfram Burgard). You should be able to find a copy online. Reading it is worth your time.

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