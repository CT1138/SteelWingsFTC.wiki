# The Task class is a data class storing target positions for all the DcMotors and Servos your robot will have. 

# Constructor
`public Task(String asName, double[] adServoPositions, int[] aiMotorPositions, double adMotorPower, int aiWaitFor)`
* `String asName`: Name of the task, functionally useless but increases readability
* `double[] adServoPositions`: Positions for every Servo defined in your parent Objective, the order of these positions should be identical to the order of servos in your parent Objective
* `int[] aiMotorPositions`: Positions for every DcMotor defined in your parent Objective, the order of these positions should be identical to the order of DcMotors in your parent Objective
* `double adMotorPower`: The power to run all the motors at
* `int aiWaitFor`: Number of seconds to wait until proceeding to the task after this.

# Public Methods
## `public String name()`
Returns the name of the task

## `public final double[] servoPositions()`
Returns the array of servoPositions

## `public final double servoPosition(int miIndex)`
Returns the servoPosition specified by `miIndex`

## `public final int[] motorPositions()`
Returns the array of motorPositions

## `public final int motorPositions(int miIndex)`
Returns the motorPosition specified by `miIndex`

## `public final double motorPower()`
Returns the set motor power

## `public final int waitFor()`
Returns the amount of seconds the task needs to wait before proceeding to the next task

# Private Methods
