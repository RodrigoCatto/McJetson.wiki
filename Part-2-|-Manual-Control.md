# Manual Control
* [Building an Autonomous RC Car | Part 2](https://www.youtube.com/watch?v=Bf7kSNWbcrU)

### 1. Install ROS:
Jetson Nano Hacks provides a repository on how to install ROS with the Jetson Nano board.
> * [ROS Installation](https://github.com/JetsonHacksNano/installROS)

```
$ git clone https://github.com/JetsonHacksNano/installROS.git 
$ cd installROS
$ ./installROS.sh -p ros-melodic-desktop-full
$ ./setupCatkinWorkspace.sh
```

### 2. Install VESC Package:
This allows Jetson Nano to communicate with the VESC via Serial and send/receive data.
> * [VESC Installation](https://github.com/RodrigoCatto/McJetson/blob/master/Install%20Scripts/vesc_install.sh)

### 3. Install JOY Package:
This allows the Nano board to receive the analog inputs from the F710 Logitech Controller, and transform them into cmd_vel messages.
> * [JOY Installation](https://github.com/RodrigoCatto/McJetson/blob/master/Install%20Scripts/joy_install.sh)