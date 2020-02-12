Background: This checklist is mostly focused on the system-level integration and testing needs reflected from on-the-field robot performance and driver needs. Assumption is that each subsystem will verify their operations at a granular level (such as intake start/stop intake motors) which is not covered here. 

### Priorities: from the driver perspective
 1. Trench run and control panel alignment --> determine the ultrasonic sensor requirement
 2. For Control Panel rotations and positioning --> discuss the human + robot process -- while the robot can handle the rotations, driver team are responsible for alignment and verification that task is complete via FMS lights at the color panel. This could be a visual task taken on by the human player

### Autonomous
 0. Verify Dashboard displays the Autonomous paths + Alliance color
 1. For all autonomous paths
   - Test auto path + shooting 5 balls
   - If exists, test picking up additional balls + shoot

### Vision + Driver Cameras
 0. For all cameras, verify Vision+Dashboard integration
 1. For driver cameras verify ... ?such as switching back/forward?
 2. For vision camera verify
   - Dashboard support w/ target-in-range visual
   - Turret integration

### Launching Fuel Cells -- this includes Launcher (turret+hood) and Indexer operations

### Harvesting Fuel Cells -- this includes Intake to Indexer operations
 0. Verify the motors and sensors are operational
   - Verify the motors and encoders are spinning in the expected direction
   - Verify the distance traveled for spinning a single index
   - Verify that the ball held sensor is positioned for holding balls
   - Verify indexer's ball sense sensor is sensing ball in/empty 
 1. Test Intake
   - Press Intake start/stop buttons
   - Intake a single ball and verify ball is held
   - Test 'fuel ball stuck' mode for releasing a ball
   - If there are Dashboard indicators for ball count -- verify it is correct
 2. Test Indexer
   - Verify indexer reliably turns by quarters

### Control Panel Spinner
Important: Use driver station to specify FMS colors for testing
Question: Is there any dashboard updates to indicate task completion (akin of FMS lights) or camera view for the driver?
 0. Verify the motors and sensors are operational
  - Verify motors and encoders are spinning in the expected direction
  - Verify the limit switch and optical flag's values aren't reversed.
 1. Press the lifting/raise button.
  - If implemented safety, verify robot slows or stops prior to lifting
 2. Press the lower button.
  - Can the mechanism lower while under the control panel?
 3. Press the spin to color button. For all 4 colors (red, blue, green, yellow)
  - Use driver station to specify FMS color
  - Verify dashboard displays the FMS color
  - Verify the panel color positions correctly
  - Is there room for error when we back away?
 4. Press the spin for number of rotations button.
  - Test happy path -- 
  - Test interrupts -- what happens if driver presses the 'rotation' button a 2nd time?
    - (@binnur) Rotations should queue when the driver presses the 'rotation' button multiple times. --> @j-james, is that mean FMS will count more than 5 rotations, which will reset the rotation count to 0?
  - Test the automatic control panel color rotation button
    - Verify the panel rotator lifts properly
    - Verify the panel rotator doesn't accidentally spin the wheel when lowering
  - Test the automatic control panel wheel rotation button
    - Above questions?
    - Does the panel rotator spin the correct number of rotations (it's implemented differently)
 5. Driver test for robot+control panel alignment
   - Reduce driving speed (or stop) before raising the mechanism
     - (@binnur) As of Tuesday, this still needs to be implemented (we've been prioritizing tests)
   - Centrally align the robot under the control panel for sensor readings
     - (@binnur) this functionality was axed because hardware ppl don't have time to mount the ultrasonic sensors before bag day
     - A question is, do we need that functionality? (Mounting brackets are CADded, but not printed) --> @j-james, I added a 'priority' section at the top. This is a great question for our driver as it impacts both control panel alignment and fast speed trench runs.

### Climber
0. Check that the motors are operational
- Verify that the lightsaber motor extends / retracts in the right direction
- Verify the winch winch in the right direction? 
- Our code relies on detecting the winch stalling. Does that work?
1. Can the climber mechanism support the robot?
- Verify that the hook doesn't slip
- Does our reliability depend on our height from the ground?
2. Which is more reliable, the automatic or manual raise / lower?
- How likely is it that we hook onto the wrong height?
3. How is the durability of the climb system?
- If we run into the hanging bar, is the climber okay?
- Verify that the hook properly detaches from the lightsaber
- Verify that running the extend command for too long won't break the lightsaber
