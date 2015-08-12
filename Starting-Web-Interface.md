**1. Launch gazebo world**

	roslaunch gazebo_ros clue_vicon_world.launch


**2. Launch vicon bridge**

	roslaunch vicon_bridge vicon.launch


**3. Start gzweb (from home/user directory)**

	./gzweb/start_gzweb.sh


**4. ROS image topics**

	→ rosbridge_server and web_video_server must be launched on COHRINT's computer to publish 

	→ These are in the vicon_sys giant launch file


**5. Then open or reload the browser (local host)**

	127.0.0.1/web_interface



**Other notes:**

→ To stop gzweb (from home/user directory) ./gzweb/stop_gzweb.sh

→ Make sure connected to correct wifi

→ If strange things are happening reload the browser