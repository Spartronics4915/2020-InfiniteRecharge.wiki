**_IMPORTANT: In-progress stream of thoughts and comments I have gathered from communications... Feel free to add to this raw stream._** 

Document objective: at a minimum identify the critical requirements, dependency and integration needs across the team for my own (i.e. Binnur's) personal mental tracking :)

## Autonomous strategy
- Delay start to shooting to allow alliance partner to go first
- N-ball auto 

## Control Panel & Rotation Controls
- Detect and report on Shield Generation state readiness and activation
  - FMS feedback and alert drivers via dashboard, bling, etc.
  - FMS feedback to alert required color for Rotation Control (stage 2 completion) via dashboard, bling, etc.
- High confidence readings of Control Panel and its rotation
  - Driver camera, vision, or color sensor to read and report on color states
  - Off-robot color calibration support to increase confidence levels -- calibration inputs provided via dashboard, network tables, ...
  - Reporting of rotation counts
  - Optimization of rotation to turn to the required color (left or right controls for rotation)

## Driver optimization
- Shooting — when does the robot shoot and how to alert the driver of target acquiring
    - Vision & auto-aim
    - Driver camera
    - Others?
- Auto-steering support for driving under the Control Panel
    - Wall following via sensor support to enable high speed driving
    - ?
- Visual signals to help aid Driver during the game
    - Visual feedback on the dashboard
    - Robot bling feedback

## Pit maintenance optimization
- Tuning process or test process at the pit to ensure turret/shooter auto-aim working as designed after any mechanical updates 
- 

## Programming/driver control solution for known issues:
- power cell stickiness

## Driver Station
TBD -- sync w/ electronics team as well

## Vision + Driver Camera
. Driver cameras are ready for test drive
	- dashboard integration
	- temporary mounting on robot: mechanical + electronics
	- related documentation for driver notebook drafted for review (configuration, troubleshooting)
	- next steps for optimization and work prioritized
2. Auto-aiming test bed/prototype 
	- turret mounted camera w/ raw calculation output
	- APIs to feed into the turret subsystem
	- approach to test performance & tolerance assumptions 
3. Control panel rotation w/ vision assist
	- reporting of color from vision system w/ some confidence 
	- display the color seen on dashboard and maybe robot bling 
	- off-robot color tuning process to increase confidence

## Vision+Driver Camera
1. Vision Camera (Mounted ON the rotating turret)
    * To be used for automatic aiming of the turret
    * Can provide distance, angle offset, potentially height
2. Driver Camera (Mounted ON the rotating turret)
    * Used as a backup in the event that the vision camera dies.
    * Constantly or on command visible to Mechanism Controller (gunner).
    * Has an aiming reticle showing where the vision camera 'thinks' the target is
        * Nb: This would have to involve some translation between vision camera frame 👉wide angle driver camera. The exact geometry behind this is not immediately obvious to me, however Mark seems familiar with it.
3. Forward Drive Camera 
    * Likely aligned with the 'Hoover' side of the robot
    * Behaves similar to the direction-switching cameras of last year
    * 'Switchable' with the reverse camera
    * Has a set of aiming bars displaying the FOV of the vision camera, such that the driver can manually (if needed) face the vision target and lock on
        * In the place of aiming bars, could simply have an arrow directing the driver which direction to turn
4. Reverse Drive Camera
    * Opposite side of the drive camera
    * 'Switchable' with the forward camera
5. Upward Facing Drive Camera
    * Camera facing straight upward (Similar to 488's last year camera localization, if that helps)
    * Used for *manual* driver control of the control panel
    * Can also be used for climbing alignment
        * May involve aiming reticle of some kind
