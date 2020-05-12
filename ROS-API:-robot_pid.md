## 2. robot_pid
This is a ROS node that allows for the quick creation of simple PIDs to be used throughout the robot.

### Published Topics

All published topics are determined by the parameters set in the yaml file.

### Subscribed Topics

All subscribed topics are determined by the parameters set in the yaml file.

### Parameters

`rate` (float, default: 15)

  - The rate at which to run the PID loop.
  
`pid_list` (array, default: [])

  - This is an array of dictionaries representing the different PIDs and the parameters for each of them.

  - `name` (string)
    - The name of the PID created
  
  - `feedback_topic` (string)
    - The topic to get the feedback of the PID, must be of data type Float32

  - `setpoint_topic` (string)
    - The topic to get the setpoint of the PID, must be of data type Float32

  - `control_topic` (string)
    - The topic to output the results or control of the PID, must be of data type Float32

  - `control_max` (float)
    - This is the max value to allow as a control output

  - `control_min` (float)
    - This is the min value to allow as a control output

  - `kp` (float)
    - This is the proportional term of the PID controller

  - `ki` (float)
    - This is the integral term of the PID controller

  - `kd` (float)
    - This is the derivative term of the PID controller

  - `kf` (float)
    - This is the feedforward term of the PID controller

```
rate: 15
pid_list: [{name: "turret_pid",
            feedback_topic: "/turret/feedback",
            setpoint_topic: "/turret/setpoint",
            control_topic: "/turret/cmd_vel",
            control_max: 15,
            control_min: -15,
            kp: 0.05,
            ki: 0,
            kd: 0,
            kf: 0}]
```