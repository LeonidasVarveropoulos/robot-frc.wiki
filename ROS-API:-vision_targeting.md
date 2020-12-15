This is temporary short instructions (goal is to provide a UI dashboard for tuning values and uploading them into the robot. As well as the auton scripts)

1. Install a tool on your computer for editing and creating a config file for your specific camera

```
sudo apt-get install guvcview
```
Run this app and turn down the exposure until the target is properly lit up. Also turn off auto exposure and then save it to a file named `testcam.gpfl`. Move this file over to the computer running the robot code in the **home** directory.

