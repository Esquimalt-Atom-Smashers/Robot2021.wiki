
# About

Jump to: [How it works](https://github.com/Esquimalt-Atom-Smashers/Robot2021/wiki/Pattern-Autonomous/#how-it-works)  
Jump to: [How to use it](https://github.com/Esquimalt-Atom-Smashers/Robot2021/wiki/Pattern-Autonomous/#how-to-use-it)

The [PatternAutonomous.java](https://github.com/Esquimalt-Atom-Smashers/Robot2021/blob/master/src/main/java/frc/robot/autonomous/PatternAutonomous.java) class is a robot component. This means it extends the [ComponentBase.java](https://github.com/Esquimalt-Atom-Smashers/Robot2021/blob/master/src/main/java/frc/robot/ComponentBase.java) class. For more information about components see: [The Component System](https://github.com/Esquimalt-Atom-Smashers/Robot2021/wiki/The-Component-System).

It should be used to set a specific path for the robot by inputting a set of instructions in its constructor.

## How it works

In the class' constructor, it takes a vararg array of [Instruction](https://github.com/Esquimalt-Atom-Smashers/Robot2021/blob/master/src/main/java/frc/robot/autonomous/Instruction.java) objects:
```java
public PatternAutonomous(Robot bot, Instruction... defaultInstructions) { ... }
```
The array is added to the `ArrayList<Instruction> instructions;` variable.

Several fields are declared which are used later in the teleopPeriodic method:
```java
private Instruction currentInstruction;
private int waitBefore = 0;
private double moveAmount = 0;
private double rotateAmount = 0;
private int waitAfter = 0;
```

This class overrides the teleopPeriodic method in the ComponentBase.java class. Here it begins by checking if no `currentInstruction` is set and if there are more instructions in the `instructions` ArrayList. If we are all out of instructions we stop the method:
```java
if (currentInstruction == null && instructions.size() > 0) { ... } else if (currentInstruction == null) { return; }
```
Inside of the above if statement, the `currentInstruction` variable is set to the value in slot 0 of the `instructions` ArrayList, then its values are copied to a set of fields:
```java
currentInstruction = instructions.get(0);

waitBefore = currentInstruction.getWaitBefore();
moveAmount = currentInstruction.getMoveAmount();
rotateAmount = currentInstruction.getRotateAmount();
waitAfter = currentInstruction.getWaitAfter();
```
At this point if there is a `currentInstruction` set, and all our values are 0, we set the `currentInstruction` to null:
```java
if (currentInstruction != null && waitBefore == 0 && moveAmount == 0 && rotateAmount == 0 && waitAfter == 0) {
    currentInstruction = null;
}
```
If that isn't the case and `currentInstruction` is set, **and** our values aren't all equal to 0, we begin to execute the code corresponded with our values.

This is first done by checking if the `waitBefore` variable is greater than 0, if it is we remove 1 from it and no other code is executed:
```java
if (waitBefore > 0) { waitBefore--; } else ...
```
Next, the `moveAmount` and `rotateAmount` variables are checked and the robot is moved accordingly. Since we only want to move the robot by 1 each call to teleopPeriodic there is a bit more code to do with this which is why it isn't shown here.

After this, the only remaining thing is removing anything from `waitAfter` (should `waitBefore`, `moveAmount`, and `rotateAmount` be equal to 0). This is done identically to how it's done with `waitBefore`:
```java
if (waitAfter> 0) { waitAfter--; }
```

## How to use it

If you want to use Pattern Autonomous to give the robot a set of instructions, it is quite simple.

Firstly, go to the [Main.java](https://github.com/Esquimalt-Atom-Smashers/Robot2021/blob/master/src/main/java/frc/robot/Main.java) class and add a new [PatternAutonomous](https://github.com/Esquimalt-Atom-Smashers/Robot2021/blob/master/src/main/java/frc/robot/autonomous/PatternAutonomous.java) component. In the parameters for the object's constructor pass the robot some instructions:
```java
RobotBase.startRobot(() -> {
  Robot robot = new Robot();
  robot.addComponent(new PatternAutonomous(robot, new Instruction(500, 0, 1000, 0), new Instruction(3000, 0)));
  return robot;
});
```
In this example, we pass two [Instruction](https://github.com/Esquimalt-Atom-Smashers/Robot2021/blob/master/src/main/java/frc/robot/autonomous/Instruction.java) objects to the PatternAutonomous constructor.

The first is: `new Instruction(500, 0, 1000, 0)` which means the robot will first wait 1 second (500 * 2 ms), then rotate for 2 seconds (1000 * 2 ms).
The two zeros control: the amount you move, then the amount you wait after moving and rotating.

The second instruction: `new Instruction(3000, 0)` moves forward for 6 seconds (3000 * 2 ms) while not rotaing (0).