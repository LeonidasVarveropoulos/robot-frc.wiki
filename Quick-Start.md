You can run a demo of the system working for yourself by following these [instructions](). However before using the repository, a platform is needed to install ROS. Usually this is done with the supported Ubuntu OS (Ubuntu 16) but there are other alternatives to this.

There are a lot of different options for installing Ubuntu with ROS. I'll try to outline the reasons for each option below. 

## Dual Boot

* Dual booting is the most reliable way to develop with ROS, and should be used if you plan to use ROS in the long run, however because it involves splitting your drive and can be a pain to revert it is best to be certain beforehand. These [instructions](https://github.com/LeonidasVarveropoulos/robot-frc/wiki/Quick-Start:-Dual-Boot) will show you how to setup and install Ubuntu 16 along with ROS.

## AWS RoboMaker

* RoboMaker is a great solution to the problem of everyone having different hardware and instead provides a way to develop with ROS on the web with no installation required. RoboMaker has many advantages but also costs money. You can find estimated pricing [here](https://aws.amazon.com/robomaker/pricing/). The kit of parts comes with $75 per team member to be used in AWS. This is great and makes this a great reason to try out RoboMaker and the ROS system free for a couple of months. You can get the codes from the lead mentors of your team. After that you could decide to continue payment or spend the time dual booting your computer.

## Virtual Machine

* A Virtual Machine allows you to easily test ROS for free, on Ubuntu, while still running your original OS. This has many advantages and is great for quickly testing out the repository, but Ubuntu runs very slowly and at a low quality. Here are [instructions](https://github.com/LeonidasVarveropoulos/robot-frc/wiki/Quick-Start:-Virtual-Machine) to setup a virtual machine using Virtual Box. If you plan on experimenting with this to a greater scale other than running a demo, it will probably be best to try out another options such as duel booting your computer or AWS. 