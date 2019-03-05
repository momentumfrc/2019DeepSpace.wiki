# Normal vs Fallback modes of operation
The robot normally offers several types of assists for driving and manipulating game pieces.  It's easiest to drive with these assists operational.  But for those assists to function, all the sensors on the robot need to be working correctly.  If any sensors fail, there are available fallback modes.

# Fallback driving
Normal driving uses the drive encoders to maintain straight-line motion and regulate turning speed.  If either of the encoders fail, basic driving can be selected on the Shuffleboard.

# Fallback arm control
Normal arm control uses the SparkMAX/NEO internal encoder for the shoulder and wrist joints.  If either of those encoders fail, the NEO motor is useless, so no fallback mode is available in that case.  Likewise for basic CAN bus communications.  However, there is a known issue where the CAN bus can get noisy and interfere with smooth SmartMotion control.  In this case, the Arm can be put into a basic control mode via a selection on the Shuffleboard.