# The SelfDriver class is able to run autonomous drivetrain operations.

# Constructor
```java
public SelfDriver(
IMU aoIMU,
String asLogoDirection,
String asUSBDirection,
DcMotor[] aoLeftMotors,
DcMotor[] aoRightMotors,
double adMotorCounts,
double adGearReduction,
double adWheelDiameter,
double adTurnGain,
double adDriveGain
)
```
* `IMU aoIMU` IMU to use for heading
* `String asLogoDirection` Direction of the Control hub's logo relative to the robot
* `String asUSBDirection` Direction of the Control hub's USB port relative to the robot
* `DcMotor[] aoLeftMotors` all motors on the left side of the drivetrain
* `DcMotor[] aoRightMotors` all motors on the right side of the drivetrain
* `Double adMotorCounts` The number of counts per motor revolution. Check the documentation for your motor to get this value
* `Double adGearReduction` The gear reduction between your motor and your wheel. For gearing UP, use a gear ratio less than 1.0, and for gearing DOWN, use a gear ratio greater than 1.0
* `Double adWheelDiameter` The Diameter of your wheels in INCHES.
* `Double adTurnGain` The gain factor applied to heading error to obtain turning power. 0.02 is a good value. Larger values are more responsive but less stable
* `Double adDriveGain` The gain factor applied to heading error to obtain drive power. 0.06 is a good value. Larger values are more responsive but less stable

# Example Instantiation
```java
Tasks[] moTasks = {
// tasks here......
}
Objective foGrabFromWall = new Objective(moMotors, moServos, moTasks);
```

# Writing an objective as a Getter Method
```java
moDriver = new SelfDriver(
moIMU, // IMU object
"FORWARD", // Logo Direction
"UP", // USB direction
moLeftMotors, // Array of all left-side motors
moRightMotors, // Array of all right-side motors
28, // Counts per motor rev
80, // Gear Reduction
2.95, // Wheel Diameter
0.02, // Turn Gain
0.06 // Drive Gain
);
```

# Public Methods
## `public void driveStraight(double adMaxDriveSpeed, double adDistance, double adHeading)`
Drives the robot straight forward.
* `double adMaxDriveSpeed`: The maximum speed of the motors
* `double adDistance`: The distance in INCHES to move to
* `double adHeading`: The heading to maintain

## `public void turnToHeading(double adMaxTurnSpeed, double adHeading)`
Turns the robot until it reaches its desired heading.
* `double adMaxTurnSpeed`: The maximum speed of the motors
* `double adHeading`: The heading to maintain

## `public void holdHeading(double adMaxTurnSpeed, double adHeading, double adHoldTime)`
Adjusts the robot to keep it in the correct heading for x amount of time.
* `double adMaxTurnSpeed`: The maximum speed of the motors
* `double adHeading`: The heading to maintain
* `double adHoldTime`: The time in seconds to hold the heading

## `public void getSteeringCorrection(double adDesiredHeading, double adProportionalGain)`
Calculates turning power needed to achieve the desired heading
* `double adDesiredHeading`: The desired heading
* `double adProportionalGain`: The gain factor

## `public void moveRobot(double adDrive, double adTurn)`
Move the robot based on a drive speed and a turn speed. No special calculations, this is the lowest level of movement SelfDriver has
* `double adDrive`: The drive speed
* `double adTurn`: The turn speed

## `public double getHeading()`
Gets the current heading of the robot. This value is RELATIVE to the last heading reset.

# Private Methods
## `private RevHubOrientationOnRobot configureIMU(String asLogoDirection, String asUSBDirection)`
To configure the IMU, we need to tell the code where the IMU is facing, this is a simplified way to do that.
* `String asLogoDirection`: Direction of the Control Hub Logo
* `String asUSBDirection`: Direction of the USB port on the Control Hub.