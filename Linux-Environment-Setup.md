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

### Installing Anaconda
Follow the instructions here: http://docs.continuum.io/anaconda/install  

Say yes when it asks if you want to add Anaconda to your .bashrc path. This will allow you to type "conda" in your terminal, without having to be in conda's bin folder. If you didn't, or don't have permission to do it, [you can add this line](http://docs.continuum.io/anaconda/faq#on-os-x-or-linux-what-causes-a-conda-command-not-found-error) to your ~/.bashrc file later (use sudo nano ~/.bashrc to open it):

    export PATH="/home/username/anaconda/bin:$PATH"

Be sure to take the conda test drive.

**Small Hack**  
This adds the system python packages to the root conda environment

    conda develop /usr/lib/python2.7/dist-packages

### Adding github repositories
Create a directory to work from. Inside, clone each git repo you need. 
To add a repo to python path, use
    
    conda develop 'PATH/TO/ADD'

For example, 

    cd /home/matt/
    mkdir code
    cd code
    git clone https://github.com/COHRINT/cops_and_robots.git
    git clone https://github.com/COHRINT/cohrint_core.git
    
    # Activate the virtual environment
    source activate cops_and_robots
    conda develop "/home/matt/code/cops_and_robots_ros/src" # For Cops and Robots experiment code
    conda develop "/home/matt/code"                         # For Cohrint Core code

