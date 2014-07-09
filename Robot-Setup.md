Steps to get a new robot up and running with the system. This assumes the robot is controlled by an ARM-based Hard Float microcontroller (specifically the Odroid U3).

# Hardware
1. Plug in serial adapter from microcontroller to iRobot base serial port
2. Plug in Odroid U3 to iRobot base power supply

# Software
1. Use a fresh image of [XUbuntu 13.10 (Saucy Salamander)](http://odroid.in/ubuntu-u2-u3/)
2. Configure the user to be **cohrint**, the hostname to be the robot's name, and the password to be **unicorn**
3. [Set up SSH keys](http://www.linuxproblem.org/art_9.html)
4. [Install ROS Hydro (the UbuntuARM version)](http://wiki.ros.org/hydro/Installation/UbuntuARM) and basic ROS packages (after installing all the ROS basics, such as **rosinstall**):
  1. `sudo apt-get install ros-hydro-navigation`
  2. `sudo apt-get install ros-hydro-pcl-ros`
  3. `sudo apt-get install ros-hydro-turtlebot` **NOTE THAT THIS DOESN'T WORK YET**
  4. `sudo apt-get install ros-hydro-rosbridge-suite`
  5. `sudo apt-get install ros-hydro-mjpeg-server`
  5. `sudo apt-get install ros-hydro-map-server`
5. Create a [ROS workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace) as `/home/cohrint/ros_ws` (and a '/home/cohrint/rosbuild_ws' if planning on using [rosbuild as well as catkin packages](http://wiki.ros.org/catkin/Tutorials/using_rosbuild_with_catkin)).
6. Clone and build all relevant ROS packages:
  1. [cops_and_robots](https://github.com/COHRINT/cops_and_robots)