# It helps the driver perform basic tasks such as:
* Pickup hatches from the loading station or floor
* Pickup cargo balls from the floor
* Place hatches on the first and second levels
* Place cargo in the first or second levels of the rocket or in the cargo ship

## Normal arm operation
* Preset positions for different operations
   * Floor pickup
   * Cargo pickup
   * Hatch pickup/place on first level - velcro mode
   * Hatch pickup/place on first level - grabber mode
   * Hatch place on second level - velcro mode
   * Hatch place on second level - grabber mode
   * Cargo place in Cargo Ship
   * Cargo place in Rocket first level
   * Cargo place in Rocket second level
* Hatch pickup from floor
   * Intake rotates to velcro-down position and arm moves to an inch above the carpet
   * On a held trigger, the arm drops the velcro to touch the hatch
   * On a released trigger, the arm goes back to an inch above the carpet
* Hatch pickup from the loading station
   * Intake rotates to present the grabber to the loading station and arm moves to the correct height
   * On a pressed trigger, the grabber latches onto the hatch
* Hatch place on target
   * Intake rotates to present hatch to place target and arm moves to the correct height
   * On a pressed trigger, the grabber releases the hatch
* Cargo pickup from floor
   * Intake rotates to angle the rollers for pickup and arm moves to the correct height
   * On a pressed trigger, the rollers spin for pickup
   * Rollers keep spinning until a current spike indicates a collected ball
   * Rollers drop to holding power
* Cargo place in target
   * Intake rotates to angle the rollers for placement and arm moves to the correct height
   * On a pressed trigger, the rollers spin briefly to shoot.  The shoot power may be different for cargo ship vs. rocket

## Detailed arm control
| position\mode | cargo | Velcro hatch | grabber hatch |
| :---: | --- | --- | --- |
| 4 | cargo ship | x | x |
| 3 | rocket 2 | rocket 2 | rocket 2 |
| 2 | rocket 1 | low hatch | low hatch |
| 1 | floor pickup | floor pickup | floor pickup |

Mode select:
* Y - cargo mode
* X - Velcro hatch
* B - grabber hatch

Play controls:
* A - Action; depends on situation
   * cargo - grab or shoot cargo
   * Velcro hatch - pick or place hatch
   * grabber hatch - grab or release hatch
* Left bumper - cycle preset to lower position
* Right bumper - cycle preset to higher position
* Left trigger - nudge arm lower, maintaining orientation of intake head
* Right trigger - nudge arm higher, maintaining orientation of intake head