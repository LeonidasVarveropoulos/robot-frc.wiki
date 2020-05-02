You can run a demo of the system working for yourself by following these [instructions](https://github.com/LeonidasVarveropoulos/robot-frc) under "Getting Started". However before using the repository, a platform is needed to install ROS. Usually this is done with the supported Ubuntu OS (Ubuntu 16) but there are other alternatives to this.

There are a lot of different options for installing Ubuntu with ROS. I'll try to outline the reasons for each option below. 

## ROS Development Studio

ROS Development Studio is a great solution to the problem of everyone having different hardware and instead provides a way to develop with ROS on the web with no installation required. It also allows easy sharing of environments and is basically free with 8 hours of no charge use per day. This is great for testing the repository and learning about ROS and could be used across the team for teaching. While it is a bit slower than dual booting, in my opinion it is the next best option for teams because it gets rid of all the installation and can be set up in less than 5 minutes. You can start by creating an account and following these [instructions](https://github.com/LeonidasVarveropoulos/robot-frc/wiki/Quick-Start:--ROS-Development-Studio).

## Dual Boot

Dual booting is the most reliable way to develop with ROS, and should be used if you plan to use ROS in the long run, however because it involves splitting your drive and can be a pain to revert it is best to be certain beforehand. Dual booting is best for individuals who want a nicer work environment with more options and is not practical to have everyone on the team install. These [instructions](https://github.com/LeonidasVarveropoulos/robot-frc/wiki/Quick-Start:-Dual-Boot) will show you how to setup and install Ubuntu 16 along with ROS.

## AWS RoboMaker

RoboMaker is another great solution to the problem of everyone having different hardware and instead provides a way to develop with ROS on the web with no installation required. RoboMaker has many advantages but also costs money. You can find estimated pricing [here](https://aws.amazon.com/robomaker/pricing/). The kit of parts comes with $75 per team member to be used in AWS. This is great and makes this a great reason to try out RoboMaker and the ROS system free for a couple of months. You can get the codes from the lead mentors of your team. After that you could decide to continue payment or spend the time dual booting your computer.

## Virtual Machine

A Virtual Machine allows you to easily test ROS for free, on Ubuntu, while still running your original OS. This has many advantages and is great for quickly testing out the repository, but Ubuntu runs very slowly and at a low quality. Here are [instructions](https://github.com/LeonidasVarveropoulos/robot-frc/wiki/Quick-Start:-Virtual-Machine) to setup a virtual machine using Virtual Box. If you plan on experimenting with this to a greater scale other than running a demo, it will probably be best to try out other options such as dual booting your computer or developing on the web.

# Whats Next

* Learn more about how ROS works with these [instructions]().
* Learn how this robot's code is structured with this [explanation]().
* Learn how to create your own Autonomous and other functionalities with these [tutorials]().