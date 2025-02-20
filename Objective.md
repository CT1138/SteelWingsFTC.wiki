# The Objective class acts as a holder for an array of Task classes to be used as a sequence.

# Constructor
`public Objective(DcMotor[] aoMotors, Servo[] aoServos, Task[] aoTasks)`
* `DcMotor[] aoMotors`: Array of DcMotors
* `Servo[] aoServos`: Array of Servos
* `Task[] aoTasks`: Array of Tasks to assemble the sequence

**You can put in as many or as little DcMotors / Servos as long as the number of entries in each array is proportional to the number of positions the tasks have been programmed for**

# Example Instantiation
```java
Tasks[] moTasks = {
// tasks here......
}
Objective foGrabFromWall = new Objective(moMotors, moServos, moTasks);
```

# Writing an objective as a Getter Method
```java
public final Objective foGrabFromLowerRung(double adArmPower) {
    Task[] moTasks = {
        new Task("Get into Position", new double[]{0.0}, new int[]{0, miElbowForward, 0}, adArmPower, 0),
        new Task("Grab", new double[]{1.0}, new int[]{-1, -1, -1}, adArmPower, 1),
        new Task("Raise While Holding it", new double[]{1.0}, new int[]{200, -1, -1}, adArmPower, 0),
        new Task("Return to Zero", new double[]{1.0}, new int[]{0, 0, 0}, adArmPower, 0)
    };

    return new Objective(moMotors, moServos, moTasks);
}
```

# Public Methods
## `public void run(ElapsedTime aoRuntime, boolean abFloor`)
Runs the array of Tasks given in the constructor. The order of execution will be from the first element of the array to the last.
* `ElapsedTime aoRuntime`: ElapsedTime object used to handle timings between tasks
* `boolean abFloor`: this is currently special to our 2024 design, it is the value of a touch sensor that checks if the Arm extension has reached its lowest position. If true, it will stop further lower movement of "Arm_Extend"

## `public boolean canMoveOn()`
Checks if all the motors are at their target positions or if they are busy. If a single motor related to the objective is active, it will return false.

## `public void stop()`
Stops the current sequence.

# Private Methods
## `public boolean isBusy(Task aoTask)`
Checks if all the motors have reached their target positions, returns FALSE if true, returns TRUE if false.
