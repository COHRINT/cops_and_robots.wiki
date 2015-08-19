# Raspberry Pi Security Cameras Through ROS

## Hardware
* [Raspberry Pi 2 Model B](http://www.amazon.com/Raspberry-Pi-Model-Project-Board/dp/B00T2U7R7I/ref=sr_1_2?ie=UTF8&qid=1432673435&sr=8-2&keywords=raspberry+pi)
* [Raspberry Pi 2 Model B Clear Case](http://www.amazon.com/Premium-Clear-Case-Raspberry-Model/dp/B00MQLB1N6/ref=pd_sim_147_3?ie=UTF8&refRID=1SPR05M0RQPZA5GZ69ZG)
* [Portable battery](http://www.amazon.com/AmazonBasics-Portable-Power-Micro-Cable/dp/B00LRK8HJ8/ref=sr_1_1?ie=UTF8&qid=1431447634&sr=8-1&keywords=micro+usb+battery)
* [720p Webcam](http://www.amazon.com/Creative-Live-5-7MP-Webcam-Black/dp/B004431UBM/ref=sr_1_4?s=pc&ie=UTF8&qid=1431447765&sr=1-4&keywords=webcam)
* [Wireless Dongle](http://www.amazon.com/Kinivo-WID340-300Mbps-Wireless-Adapter/dp/B00EUI4YX2/ref=sr_1_3?s=electronics&ie=UTF8&qid=1431448008&sr=1-3&keywords=wifi+dongle+5+ghz)
* [16GB Micro SD card](http://www.amazon.com/SanDisk-Memory-Frustration-Free-Packaging--SDSDQ-016G-AFFP/dp/B007KFXIDO/ref=sr_1_7?s=pc&ie=UTF8&qid=1432673535&sr=1-7&keywords=micro+sd+card)

## Install
**1. Download image and place on 16GB (or larger) Micro SD card.**

[Link Here]

Username: pi  
Password: unicorn

**2. Change the ROS_HOSTNAME in .bashrc to be whatever IP you want**

`sudo nano ~/.bashrc`

**3. Change the name of the device to whatever you want it to be**

(Right now it is cam2)  
`sudo nano /etc/hosts`  
`sudo nano /etc/hostname`

**4. Delete all wlan rules**

When the device connects to the network it will create these rules but a different device will be assigned to wlan4. Clearing these rules allows a fresh assignment when the device connects.

`sudo nano /etc/udev/rules.d/70-persistent-net.rules`

**5. Change permissions on webcam**

Check to make sure it recognizes the device  
`ls /dev/video*`  
and you should see `/dev/video0`  
Then do:  
`sudo chmod 777 /dev/video0`

**6. Time to connect to your network**

This image comes installed wicd which is an easy visual way to connect to the network. Do:  
`sudo wicd-curses`  
This should display the networks available. Hit the right arrow key and edit the information as needed.

**7. Restart the device**

It should automatically connect to your network.

**8. Launch the Webcam**

On computer:  
`roscore`

On the pi:  
`roslaunch usb_cam usb_cam-test.launch`  
It will automatically make your computer the master assuming you ssh'd into it. It is also set up to make your computer the maser even if you send commands through a non-login shell.  
ex: `ssh pi@cam2 'roslaunch usb_cam usb_cam-test.launch'`

In your `rostopic list` you should see `/(device name)/usb_cam/image_raw`  
You can view that by using:  
`rosrun image_view image_view image:=/(device name)/usb_cam/image_raw`

Great! Everything should be working!

Note: This image comes installed with theora which creates a compressed video stream to decrease the bandwidth. 
