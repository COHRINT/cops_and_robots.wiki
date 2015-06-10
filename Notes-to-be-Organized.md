Issue running gazebo5 with Jade: https://github.com/ros-simulation/gazebo_ros_pkgs/issues/323

## Mapping with Vicon
ssh into turtlebot

On Turtlebot:  

    (1) sudo ntpdate ntp.ubuntu.com 
    (2) roslaunch turtlebot_bringup minimal.launch 
    (5) roslaunch turtlebot_navigation gmapping_demo.launch

On Computer:  

    (3) roslaunch ~/cops_and_robots/launch/vicon_sys.launch
    (4) rosservice call /vicon_bridge/calibrate_segment deckard deckard 0 100 [subject segment z numdata]
    (6) roslaunch turtlebot_rviz_viewers view_navigation.launch
    (7) roslaunch turtlebot_teleop keyboard_teleop.launch