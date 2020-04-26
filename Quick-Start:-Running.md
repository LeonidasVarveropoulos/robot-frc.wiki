## Getting Started

This will show you how to clone the repository and sub repositories onto your computer and start a simple demo of an autonomous. 

This was made to run on Ubuntu 16 with ROS Kinetic already installed, for instructions on how to get this set up go to the repo's [wiki](https://github.com/LeonidasVarveropoulos/robot-frc/wiki).

In order to run a simple simulation of the robot code first clone this workspace into your home folder.

`git clone https://github.com/LeonidasVarveropoulos/robot-frc.git`

Also make sure to install this ROS package that the repo depends on.

`sudo apt-get install ros-kinetic-robot-pose-ekf`

### Subrepositories

There are two subrepositories within this main one, `diff_drive` and `realsense-ros`. In order to use this you must first initialize them and then update. For more information on how to use [submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules). 

**NOTE: If you do not plan to use or physically don't have the realsense cameras do not initialize the sub-repo beacuase there are other things you need to install first.**

#### diff_drive

First change directory to the sub-repo then init and update.

```
cd robot-frc/src/diff_drive
git submodule init
git submodule update
```

#### realsense-ros

First, **only if you have the physical cameras** install the nessesary dependancies by following the instructions on the repo's [wiki](https://github.com/LeonidasVarveropoulos/robot-frc/wiki). Afterwards change directory to the sub-repo then init and update instead of cloning the repo into the directory as the normal instruction specify .

```
cd robot-frc/src/realsense-ros
git submodule init
git submodule update
```

### Building

Now you should see directories and files within those sub-repositories. Next build the catkin workspace in the repo's base directory and make sure that there were no errors.

```
cd
cd robot-frc
catkin_make
```

### Running

In order to run a simple example of an autonomous executing in simulation run the following commands in **different terminals**.

In the repo's base directory, launches the launch file to start all nodes in simualtion

`sudo ./scripts/sim_startup.sh`

Launches a useful vizualization tool for viewing the robots odom and other topics.

`rviz`

Launches a useful tool for managing the ros system while running.

`rqt`

### Starting Autonomous

In order to start the ros state machine managing autonomous we need to publish two topics, `auto/state` and `auto/select`. We could do this through the command line with `rostopic pub` but it is much easier to use the tool rqt that you launched above. To load the pre-made dashboard go to the perspectives tab of the app and choose to load in a configuration file with the path of `robot-frc/rqt/Default.perspective`. 

Once loaded in you will see an option to publish to these two topics simply by checking the box with the topic name. To start the auton set `auto/state` to True and `auto/select` to 1. This will start the auton and you should be able to see the ros logging of what the state machine is doing on the left side of rqt. If you switch over to rviz you should see the robot following the paths given. 

To stop and reset the auton state machine set the `auto/state` to false. On a non simulated robot this would be changed by disabling the bot.

## Whats Next

Check out the [tutorial]() for creating an auton to learn how easy it is to make a new script.

If you find that the virtual machine is too slow for your needs or you would rather have Ubuntu as a main OS, then follow the [Other Options]() tutorial.