If using ROS Jade and ROS Indigo, these should be helpful functions to add into your `bash.rc` to set your ROS distro and master:

    set_jade () {
        source /opt/ros/jade/setup.bash
        source ~/catkin_jade/devel/setup.bash
    }

    set_indigo () {
        source /opt/ros/indigo/setup.bash
        source ~/catkin_indigo/devel/setup.bash
    }
    
    set_turtlebot_master () {
        source /opt/ros/indigo/setup.bash
        source ~/catkin_indigo/devel/setup.bash
        export ROS_MASTER_URI=http://192.168.20.91:11311
        export ROS_HOSTNAME=192.168.20.29
    }
