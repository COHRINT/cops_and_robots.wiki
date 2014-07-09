Steps to get a new robot up and running with the system.

# Hardware
1. Plug in serial adapter from microcontroller to iRobot base serial port
2. Plug in microcontroller to iRobot base power supply

# Software
1. Use Ubuntu 13.10 (Saucy Salamander)
2. Configure the user to be **cohrint**, the hostname to be the robot's name, and the password to be **unicorn**
3. [Set up SSH keys](http://www.linuxproblem.org/art_9.html)
4. [Install ROS Indigo](http://wiki.ros.org/indigo/Installation/Ubuntu)
5. Clone and build all relevant ROS packages:
5.1. [cops_and_robots](https://github.com/COHRINT/cops_and_robots)