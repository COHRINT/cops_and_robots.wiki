Issue running gazebo5 with Jade: https://github.com/ros-simulation/gazebo_ros_pkgs/issues/323

## Navigating with Vicon (working version!)
**This is not final, be careful-**  
**Todo:**
* See if time errors return. 
* Adjust obstacle avoidance parameters 
* Adjust costmap to be more defined (black, not grey walls) 
* Adjust vicon cameras so there are no deadzones  
* Organize all of the packages and files that we have modified so that they are easily used on a new computer (especially the files in the turtlebot_bringup and turtlebot_navigation packages)

ssh into deckard  
Before anything else, run: 

    sudo ntpdate ntp.ubuntu.com

on both computers to make sure the times are synced.

On Deckard: 

    (1) roscore
    (4) roslaunch ~/cops_and_robots/launch/vicon_nav.launch

On Computer: (make sure Deckard is set as the master)

    (2) roslaunch ~/cops_and_robots/launch/vicon_sys.launch
    (3) rosservice call /vicon_bridge/calibrate_segment deckard deckard 0 100
    (5) roslaunch turtlebot_rviz_launchers view_navigation.launch
    (6) roslaunch turtlebot_teleop keyboard_teleop.launch
