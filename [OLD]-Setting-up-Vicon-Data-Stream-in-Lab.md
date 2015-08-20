## Vicon SDK

### OS X 10.9 
Command for compiling Vicon's SDK on OS X Mavericks. Don't forget the library include!

`g++ ViconDataStreamSDK_CPPTest.cpp -mmacosx-version-min=10.4 -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.9.sdk -arch i386 -arch x86_64 -O2 -lViconDataStreamSDK_CPP -L .
`

### Linux
Grab the [Datastream SDK](https://github.com/ethz-asl/ros-drivers/tree/master/vicon_bridge/vicon_sdk).
Clone to computer and modify the header of  YOURPATH/ros-drivers/vicon_bridge/vicon_sdk/vicon_datastream_SDK_1.2.59611_x64/ViconDataStreamSDK_CPPTest.cpp by removing 

    #include <Vicon.../Client.h>

and adding
    
    #include "Client.h"
    #include <unistd.h>

Change line 104 to read:

    std::string HostName = "192.168.20.191:801";

Then, while in the YOURPATH/ros-drivers/vicon_bridge/vicon_sdk/vicon_datastream_SDK_1.2.59611_x64/ folder:

    cp libViconDataStreamSDK_CPP.so /usr/lib/
    g++ ViconDataStreamSDK_CPPTest.cpp -L . -lViconDataStreamSDK_CPP -o vicontest.ex

Run ./vicontest.ex to test for data.

## ROS using vicon_bridge package
clone https://github.com/ethz-asl/vicon_bridge.git into your ROS workspace, catkin_make and source the workspace again (if its in your .bashrc, just close the terminal and reopen it).

Edit the vicon_bridge/launch/vicon.launch to have the correct port (192.168.20.191:801). In terminal do 

    roslaunch vicon_bridge vicon.launch

If you are using Vicon Odometry as well, you will need to rename the vicon_bridge node, which can be done in the launch file.
## Vicon Odometry
**Now majorly changed, will push a catkin_ws version soon**
Follow the steps in this tutorial to set up a rosbuild workspace:  
http://wiki.ros.org/catkin/Tutorials/using_rosbuild_with_catkin#rosbuild_workspace_on_top_of_catkin_workspace  
Then follow the steps in  http://wiki.ros.org/catkin/Tutorials/using_rosbuild_with_catkin#Getting_rosbuild_Package_Sources  
using this git:  https://github.com/kartikmohta/vicon.git. Instead of naming it gmapping, call it vicon.

make sure .bashrc has the following line: export ROS_PACKAGE_PATH=/home/user/catkin_ws/src:/opt/ros/indigo/share:/opt/ros/indigo/stacks:/home/user/rosbuild_ws/vicon/ros

In the /home/user/rosbuild_ws/vicon/ros/vicon/src/vicon.cpp file, change the line with the address 'alkaline' to '192.168.20.191:801'.

To test:
Run both the vicon node and the vicon_odom node to get odometry data. Remember to pass the model name argument to the vicon_odom node.