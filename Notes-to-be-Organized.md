Issue running gazebo5 with Jade: https://github.com/ros-simulation/gazebo_ros_pkgs/issues/323

## Mapping with Vicon
ssh into turtlebot

On Turtlebot:  

    roslaunch turtlebot_bringup minimal.launch 
    roslaunch turtlebot_navigation gmapping_demo.launch

On Computer:  

    roslaunch ~/cops_and_robots/launch/vicon_sys.launch
    rosservice call /vicon_bridge/calibrate_segment deckard deckard 0 100 [subject segment z numdata]
    roslaunch turtlebot_rviz_viewers view_navigation.launch
    roslaunch turtlebot_teleop keyboard_teleop.launch