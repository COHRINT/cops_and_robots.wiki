Issue running gazebo5 with Jade: https://github.com/ros-simulation/gazebo_ros_pkgs/issues/323

## Navigating with Vicon 
This is not final, be careful-  
Todo: Adjust Origin of yaml file, investigate timestamp errors?, upload all files to git.
We should also create a full set of our own launch files in there own package, including the ones in other packages we modified, especially the mobile_base.launch.xml

ssh into deckard  
Before anything else, run: 

    sudo ntpdate ntp.ubuntu.com

on both computers. Make sure you are setting turtlebot_master as well for the stuff run on the computer

On Deckard: 

    (1) roscore
    (4) roslaunch ~/cops_and_robots/launch/vicon_nav.launch

On Computer:  

    (2) roslaunch ~/cops_and_robots/launch/vicon_sys.launch
    (3) rosservice call /vicon_bridge/calibrate_segment deckard deckard 0 100
    (5) roslaunch turtlebot_rviz_launchers view_navigation.launch
    (6) roslaunch turtlebot_teleop keyboard_teleop.launch
