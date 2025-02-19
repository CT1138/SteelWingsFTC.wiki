1. Make your **TeleOP/Auton Class**
2. Make a **data class** to hold your Objectives (see `package org.firstinspires.ftc.teamcode.clubFair` for example)
3. Write all your **Objectives** as [Getter Methods](https://www.w3schools.com/java/java_encapsulation.asp)
4. Include your **data class** in your **TeleOP Class**
5. Use your **Getter Methods** from your **Data Class** when needed to execute your objectives (*Objective.run()*)

## Example Objective as a getter method:
    
```java
public final Objective foWave(double mdArmPower) {
        // Build Tasks Array
        Task[] miTasks = {
         // new Task(name,                  servoPositions,     motorPositions,            motorPowers,     waitFor)
            new Task("Raise Arm",   new double[]{1.0},  new int[]{200, -1, -1},    mdArmPower, 4),
            new Task("Wave Up",     new double[]{0},    new int[]{-1, 430, 100},     mdArmPower * 0.5, 0),
            new Task("Wave down",     new double[]{1.0},  new int[]{-1, 560, -100},    mdArmPower * 0.5, 0),
            new Task("Wave Up",     new double[]{0},    new int[]{-1, 430, 100},     mdArmPower * 0.5, 0),
            new Task("Wave down",     new double[]{1.0},  new int[]{-1, 560, -100},    mdArmPower * 0.5, 0),
            new Task("Wave Up",     new double[]{0},    new int[]{-1, 430, 100},     mdArmPower * 0.5, 0),
            new Task("Wave down",     new double[]{1.0},  new int[]{-1, 560, -100},    mdArmPower * 0.5, 0),
            new Task("Hold Arm",    new double[]{1.0},  new int[]{-1, -1, -1},       mdArmPower, 2),
            new Task("Zero Arm",    new double[]{1.0},  new int[]{0, 0, 0},          mdArmPower, 0)
        };
        // Return the array of tasks as an objective object
        return new Objective(miMotors, miServos, miTasks);
}
```