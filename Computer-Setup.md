# Creating a virtual environment to run Python Code
A [virtual environment](https://virtualenv.pypa.io/en/latest/) sandboxes your Python workspace so that you can safely play around without destroying your system Python.

    pip install virtualenv
    mkdir ~/.virtualenvs # or whatever you'd like to name your folder
    cd ~/.virtualenvs
    virtualenv --no-site-packages cops_and_robots # or whatever you'd like to name your environment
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
    
    set_deckard_master () {                                   # Create a seperate function for each robot
        source /opt/ros/indigo/setup.bash
        source ~/catkin_indigo/devel/setup.bash
        export ROS_MASTER_URI=http://192.168.20.121:11311     # 121 for deckard, 122 for roy, etc
        export ROS_HOSTNAME=192.168.20.110                    # The computer's address
    }

    # Set Cops and Robots virtual environment
    alias set_cnr_virtualenv="source ~/.virtualenvs/cops_and_robots/bin/activate"

# Downloading and customizing Sublime Text
1. Download [Sublime Text 3](http://www.sublimetext.com/3)
1. Download the [Sublime Text Package Manager](https://packagecontrol.io/)
1. Using the package manager, install the following (and any more that you'd like):
  1. Python Auto-Complete
  1. Python Breakpoints
  1. Python Flake8 Lint
  1. SidebarEnhancements
  1. SublimeCodeIntel
  1. TodoReview
  1. Virtualenv
1. Create a [project](http://www.joshuawinn.com/understanding-projects-in-sublime-text-saving-switching-etc/) for your cops and robots code
1. Edit your project settings to make sure your builds work (**include your own custom paths!**):

In a .sublime-project file:

    "settings":
    {
        "python_interpreter": "/home/nick/.virtualenvs/cops_and_robots/bin/python"
    },
    "virtualenv": "/Users/nick/.virtualenvs/cops_and_robots",
    "build_systems": [
    {
        "name": "Cops and Robots Virtual Environment",
        "shell_cmd": "/Users/nick/.virtualenvs/cops_and_robots/bin/python $file"
    },
    {
    "name": "Cops and Robots Virtual Environment -- Main",
    "shell_cmd": "/Users/nick/.virtualenvs/cops_and_robots/bin/python /Users/nick/Dropbox/Syncs/Code/Github/cops_and_robots/src/cops_and_robots/main.py"
    }
    ]
