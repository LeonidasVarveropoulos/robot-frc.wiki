This is temporary short instructions (goal is to provide a UI dashboard for tuning values and uploading them into the robot. As well as the auton scripts)

1. Install a tool on your computer for editing and creating a config file for your specific camera

```
sudo apt-get install guvcview
```
Run this app and turn down the exposure until the target is properly lit up. Also turn off auto exposure and then save it to a file named `testcam.gpfl`. Move this file over to the computer running the robot code in the **home** directory.

Next assign a static name for the device. Use `udevadm info -a -p  $(udevadm info -q path -n /dev/video0)
` to check for IDs. Add the line below to this `/etc/udev/rules.d/70-snap.snapd.rules`

```
SUBSYSTEM=="video4linux", ATTRS{idVendor}=="046d", ATTRS{idProduct}=="0843", SYMLINK+="video10", ENV{GENERATED}="1"

```

**Restart computer** to see if it worked by uses `ls /dev/video10`

Update name if changes in the robot start up script as well as the opencv code

