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

Last minute thoughts from home:
Using vicon to tf from map to odom and then robot_pose_ekf to tf from odom to base_footprint might not be the right thing to do, it seems like it might be the same transform twice (haven't checked, just a thought). If so, we might want to consider removing the ekf node (vicon_odom is a kalman filter already I think) and use the vicon_odom tf to be odom to base_footprint (change the parameters in the vicon_sys.launch file under the tf_remap node to go old: world new:odom), or alternatively just use the robot_pose_ekf odom to base_footprint tf. In either case we would generate a identity mapping from map to odom frame, probably via creating a tf_static node. Just a thought, haven't been able to check if that's the case. 

As far as mapping goes, the vicon_sys file is different because its outputting the /vo topic instead of /odom, so now the robot_pose_ekf might work and add an extra transform in to the mapping demo. I do think /odom was needed for something else as well though, so whatever needed it will need to remap the expected topic from /odom to /vo. Otherwise all it need was the vicon_bridge tf, which would explain why we didn't need to also calibrate the vicon_odom node. Still doesn't explain the phantom transform we had this morning though. I may also be miss remembering  exactly how the gmapping demo worked. Something to look into as well. If you want to run gmapping as it was done this morning, just change the ~odom > /vo line to ~odom > /odom in the vicon_sys.launch file, and follow the instructions above. Feel free to call me anytime, my phone will be on vibrate and I'll text if I can't answer. 