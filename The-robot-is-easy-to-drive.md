## It should accelerate and decelerate without tipping
* The robot should be stable on its own.  But if necessary, the acceleration and deceleration can be limited in software to reduce the likelihood of tipping.  The acceleration limit is set on the Shuffleboard and remembered as a preference.

## It should drive in a straight line at low and high speeds
* The robot has encoders on the main drive that can be used to ensure the robot drives straight.  The two encoders are compared together and corrections are applied to the steering via a PID velocity controller.

## It should turn consistently at low and high speeds
* The robot has encoders on the main drive that can be used to regulate both slow and fast turns.  The two encoders are compared together and corrections are applied to the steering via a PID velocity controller.