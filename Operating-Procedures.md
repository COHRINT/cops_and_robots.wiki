## Launching the camera

Ensure the following ROS nodes are launched:

    roscore
    roslaunch openni_launch openni.launch
    rosrun mjpeg_server mjpeg_server
    roslaunch rosbridge_server rosbridge_websocket.launch
    
## Launching the camera

Ensure the following ROS nodes are launched:

    roscore
    rosrun map_server map_server /opt/ros/groovy/share/rail_maps/maps/ilab.pgm 0.05
    roslaunch rosbridge_server rosbridge_websocket.launch

Note that the map can be arbitrarily set to another one.