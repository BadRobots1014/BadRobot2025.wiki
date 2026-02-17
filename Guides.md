This contains a running list of guides centered around common tasks / systems.

> [!IMPORTANT]
> The [robotpy wiki](https://robotpy.readthedocs.io/en/stable/) serves as a reference (function by function breakdown) that is helpful when reading these guides.

- Understanding robot.py and RobotContainer (TODO)
- Creating a Subsystem (TODO)
- Working With Motors (TODO)
- Working With Encoders (TODO)
- Interacting With Network Tables (TODO)
- Creating a Command (TODO)
- Binding a Button (TODO)

## Understanding robot.py and RobotContainer

robot.py and the RobotContainer(s) are the most important parts of the code. robot.py is the **entry point** of the code. Think of it like a **main file** that you would have in most languages, it is just tailored for FRC robots.

## Creating a Subsystem

A subsystem is the code representation for specific component or system built on top of the robot (the actual system). Common examples of this are shooters, intake motors, drivetrains, and climbers. A subsystem should be isolated from every other subsystem, and coordination between them should be done through commands.

