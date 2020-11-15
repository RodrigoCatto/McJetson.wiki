# Manual Control
* [Building an Autonomous RC Car | Part 2](https://www.youtube.com/watch?v=Bf7kSNWbcrU)

### 1. Install ROS:
Jsetson Nano Hacks provides a repository on how to install ROS with the Jetson Nano board.
> * [ROS Installation](https://github.com/JetsonHacksNano/installROS)

```
$ git clone https://github.com/JetsonHacksNano/installROS.git 
$ cd installROS
$ ./installROS.sh -p ros-melodic-desktop-full
$ ./setupCatkinWorkspace.sh
```

### 1. Install VESC Package:
This allows Jetson Nano to communicate with the VESC via Serial and send/receive data.
> * [VESC Installation](https://github.com/RodrigoCatto/McJetson/blob/master/Install%20Scripts/vesc_install.sh)

### 2. Install JOY Package:
This allows the Nano board to receiva the analog inputs from the F710 Logitech Controller, and transform then into cmd_vel messages.
> * [JOY Installation](https://github.com/RodrigoCatto/McJetson/blob/master/Install%20Scripts/joy_install.sh)