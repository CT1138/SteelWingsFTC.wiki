# The Task class is a data class storing target positions for all the DcMotors and Servos your robot will have. 

# Constructor
`public Task(String asName, double[] adServoPositions, int[] aiMotorPositions, double adMotorPower, int aiWaitFor)`
* `String asName`: Name of the task, functionally useless but increases readability
* `double[] adServoPositions`: Positions for every Servo defined in your parent Objective, the order of these positions should be identical to the order of servos in your parent Objective
* `int[] aiMotorPositions`: Positions for every DcMotor defined in your parent Objective, the order of these positions should be identical to the order of DcMotors in your parent Objective
* `double adMotorPower`: The power to run all the motors at
* `int aiWaitFor`: Number of seconds to wait until proceeding to the task after this.

**Positions can be set to -1 to skip updating the motor/servo that turn**

# Example Instantiation
```java
Task miTask = new Task("Get into Position", new double[]{0.0}, new int[]{0, 700, -}, 1.0, 0);
```

# Making an array of Tasks
```java
Task[] moTasks = {
    new Task("Get into Position", new double[]{0.0}, new int[]{0, miElbowForward, 0}, mdArmPower, 0),
    new Task("Grab", new double[]{1.0}, new int[]{-1, -1, -1}, mdArmPower, 1),
    new Task("Raise While Holding it", new double[]{1.0}, new int[]{200, -1, -1}, mdArmPower, 0),
    new Task("Return to Zero", new double[]{1.0}, new int[]{0, 0, 0}, mdArmPower, 0)
};
```

# Public Methods
## `public void run(DcMotor[] aoMotors, Servo[] aoServos, boolean abFloor)`
Method to execute a singular task. Intended for use in LinearOpModes where it is less necessary to have the Objective class for handling sequential execution
* `DcMotor[] aoMotors`: An array of motors your sequence of tasks will use. This can use as many or as few motors you want, depending on what you need this taskto do.
* `Servo[] aoServos`: An array of servos your sequence of tasks will use. This can use as many or as few motors you want, depending on what you need this task to do.
* `boolean abFloor`: boolean representing the touch sensor that checks if Arm_Extend has bottomed out

## `public String name()`
Returns the name of the task

## `public final double[] servoPositions()`
Returns the array of servoPositions

## `public final double servoPosition(int aiIndex)`
Returns the servoPosition specified by `aiIndex`

## `public final int[] motorPositions()`
Returns the array of motorPositions

## `public final int motorPositions(int aiIndex)`
Returns the motorPosition specified by `aiIndex`

## `public final double motorPower()`
Returns the set motor power

## `public final int waitFor()`
Returns the amount of seconds the task needs to wait before proceeding to the next task

# Private Methods
