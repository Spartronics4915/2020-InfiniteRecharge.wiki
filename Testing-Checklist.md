# Autonomous
 0. Verify Dashboard displays the Autonomous paths + Alliance color
 1. For all autonomous paths
   - Test auto path + shooting 5 balls
   - If exists, test picking up additional balls + shoot

# Vision

# Launching Fuel Cells 


# Harvesting Fuel Cells -- this includes intake to indexer operations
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

# Control Panel Spinner
Important: Use driver station to specify FMS colors for testing
 0. Verify the motors and sensors are operational
  - Verify motors and encoders are spinning in the expected direction
 1. Press the lifting/raise button.
  - If implemented safety, verify robot slows or stops prior to lifting
 2. Press the lower button.
  - Can the mechanism lower while under the control panel?
 3. Press the spin to color button. For all 4 colors (red, blue, green, yellow)
  - Use driver station to specify FMS color
  - Verify dashboard displays the FMS color
  - Verify the panel color positions correctly
 4. Press the spin for number of color rotations button.
  - Test happy path -- 
  - Test interrupts -- what happens if driver presses the 'rotation' button a 2nd time?
 5. Driver test for robot+control panel alignment
   - Reduce driving speed (or stop) before raising the mechanism
   - Centrally align the robot under the control panel for sensor readings

# Climber