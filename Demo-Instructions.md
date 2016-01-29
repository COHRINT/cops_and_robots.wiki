##Demo Version
    

###Preparation:  

1. Check wifi load, restart router if necessary. Make sure you can ssh into all other computers.  
2. Calibrate Vicon system  
3. Align Deckard at the origin facing the positive x direction (towards the door).  

###Tyrell-Corp Setup  
Open 4 Terminals:

**Terminal 1: Vicon and roscore**  
In one window,
 
    set_indigo
    roscore 

In the next window, 

    set_indigo
    cd catkin_ws/src/cops_and_robots_ros/launch/ 
    roslaunch vicon_sys.launch 

In final window, 

    rosservice call /vicon_bridge/calibrate_segment deckard deckard 0 100 

After vicon_sys.launch has been launched, you can start up the web browser. 

**Terminal 2: Cop and Cameras**  
In first window,

    ssh deckard
    sudo ntpdate -uv ntp.ubuntu.com
    roslaunch cops_and_robots/launch/vicon_nav.launch 

In second window,

    ssh pi@cam1 'roslaunch usb_cam usb_cam-test.launch'
    ssh pi@cam2 'roslaunch usb_cam usb_cam-test.launch'
    ssh pi@cam3 'roslaunch usb_cam usb_cam-test.launch' 

**Terminal 3: Rviz and Teleop**  
In first window, 

    set_indigo
    rosrun rviz rviz

and under file menu open config /matt/.rviz/dcam_and_prob.rviz
or 

    roslaunch turtlebot_rviz_launchers view_navigation.launch

Adjust topic names to include /deckard/ at the beginning (/map becomes /deckard/map),
and add image windows for deckard/image and /python_probability_map 

In second window,

    set_indigo
    cd catkin_ws/src/cops_and_robots_ros/launch
    roslaunch logitech.launch

**Terminal 4: Python Code**  
Check config file, make sure all topics and ROS booleans are correct

    set_indigo
    set_cnr_virtualenvironment
    cd catkin_ws/src/cops_and_robots_ros/src/cops_and_robots

Once everything else is up and you are ready to go,

    python main.py
    


