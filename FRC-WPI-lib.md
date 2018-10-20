Sorry about the lines of seemingly unexplained reference. The person who copied these down was trying to keep up with Eric, and the guy fixing the sentences doesn't know what he's (I'm) doing.

### **Robot Class**
* There is no robot method, meaning do not MAKE CONSTRUCTOR.
* The first method is robotInit which is initialized when the robot turns on.
* robotInit is used to initialize subsystems; init == initialize.
* robotInit also initializes cameras and choosers.
* disabledInit is called when the robot is disabled.
* disabledPeriodic is called repeatedly called while robot is being disabled.
* Roborio prevents the motor from running when the robot is disabled.
* teleopInit is called when the robot is enabled in teleop mode.
* teleopPeriodic is used to call the scheduler to use commands.
* autonomousInit is used to start autonomous command; create command, use .start to see if _____ is not null; if true it runs.
* autonomousPeriodic runs continuously when teleop is enabled.
* testPeriodic uses the live window. (don't worry; you probably will never use it)
***

### **Subsystems** 
* Define motors, how the motor moves, and how it is controlled.
* The general structure of a subsystem includes the motors used, a method that uses the motors, and a default command.
* Setting something to a default command requires that says something like "requires(Robot.subsystem)."
* Setting something as a default command makes it so that the command is running as long as the subsystem exists and as long as another command is not being used.
* Create command disable default command-> requires(Robot.subsystem) and set Timeout-> 
setTimeout(seconds) or how long it runs in seconds

***

### **Commands**
* Initialize is called right before the first time the command is run
* Execute calls the command repeatedly until it is interrupted or is finished
* isFinished is run after the command is done and leads to the End method
* The End method returns false and stop running the command
* If the command becomes interrupted by another command it goes to the interrupted method and returns false and stops the command

***

### **OI**
* OI is helpful to organize our user controls into one class
* Usually has Joysticks and its buttons
* Joystick buttons are separate objects
* They include the port number which signifies the button it is on
* To figure out a buttons port number go to the usb section in the driver station and press the buttons to see the button 
number
* The buttons are ordered first the top left slot and goes down 
* There are two joystick get methods
* There is the getY and X and the the getRawButton
* The getRawButton takes one int and that int value represent the button id
* Can make OI static, but is essentially a subsystem and behaves like one 
***
### **RobotMap**
* Similar to OI as both declare and assign things
* RobotMap declares and assigns actuators and sensors
* Can accept and receive signals from the robot, different from OI because that receives signals from driverstation; they are separated for organization
* You make a OI object, but not an RobotMap
* RobotMap is a purely static class
* Used as a Library
* The contents of RobotMap is gonna be sorted into subsystem, that is why it is static
***

### **Autonomous** 
* command groups has no method in it only a constructor, constructor to require a subsystem and to sequence commands.
* addSequential adds the command in the argument to the sequence.
* addParallel branches off the main sequence
* order matters for how you write the sequence Ex: Seq A to Par C to Seq B compared to Seq A to Seq B to Par C
* To continue a sequence off a parallel command, Make a new command group and add that as a parallel
* The command group will NOT end till all commands inside are done
* The time it takes to finish a command is important
* A Sequential command will run as soon as the the other sequential finishes
* if you have a command group that does command after a sequence it doesn't matter if you add Par or Seq



There are some slides [here](https://docs.google.com/presentation/d/11409nKwgc1vR0TxkldJkRw2iU2i82hGcBY0ilRiTdSc/edit#slide=id.g1e8e567bb7_0_57) if you want them.