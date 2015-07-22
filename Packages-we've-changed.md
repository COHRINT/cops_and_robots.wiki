## On Deckard 
####turtlebot_bringup/launch/includes/create/mobile_base.launch.xml  
(called by turtlebot_bringup minimal.launch)  
Added
\<remap from="odom" to="tb_odom" />  
Changed "vo_true" to "true"  
**Removed all of robot_pose_ekf**

####turtlebot_bringup/launch/minimal.launch
Removed all of the rapp launch  
Passed arg name to robot.launch.xml  
Removed include of netbook.launch  
Passed all arg names from move_base.launch.xml to include robot_name 

####turtlebot_bringup/launch/includes/robot.launch.xml
Added tf_prefix parameter to robot_state_publisher with robot_name

## On Host computer
####Vicon_odom node
vicon_odom.cpp to have working covariances, now reads from vicon_bridge
####Vicon (NOW UNUSED)
Changed vicon ip address in launch file and vicon.cpp 
####Vicon_bridge
Changed vicon ip address in launch file