## Launching the camera

Ensure the following ROS nodes are launched:

    roscore
    roslaunch openni_launch openni.launch
    rosrun mjpeg_server mjpeg_server
    roslaunch rosbridge_server rosbridge_websocket.launch
    
## Launching the map

Ensure the following ROS nodes are launched:

    roscore
    rosrun map_server map_server /opt/ros/hydro/share/rail_maps/maps/ilab.pgm 0.05
    rosrun map_server map_server cops_and_robots/maps/fleming.JPEG 135.5
    roslaunch rosbridge_server rosbridge_websocket.launch
    roslaunch vicon_bridge vicon.launch

Note that the map can be arbitrarily set to another one. The 135.5 term is the number of pixels per meter. Also, the Vicon Tracker software should be up, properly calibrated and volume centered.

## Launching the Control

Ensure the following ROS nodes are launched:

    roscore
    roslaunch rosbridge_server rosbridge_websocket.launch
    rosrun cops_and_robots websocket_interface.py

And visit [the interface page](http://www.nckswt.com/main/projects/robotwebtools/interface.php).