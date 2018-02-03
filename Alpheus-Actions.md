# Package Alpheus actions


The action client and server communicate over ros, described in the actionlib protocol. The action name describes the namespace containing these topics, and the action specification message describes what messages should be passed along these topics.
Using actionlib package we create depth and heading servers that execute long-running goals that can be preempted. The actionlib package also provides a client interface to send desired depth/heading requests to the server. The Depth/Heading ActionClient and ActionServer communicate via following ROS Action messages.


# Subscribers


1.	/imu/HeadingTrue_degree (Published by SpartonCompassIMU):

     •	To control the heading and pose of the vehicle.

     •	Callback Function: Updates the variable heading_value to maintain the heading or to reach a heading goal.

2.	/pressure (Published by Pressure Sensor):

     •	To control the depth of the vehicle.

     •	Callback Function: Updates the variable pressure_value to maintain the depth or to reach a depth goal.



# Action messages

Defines the goal definition,result definition and feedback


1.heading.action

`float32 heading_setpoint	`

`float32 heading_final		 `

`float32 heading_error`	

1.depth.action
Defines the goal definition,result definition and feedback

`float32 depth_setpoint		 `

`float32 depth_final		 `

`float32 depth_error	            `
	      



# HeadingClient()


It defines heading client using SimpleActionClient class of actionlib. The client connects to heading action Server. The sends heading goal in terms of heading_setpoint (currently hardcoded to =30).


# HeadingServer()

Running parallel with ros environment headingserver receives the goal from heading client and executes a call back which calculates the heading value

It define server using actionlib class SimpleActionServer that subscribe to '/imu/HeadingTrue_degree' (Published by SpartonCompassIMU) to get data about heading and pose of the vehicle. The callback function updates the heading error using heading-setpoint (recieved from heading action client) to maintain the heading or to reach a heading goal.




# DepthClient()

It defines depth client using SimpleActionClient class of actionlib. The client connects to Depth action Server. The sends depth goal in terms of depth_setpoint (currently hardcoded to =520).


# DepthServer()

Running parallel with ros environment depth server receives the goal from depth client and executes a call back which logs pressure

It define server using actionlib class SimpleActionServer that subscribe to topic /pressure (Published by Pressure Sensor) to recieve the depth of the vehicle. The callback function updates the depth error using depth-setpoint (recieved from depth action client) to maintain the depth or to reach a depth goal. If pre-empted then callback exits.

