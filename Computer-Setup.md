# Creating a virtual environment to run Python Code
A [virtual environment](https://virtualenv.pypa.io/en/latest/) sandboxes your Python workspace so that you can safely play around without destroying your system Python.

    pip install virtualenv
    mkdir ~/.virtualenvs # or whatever you'd like to name your folder
    cd ~/.virtualenvs
    virtualenv cops_and_robots # or whatever you'd like to name your environment
    source cops_and_robots/bin/activate

# Preparing your bash profile
If using ROS Jade and ROS Indigo, these should be helpful functions to add into your `~/bashrc` or `~/bash_profile` to set your ROS distro and master (among other things):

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

    # Set Cops and Robots virtual environment
    alias set_cnr_virtualenv="source ~/.virtualenvs/cops_and_robots/bin/activate"