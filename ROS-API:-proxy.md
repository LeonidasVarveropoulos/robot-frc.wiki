## 4. proxy
This is a ROS node that manages the transfer of data from the ROS system to the RoboRio. This node uses networktables to communicate with the RoboRio.

### Published Topics

There are no set publishers, but are instead defined within the parameters of this node

### Subscribed Topics

There are no set subscribers, but are instead defined within the parameters of this node
  
### Parameters

`sim_server` (boolean, default: False)

  - Determines if it should run in simulator mode. This replaces the networktables server and instead dumps all incoming data into a json file for viewing. Can be set through the command line when launching.
  
`rate` (float, default: 15)

  - The rate at which to update networktable values (hz)
  
`auto_selector_topic` (string, default: "/auto/select")

  - The wanted topic to subscribe to in order to check the ID of the autonomous to run
  
`server_ip` (string, default: "10.06.24.2")

  - This is the ip address of the RoboRio which should be a static ip. (10.TE.AM.2)

`table_name` (string, default: "SmartDashboard")

  - This is the name of the table that the data is stored under in networktables

`output_data` (array, default: [])

  - This is an array of dictionaries representing the wanted topics the proxy should subscribe to in order to transfer through networktables. The parameters consist of a wanted topic name which the networktables value will also have, the data type ("number", "string", "boolean"), and the default value to send.
```
[{name: "/cmd_vel/left", type: "number", default: 0.0},
{name: "/cmd_vel/right", type: "number", default: 0.0}]
```

`input_data` (array, default: [])

  - This is an array of dictionaries representing the wanted topics the proxy should publish after receiving values from networktables. The parameters consist of a wanted topic name which the networktables value will also have, the data type ("number", "string", "boolean"), and the default value to send.
```
[{name: "/auto/state", type: "boolean", default: false}, 
{name: "/auto/select", type: "number", default: 0.0}]
```