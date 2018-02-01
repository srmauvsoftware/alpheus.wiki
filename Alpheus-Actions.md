Alpheus_actions

**For depth**

**1.depth.action**

float32 depth_setpoint		goal definition      
float32 depth_final		result definition    
float32 depth_error	        feedback               



**2.Depth Server**

- define class 'depthAction'

	- define result & feedback 

	- define SimpleActionServer = _ds

		- subscribe to /pressure (with callback 'pressure_cb' that sets pressure-value)

	- define callback function 'depthCallback' (that gets executed when request come)

		- while depth goal not achieved (compare depth-setpoint with pressure-value)

			- if pre-empted then break

			- compute feedback.depth_error (pressure - depth goal) & publish

		- when depth goal achieved

			- result.depth_final = feedback.depth_error

- main() just declares the class



**3.Depth client**

- define function 'depthClient'

	- define SimpleActionClient...connected to 'depthServer'

    	- send goal (depth_setpoint=520)

	- wait for result

	- return result

- main()

	- call function depthClient 

	- print result

==========================================================================================================================

**For heading**

**1.Heading.action**

float32 heading_setpoint	goal definition
float32 heading_final		result definition  
float32 heading_error		feedback          

**2.Heading Server**

- define class 'headingAction'

	- define result & feedback
 
	- define SimpleActionServer = _ds

- subscribe to /imu/HeadingTrue_degree (with callback 'heading_cb' that sets heading-value)

	- define callback function 'headingCallback' (that gets executed when request come)

		- while heading goal not achieved (compare heading-setpoint with heading-value)

			- if pre-empted then break

- compute feedback.heading_error (heading-value - heading goal) & publish

		- when heading goal achieved

			- result.heading_final = feedback.heading_error


- main() just declares the class



**3.Heading Client**

- define function 'headingClient'

	- define SimpleActionClient...connected to 'headingServer'

    	- send goal (heading_setpoint=30)

	- wait for result

	- return result

- main()

		- call function headingClient 

		- print result
