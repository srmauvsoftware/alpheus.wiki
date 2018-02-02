**CONTROLLER.CPP**

Initialising a thrusterPub publisher that will later publish the /thruster information via the /thruster topic.
	
This topic is being subscribed by the GUI’s thruster tab where the thruster speeds are displayed.

Subscribing to-

*  _/imu/HeadingTrue_degree_ (Published by SpartonCompassIMU)

Corresponding callback- getHeading()- updating the heading_value.

*  _/pressure_ (Published by depthtest.py)
 	
Corresponding callback- getPressure()- updating pressure_value.

*  _/offsetData_ (Published by frontCam.py containing processed image's estimated gate center coordinates)
 	
Corresponding callback- getOffset()- updating offset.x and y

*  _/pressurePIDdata_ and _/headingPIDdata_
 	
Corresponding callback- initialising PID proportional gain constants. (hKp,hKi,hKd and pKp,pKi,pKd)

Then, initialising thruster speeds- _thruster.speedfwd1_, _thruster.speedfwd2_, _thruster.speedup1_, _thruster.speedup2_, _thruster.speedup3_, _thruster.speedup4_, _thruster.speeddir1_, _thruster.speeddir2_ to 1500.

Heading and pressure controller functions HeadingController(), PressureController() mapping PID constants to PWM values and correspondingly updating thruster direction oriented speeds.

Finally, publishing the thruster information via the thrusterPub publisher, to be subscribed by the GUI.
