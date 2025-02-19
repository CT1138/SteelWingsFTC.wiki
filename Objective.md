# The Objective class acts as a holder for an array of Task classes to be used as a sequence.

# Constructor
`public Objective(DcMotor[] aiMotors, Servo[] aiServos, Task[] aiTasks)`
* `DcMotor[] aiMotors`: Array of DcMotors
* `Servo[] aiServos`: Array of Servos
* `Task[] aiTasks`: Array of Tasks to assemble the sequence

**You can put in as many or as little DcMotors / Servos as long as the number of entries in each array is proportional to the number of positions the tasks have been programmed for**

# Example Instantiation
```java
Tasks[] miTasks = {
// tasks here......
}
Objective foGrabFromWall = new Objective(miMotors, miServos, miTasks);
```

# Writing an objective as a Getter Method
```java
public final Objective foGrabFromLowerRung(double mdArmPower) {
    Task[] miTasks = {
        new Task("Get into Position", new double[]{0.0}, new int[]{0, miElbowForward, 0}, mdArmPower, 0),
        new Task("Grab", new double[]{1.0}, new int[]{-1, -1, -1}, mdArmPower, 1),
        new Task("Raise While Holding it", new double[]{1.0}, new int[]{200, -1, -1}, mdArmPower, 0),
        new Task("Return to Zero", new double[]{1.0}, new int[]{0, 0, 0}, mdArmPower, 0)
    };

    return new Objective(miMotors, miServos, miTasks);
}
```

# Public Methods
## `public void run(ElapsedTime runtime, boolean abFloor`)
Runs the array of Tasks given in the constructor. The order of execution will be from the first element of the array to the last.
* `ElapsedTime runtime`: ElapsedTime object used to handle timings between tasks
* `boolean abFloor`: this is currently special to our 2024 design, it is the value of a touch sensor that checks if the Arm extension has reached its lowest position. If true, it will stop further lower movement of "Arm_Extend"

## `public void stop()`
Stops the current sequence.

# Private Methods
## `public boolean isBusy(Task mtTask)`
Checks if all the motors have reached their target positions, returns FALSE if true, returns TRUE if false.
