#Block-level Design
![System Block Diagram](https://lh4.googleusercontent.com/F5u4iuKrhqT4UFjsoHAIOu2svX-uC5vLTx4Aa1UU6qtn3jAKXJ7GnxMjt1_Oh43tCejQPEvNOV0=w2560-h1316)

## Hardware (Vicon)
If the physical robots are selected, an experimental field of real-world objects should be set up.

### Vicon Tracker

### Vicon SDK

### Turtlebot

### Fleming Space

## Simulation (Gazebo)
If the physical robots not selected, a simulated environment can be used in place of the real-world experiment.

### gzweb

### gzserver

### Turtlebot (sim)

### fleming.world

## ROS
The majority of software is developed under the [ROS](http://www.ros.org/) framework.

### cops_and_robots

### turtlebot_gazebo

### web_video_server

### gazebo_ros

### rosbridge_server

### robot_state_publisher

### openni_launch

### turtlebot_rviz_launchers

### vicon_bridge

### aau_gazebo_vicon

## Web Interface
A customized web interface (currently hosted [here](http://recuv.colorado.edu/~sweet/cohrint/?q=projects/cops-and-robots/interface) allows a human operator to interact with the system.

### Webpage

### EventEmitter.js

### Ros2d.js

### RosLib.js

#Interface Design
The following lists information passed between blocks.

##Hardware (Vicon) to ROS

##Simulation (Gazebo) to ROS

##ROS to Hardware (Vicon)

##ROS to Simulation (Gazebo)

##Simulation (Gazebo) to Web Interface

##ROS to Web Interface

##Web Interface to ROS

<!--
# Block-Level Design
NOTE: Section is out of date!
/*
## System
![System Block Diagram](http://googledrive.com/host/0BzMh2gjRwcjic1BmRE5jQTJYQ1k/System-Block-Diagram.png)

## Robot Hardware
![Robot Block Diagram](http://googledrive.com/host/0BzMh2gjRwcjic1BmRE5jQTJYQ1k/Robot-Block-Diagram.png)

## Robot Software
![Robot Software Diagram](http://googledrive.com/host/0BzMh2gjRwcjic1BmRE5jQTJYQ1k/Robot-Software-Diagram.png)

## Human Interface
![Human Interface Software Diagram](http://googledrive.com/host/0BzMh2gjRwcjic1BmRE5jQTJYQ1k/Human-Interface-Software-Diagram.png)

# Deployment Diagram
![Deployment Diagram](http://googledrive.com/host/0BzMh2gjRwcjic1BmRE5jQTJYQ1k/Deployment-Diagram.png)

# Class Diagrams-->