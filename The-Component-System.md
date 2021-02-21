
# About
Jump to: [What is a component?](https://github.com/Esquimalt-Atom-Smashers/Robot2021/wiki/The-Component-System#how-does-it-work)  
Jump to: [Adding a component to the robot](https://github.com/Esquimalt-Atom-Smashers/Robot2021/wiki/The-Component-System#adding-a-component-to-the-robot)  
Jump to: [Creating a new component](https://github.com/Esquimalt-Atom-Smashers/Robot2021/wiki/The-Component-System#creating-a-new-component)

### What is a component?
A component--in this case--is any class which extends [ComponentBase.java](https://github.com/Esquimalt-Atom-Smashers/Robot2021/blob/master/src/main/java/frc/robot/ComponentBase.java). These components get attached to a robot after the robot's creation. The ComponentBase class contains methods which get called whenever their corresponding methods get called on the component's robot.
# How does it work?

Instead of putting tons of code into the [Robot.java](https://github.com/Esquimalt-Atom-Smashers/Robot2021/blob/master/src/main/java/frc/robot/Robot.java) file, we simply add components to the robot after creation.  For the robot to accept something as a component it must extend the [ComponentBase.java](https://github.com/Esquimalt-Atom-Smashers/Robot2021/blob/master/src/main/java/frc/robot/ComponentBase.java) class. This class has a bunch of methods that correspond to methods in Robot.java. When these methods are called on the robot, they get called on all the robot's components.

##  In the code

In the Robot.java file there is this field:
```java
private final ArrayList<ComponentBase> components = new ArrayList<>();
```
Which contains a list of components, to add a component to this list you need to use the `addComponent` method.
```java
public void addComponent(ComponentBase component) {
	components.add(component);
}
```
To give an example of how the robot passes method calls to its components lets look at the `teleopPeriodic` method:
```java
@Override
public void teleopPeriodic() {
	for (ComponentBase base : components) {
		base.teleopPeriodic();
	}
}
```
Here we see that in the robot's `teleopPeriodic` method it loops through all of the components in its `components` list executing their `teleopPeriodic` method.

# Adding a component to the robot

Components have to be added to the robot when it's created, which is why this should be done in [Main.java](https://github.com/Esquimalt-Atom-Smashers/Robot2021/blob/master/src/main/java/frc/robot/Main.java) (where the robot is created).

In Main.java there is the main method:
```java
public static void main(String... args)  {
	RobotBase.startRobot(() -> {
		Robot robot = new Robot();
		// Add components here
		return robot;
	});
}
```
If we want to add a component to the robot we should do so at the location of the "Add components here" comment. Let's say we have a class called CLPComponent which extends the [ComponentBase.java](https://github.com/Esquimalt-Atom-Smashers/Robot2021/blob/master/src/main/java/frc/robot/ComponentBase.java) class.  
If we wanted to add that component to the robot we would replace: "Add component here" with `robot.addComponent(new CLPComponent(robot));` the result would be:
```java
RobotBase.startRobot(() -> {
	Robot robot = new Robot();
	robot.addComponent(new CLPComponent(robot));
	return robot;
});
```

# Creating a new component

To create a new component create a new class and make it extend [ComponentBase.java](https://github.com/Esquimalt-Atom-Smashers/Robot2021/blob/master/src/main/java/frc/robot/ComponentBase.java). For our purposes we will just create an example class called ExampleComponent, this would start off by looking like this:
```java
import frc.robot.ComponentBase;
import frc.robot.Robot;

public class ExampleComponent extends ComponentBase {
	
	public ExampleComponent(Robot robot) {
		super(robot);
	}

}
```
This class just implements and calls ComponentBase's default constructor.

If we want to add any functionality to the component we need to extend a method from the ComponentBase class. For this example, we will make the robot constantly move forward slowly. To do this we must extend the `teleopPeriodic` method which gets called every 2 milliseconds.

We can do this like so:
```java
@Override
public void teleopPeriodic() {
	robot.move(0.1, 0);
}
```
The first parameter in the Robot's `move` method controls how much it moves forward, and the second controls how much it rotates. At 0.1 the robot will move forward 500 every second.

To add your component to the robot see: [Adding a component to the robot](https://github.com/Esquimalt-Atom-Smashers/Robot2021/wiki/The-Component-System#adding-a-component-to-the-robot)

Full code:
```java
import frc.robot.ComponentBase;
import frc.robot.Robot;

public class ExampleComponent extends ComponentBase {
	
	public ExampleComponent(Robot robot) {
		super(robot);
	}

	@Override
	public void teleopPeriodic() {
		robot.move(0.1, 0);
	}

}
```