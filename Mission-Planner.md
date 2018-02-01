
explanation of the mission planner for robosub tasks 

- defines a function main()

- creates a SMACH state machine 'sm' with output ['sink', 'not-sink']
	
- opens the container and adds simple action state 'SINK_ALPHEUS'  to the container 
        
	- gets a callback 'sink_goal_callback' when the action needs a goal thus creates goal message on demand and 
          returns goal

		- depth_setpoint = INITIAL_PRESSURE (= 520)

	- sends  action goal to 'depthServer' (the action server)

	- this will give a goal that can succed,preempt or abort the action state when it is received

	- we map all three outputs (succeed, pre-empt & aborted) for this state onto 'sink' for the state machine
