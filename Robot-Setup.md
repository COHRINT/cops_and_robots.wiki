Steps to get a new robot up and running with the system. This assumes the robot is controlled by an ARM-based Hard Float microcontroller (specifically the Odroid U3).

# Virtual Machine
This is an 64-bit Ubuntu 12.04 LTS VirtualBox image running ROS Hydro. Turtlebot modules have been installed and the system is configured to work as the base-station for controlling robots within the RECUV-VICON network infrastructure.

User: cohrint

Password: unicorn

Hostname: orion
(Image forthcoming)

# Hardware
1. Plug in Odroid U3 to iRobot base power supply
2. Attach USB wifi dongle to the **topmost horizontal USB port**
3. On first boot, plug Odroid U3 into the router via ethernet cable for wifi configuration

# Software
1. Use a fresh image of [LUbuntu 14.04 for Odroid](http://www.odroid.in/ubuntu_14.04lts/)
2. Set up wireless access [in the same way you would for a Raspberry Pi](https://databoyz.wordpress.com/tag/how-to-setup-network-and-wpa_supplicant-conf-file-on-raspberry-pi/)
3. Configure the user to be **cohrint**, the hostname to be the robot's name (like 'roy'), and the password to be **unicorn**
  1. `sudo su -`
  2. `adduser cohrint`
  3. `adduser cohrint sudo`
  4. `nano /etc/hostname` (and change to the robot name)
  5. `nano /etc/hosts` (and change 'odroid' to the robot name) 
4. [Set up SSH keys](http://www.linuxproblem.org/art_9.html)
5. Set up port forwarding from the router configuration page at 192.168.20.1
  1. Ask Nick or James for the router's password
  2. Go to `Network > DHCP and DNS` then and add a custom static IP (preferably at 192.168.20.2*)
     Note: If the device is already listed you must delete it and add the device again.
  3. Go to `Network > Firewall > Port Forwards` and set add a port forward (preferably from 909*) to 9090
6. Raring packages may no longer be supported. You may have to [update your sources list](http://talk.radxa.com/topic/313/solved-issue-with-ports-ubuntu-com#1581)
7. [Install ROS Indigo (the UbuntuARM version)](http://wiki.ros.org/indigo/Installation/UbuntuARM) and basic ROS packages (after installing all the ROS basics, such as **rosinstall**):
  1. `sudo apt-get install ros-indigo-navigation`
  2. `sudo apt-get install ros-indigo-pcl-ros`
  3. `sudo apt-get install ros-indigo-turtlebot` **NOTE THAT THIS DOESN'T WORK YET**
  4. `sudo apt-get install ros-indigo-turtlebot-navigation`
  5. `sudo apt-get install ros-indigo-rosbridge-suite`
  6. `sudo apt-get install ros-indigo-mjpeg-server`
  7. `sudo apt-get install ros-indigo-map-server`
  8. `sudo apt-get install ros-indigo-openni-launch`
8. Create a [ROS workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace) as `/home/cohrint/catkin_ws` (and a '/home/cohrint/rosbuild_ws' if planning on using [rosbuild as well as catkin packages](http://wiki.ros.org/catkin/Tutorials/using_rosbuild_with_catkin)).
9. (Optional) Load your new workspace properties automatically:
  1. `echo "source ~/ros_ws/devel/setup.bash" > ~/.bashrc`
  2. `source ~/.bashrc`
10. Clone and build all relevant ROS packages:
  1. [cops_and_robots](https://github.com/COHRINT/cops_and_robots)
  2. Download all dependencies associated with the cops_and_robots package
11. Use Vicon data:
  1. Vicon -> Ros Topics (https://github.com/ethz-asl/vicon_bridge)
  2. Ros Topics -> Gazebo (https://github.com/kdhansen/aau_gazebo_vicon)
12. Connect the robot's clock to the central time server
  1. Within `/etc/chrony/chrony.conf` comment out the `pool.ntp.org` servers and add the following lines:

    `#Connect to tyrell-corp first`

    `server 192.168.20.1 minpoll 0 maxpoll 5 maxdelay .05`

    `makestep 0.1 10`