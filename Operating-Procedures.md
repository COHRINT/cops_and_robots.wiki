## Turtlebot Teleop Setup
Full Tutorial:
http://wiki.ros.org/Robots/TurtleBot?distro=indigo

Make sure all of the setup has been completed

Matt’s setup:
In ~/catkin_ws/devel/setup.bash

    # Export the turtlebot variables
    export TURTLEBOT_BASE=create
    export TURTLEBOT_STACKS=circles
    export TURTLEBOT_3D_SENSOR=kinect
    export TURTLEBOT_SERIAL_PORT=/dev/ttyUSB0

In bash.rc

    # Turtlebot Master
    turtlebot_master () {
        export ROS_HOSTNAME=192.168.20.20
        export ROS_MASTER_URI=http://192.168.20.91:11311
    }


Once the turtlebot has been turned on

1. SSH to odroid@deckard (password hint: horned)
1. roslaunch turtlebot_bringup minimal.launch --screen (or others, tab complete) 
1. Open a new terminal window
1. turtlebot_master
1. roslaunch turtlebot_teleop keyboard_teleop.launch

Extras

1. Use turtlebot_rviz_launchers view_robot.launch
1. Use turtbebot_bringup 3dsensor.launch

## Vicon Tracking
Using https://github.com/ethz-asl/vicon_bridge and https://github.com/kdhansen/aau_gazebo_vicon

**NEEDS MAJOR REVISION - DO NOT TRUST THE CONTENT BELOW**
---

## Launching the camera

Ensure the following ROS nodes are launched:

    roscore
    roslaunch openni_launch openni.launch
    rosrun mjpeg_server mjpeg_server
    roslaunch rosbridge_server rosbridge_websocket.launch
    
## Launching the map

Ensure the following ROS nodes are launched:

    roscore
    rosrun map_server map_server /opt/ros/hydro/share/rail_maps/maps/ilab.pgm 0.05
    rosrun map_server map_server cops_and_robots/maps/fleming.JPEG 135.5
    roslaunch rosbridge_server rosbridge_websocket.launch
    roslaunch vicon_bridge vicon.launch

Note that the map can be arbitrarily set to another one. The 135.5 term is the number of pixels per meter. Also, the Vicon Tracker software should be up, properly calibrated and volume centered.

## Launching the Control

Ensure the following ROS nodes are launched:

    roscore
    roslaunch rosbridge_server rosbridge_websocket.launch
    rosrun cops_and_robots websocket_interface.py

And visit [the interface page](http://www.nckswt.com/main/projects/robotwebtools/interface.php).