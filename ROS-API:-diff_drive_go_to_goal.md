## 1. diff_drive_go_to_goal
This is a ROS node that publishes cmds to the robot in order to follow the given path. This is a modified documentation of the forked [repository](https://github.com/merose/diff_drive). We only use the `diff_drive_go_to_goal` node in this repo.

### Published Topics

`distance_to_goal` (std_msgs/Float32)
  - The distance to the current waypoint
 
`cmd_vel` (geometry_msgs/Twist)
  - The needed velocity to reach the goal

`diff_drive/goal_achieved` (std_msgs/Bool)
  - Checks if the singular goal or waypoint within a path is met
  
`diff_drive/path_achieved` (std_msgs/Bool)
  - Checks if the given path is complete
  
`diff_drive/waypoints_achieved` (diff_drive/BoolArray)
  - An array of booleans that represent all the completed waypoints in the given path

### Subscribed Topics

There are two different sets of subscribed topic that are being used: one is for setting a singular simple goal with the default parameters through rviz and the other is for setting a path of waypoints with their own set of parameters. This allows for more configurability and is usually done in autonomous.

`move_base_simple/goal` (geometry_msgs/PoseStamped)
  - The desired singular goal pose.
  
`odom` (nav_msgs/Odometry)
  - The robot's current pose

`diff_drive/goal_path` (diff_drive/GoalPath)
  - The desired path of waypoints with separate parameters
  
### Parameters

`rate` (float, default: 10)

  - The rate at which to publish desired velocities (Hz).

**NOTE: The following parameters are the default parameters that will start at the beginning, but will be overwritten by the parameters specified in the** `diff_drive/goal_path` **msg**

`max_linear_speed` (float, default: 0.2)

  - The maximum linear speed toward the goal (meters/second).

`min_linear_speed` (float, default: 0.1)

  - The minimum linear speed toward the goal (meters/second).

`max_angular_speed` (float, default: 2.0)

  - The maximum angular speed toward the goal (radians/second).

`min_angular_speed` (float, default: 1.0)

  - The minimum angular speed toward the goal (radians/second).
  
`max_linear_acceleration` (float, default: 1E9)

  - The maximum linear acceleration toward the goal (meters/second).
  
`max_angular_acceleration` (float, default: 1E9)

  - The maximum angular acceleration toward the goal (radians/second).
  
**NOTE: The following inner/outer tolerances work so that the code recognizes that you are within the tolerance when the robot gets within the inner radius and will only change to outside the tolerance if it passes outside of the outer radius. This is made to avoid situations where the robot is on the edge of the tolerance and keeps switching between states, never reaching the goal**
  
`linear_tolerance_outer` (float, default: 0.3)

  - The outer linear tolerance from the goal (meters)
  
`linear_tolerance_inner` (float, default: 0.1)

  - The inner linear tolerance from the goal (meters)
  
`angular_tolerance_outer` (float, default: 0.2)

  - The outer angular tolerance from the goal (radians)
  
`angular_tolerance_inner` (float, default: 0.1)

  - The inner angular tolerance from the goal (radians)

`forwardMovementOnly` (boolean, default: false)

  - If true, only forward movement is allowed to achieve the goal position.
If false, the robot will move backward to the goal if that is the most
direct path.

`ignore_angular_tolerance` (boolean, default: false)

  - If true, it will only check for the linear tolerances when deciding if it reached a waypoint or goal. If false, it will perform normally, checking if both linear and angular are within tolerance

`Kp` (float, default: 1.0)

  - Linear distance proportionality constant. Larger values make the robot accelerate faster toward the goal and decelerate slower.

`Ka` (float: default: 6.0)

  - Proportionality constant for angle to goal position. Larger values make the robot turn faster toward the goal.

`Kb` (float: default: -0.8)
  - Proportionality constant for angle to goal pose direction. Larger values make the robot turn faster toward the goal pose direction. This value should be negative. 