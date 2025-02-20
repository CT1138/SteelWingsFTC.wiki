# The Mecanum class calculates power values for each drivetrain motor
**This assumes the robot drivetrain uses a Mecanum drivetrain.**

# Constructor
`public Mecanum(double adDefaultSpeed)`
* `double adDefaultSpeed`: The default speed percentage to run the motors at when the speed limit isn't lifted.

# Example Instantiation
```java
Mecanum moMecanum = new Mecanum();
```
# Example Usage
```java
// Make a double array and assign it to mecanum.calculate()
double[] wheelpower = mecanum.calculate(drive, strafe, -twist, gamepad2.right_bumper);

// Set the power for each of your DC Motors as an element in the array.... wheelpower[x]
Drive_FrontLeft.setPower(wheelpower[0]);
Drive_FrontRight.setPower(wheelpower[1]);
Drive_RearLeft.setPower(wheelpower[2]);
Drive_RearRight.setPower(wheelpower[3]);
```

# Public Methods
## `public double[] calculate(double drive, double strafe, double twist, boolean uncap)`
Calculates the powers to set your drivetrain motors based on gamepad inputs. We cannot directly access gamepad values in the scope of this class, so we must import them here
* `double adDrive`: The forward/backward movement input
* `double adStrafe`: The left/right movement input
* `double adTwist`: The rotation movement input
* `boolean abUncap`: A true/false on whether to lift the speed limit set in the constructor method

# Private Methods
