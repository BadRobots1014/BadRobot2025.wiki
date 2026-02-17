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

`robot.py` - Barebones example
```python
class MyRobot(commands2.TimedCommandRobot):
    """
    Command v2 robots are encouraged to inherit from TimedCommandRobot, which
    has an implementation of robotPeriodic which runs the scheduler for you
    """

    def robotInit(self) -> None:
        """
        This function is run when the robot is first started up and should be used for any
        initialization code.
        """
        pass

    def robotPeriodic(self) -> None:
        """This function is called every 20 ms, no matter the mode. Use this for items like diagnostics
        that you want ran during disabled, autonomous, teleoperated and test.

        This runs after the mode specific periodic functions, but before LiveWindow and
        SmartDashboard integrated updating."""
        pass

    def disabledInit(self) -> None:
        """This function is called once each time the robot enters Disabled mode."""
        pass

    def disabledPeriodic(self) -> None:
        """This function is called periodically when disabled"""
        pass

    def autonomousInit(self) -> None:
        """This autonomous runs the autonomous command selected by your RobotContainer class."""
        pass

    def autonomousPeriodic(self) -> None:
        """This function is called periodically during autonomous"""
        pass

    def teleopInit(self) -> None:
        """This function is called once each time the robot enters TeleOp"""
        pass

    def teleopPeriodic(self) -> None:
        """This function is called periodically during operator control"""
        pass
```



## Creating a Subsystem

A subsystem is the code representation for specific component or system built on top of the robot (the actual system). Common examples of this are shooters, intake motors, drivetrains, and climbers. A subsystem should be isolated from every other subsystem, and coordination between them should be done through commands.

