## On Deckard 
###turtlebot_bringup/launch/includes/create/mobile_base.launch.xml  
(called by turtlebot_bringup minimal.launch)  
Added
\<remap from="odom" to="tb_odom" />  
Changed "vo_true" to "true"

###turtlebot_bringup/launch/minimal.launch
Removed all of the rapp launch

## On Host computer
###Vicon_odom node
vicon_odom.cpp to have working covariances
###Vicon
Changed vicon ip address in launch file and vicon.cpp
###Vicon_bridge
Changed vicon ip address in launch file