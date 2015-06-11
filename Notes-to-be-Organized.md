Issue running gazebo5 with Jade: https://github.com/ros-simulation/gazebo_ros_pkgs/issues/323

## Mapping with Vicon
ssh into turtlebot

On Turtlebot:  

    (1) sudo ntpdate ntp.ubuntu.com 
    (2) roslaunch turtlebot_bringup minimal.launch 
    (5) roslaunch turtlebot_navigation gmapping_demo.launch

On Computer:  

    (3) roslaunch ~/cops_and_robots/launch/vicon_sys.launch
    (4) rosservice call /vicon_bridge/calibrate_segment deckard deckard 0 100 # subject segment z offset number of data points)
    (6) roslaunch turtlebot_rviz_viewers view_navigation.launch
    (7) roslaunch turtlebot_teleop keyboard_teleop.launch



## Navigating with Vicon (For Nick)
Modified file on Deckard: turtlebot_bringup/launch/includes/create/mobile_base.launch.xml  
Changed "vo_used" to "true" - Since its on deckard, you don't need to worry about it.

Modified file for Vicon_odom node: vicon_odom.cpp to have working covariances. Be sure to do the same for yours, the file was added to cops_and_robots/.  

vicon_nav needs to be pushed from deckard to git, so the map defaults to the Naked_clue_world.yaml.

vicon_nav.launch was based off of amcl_demo.launch. It calls the fake localization node, which takes odometry. **Just realized that it's probably still looking for /odom, not /vo,** which we changed in the vicon_sys.launch file at the bottom. Change the line that reads:

    <remap from="base_pose_ground_truth" to="odom"/> 
to read:

    <remap from="base_pose_ground_truth" to="vo"/>  
and it should work. 

On Turtlebot: 

    (1) sudo ntpdate ntp.ubuntu.com
    (2) roslaunch turtlebot_bringup minimal.launch
    (5) roslaunch cops_and_robots/vicon_nav.launch

On Computer:

    (3) roslaunch cops_and_robots/launch/vicon_sys.launch
    (4) rosservice call /vicon_bridge/calibrate_segment deckard deckard 0 100  (subject segment z offset number of data points)
    (6) roslaunch turtlebot_rviz_viewers view_navigation.launch
    (7) roslaunch turtlebot_teleop keyboard_teleop.launch (for safety)

Todo: Adjust Origin of yaml file, investigate timestamp errors?, upload all files to git.
We should also create a full set of our own launch files in there own package, including the ones in other packages we modified, especially the mobile_base.launch.xml
