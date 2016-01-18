Detailed instructions for using Ubuntu 14.04 Trusty

Starting with a fresh copy of Ubuntu 14.04, on log in.

### Initial Steps:
**Update the package registry**
* sudo apt-get update
* sudo apt-get upgrade

### Install ROS Jade/Indigo
Jade: http://wiki.ros.org/jade/Installation/Ubuntu (newest ROS, works with Gazebo 5)  
Indigo: http://wiki.ros.org/indigo/Installation/Ubuntu (for Turtlebot packages)

### Example Bash Script Modifications

    # Turtlebot Masters
    set_deckard_master () {
        export ROS_MASTER_URI=http://192.168.20.121:11311
        source /opt/ros/indigo/setup.bash
        source ~/catkin_ws/devel/setup.bash
        export ROS_PACKAGE_PATH=/home/matt/catkin_ws/src:/opt/ros/indigo/share:/opt/ros/indigo/stacks:/home/matt/rosbuild_ws/vicon/ros
    }

    set_roy_master () {
        export ROS_HOSTNAME=192.168.20.110
        export ROS_MASTER_URI=http://192.168.20.122:11311
        source /opt/ros/indigo/setup.bash
        source ~/catkin_ws/devel/setup.bash
        export ROS_PACKAGE_PATH=/home/matt/catkin_ws/src:/opt/ros/indigo/share:/opt/ros/indigo/stacks:/home/matt/rosbuild_ws/vicon/ros
    }

    set_host_master () {
        export ROS_HOSTNAME=192.168.20.110
        export ROS_MASTER_URI=${SSH_CLIENT%% *}
        source /opt/ros/indigo/setup.bash
        source ~/catkin_ws/devel/setup.bash
        export ROS_PACKAGE_PATH=/home/matt/catkin_ws/src:/opt/ros/indigo/share:/opt/ros/indigo/stacks:/home/matt/rosbuild_ws/vicon/ros
    }

    #Use Indigo
    set_indigo () {
        export ROBOT=$HOSTNAME
	    source /opt/ros/indigo/setup.bash
        source ~/catkin_ws/devel/setup.bash
        export ROS_PACKAGE_PATH=/home/matt/catkin_ws/src:/opt/ros/indigo/share:/opt/ros/indigo/stacks:/home/matt/rosbuild_ws/vicon/ros
    }

    #Use Jade
    set_jade () {
    	source /opt/ros/jade/setup.bash
    	source ~/catkin_jade/devel/setup.bash
    	export ROS_PACKAGE_PATH=/home/matt/catkin_jade/src:/opt/ros/jade/share:/opt/ros/jade/stacks:/home/matt/rosbuild_ws/vicon/ros
    }

    alias cnr_env='source activate cops_and_robots'

    alias deckard='ssh odroid@deckard'
    alias roy='ssh odroid@roy'

    export PS1='\u@\h: '

Whenever you make a modification to .bashrc, you must resource it, either by opening a new terminal or typing 'source .bashrc'

For python package install instructions, please see the [Anaconda-based install guide](https://github.com/COHRINT/Core-Tools/wiki/Installation-with-Anaconda)