# [Quick Start](https://github.com/LeonidasVarveropoulos/robot-frc/wiki/Quick-Start)

You can run a demo of the system working for yourself by following these [instructions](https://github.com/LeonidasVarveropoulos/robot-frc) under "Getting Started". However before using the repository, a platform is needed to install ROS. This is usually done with Ubuntu 16 for ROS Kinetic. 
There are a lot of different options for installing Ubuntu with ROS. I'll try to outline the reasons for each option.

# Tutorials
Coming soon!

# ROS API

The parameters effecting many of the nodes existing within this repository are documented below.

## 1. [diff_drive_go_to_goal](https://github.com/LeonidasVarveropoulos/robot-frc/wiki/ROS-API:-diff_drive_go_to_goal)
This is a ROS node that publishes cmds to the robot in order to follow the given path. This is a modified documentation of the forked [repository](https://github.com/merose/diff_drive). We only use the `diff_drive_go_to_goal` node in this repo.
  
## 2. [autonomous](https://github.com/LeonidasVarveropoulos/robot-frc/wiki/ROS-API:-autonomous)
This is a ROS node that runs the python auton scripts created as a statemachine during autonomous.

## 3. [path_editor](https://github.com/LeonidasVarveropoulos/robot-frc/wiki/ROS-API:-path_editor)
This is a ROS node that runs a web app with Flask for creating autonomous paths. All data is stored within a file called data.txt in the package.

## 4. [proxy](https://github.com/LeonidasVarveropoulos/robot-frc/wiki/ROS-API:-proxy)
This is a ROS node that manages the transfer of data from the ROS system to the RoboRio. This node uses networktables to communicate with the RoboRio.

## 5. [robot_pid](https://github.com/LeonidasVarveropoulos/robot-frc/wiki/ROS-API:-robot_pid)
This is a ROS node that allows for the quick creation of simple PIDs to be used throughout the robot.

## 6. [reset_pose](https://github.com/LeonidasVarveropoulos/robot-frc/wiki/ROS-API:-reset_pose)
This is a ROS node that allows for the resetting of the robot pose without restarting all the sensors.

## 7. [vision_targeting](https://github.com/LeonidasVarveropoulos/robot-frc/wiki/ROS-API:-vision_targeting)
This is a ROS node that allows for the tracking of the vision target. Tuning and setup will be explained here.