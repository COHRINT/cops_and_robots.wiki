## Launching the camera

In separate terminal windows, run the following commands:

    roscore
    roslaunch openni_launch openni.launch
    rosrun mjpeg_server mjpeg_server
    roslaunch rosbridge_server rosbridge_websocket.launch
    