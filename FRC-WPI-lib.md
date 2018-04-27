### **Robot Class**
* There is no robot method, meaning do not MAKE CONSTRUCTOR
* First method is robotInit
* robotInit is initialized when the robot turns on
* Used to initialize subsystems->init == initialize 
* Also for cameras and choosers
* disabledInit is called when the robot is disabled
* disabledPeriodic is called repeatedly called while robot is being disabled
* Roborio prevents motor from running when it is disabled
* teleopInit called when enable in teleop mode
* teleopPeriodic to call the scheduler to use commands 
* autonomousInit to start autonomous command, create comamnd use .start checks to see if not null if true it runs.
* autonomousPeriodic runs continuously when teleop is enabled 
* testPeriodic uses the live window (prob will never use it)
***

### **Subsystems** 
* Defined by motors, how it moves, and how it is controlled
* The general structure of a subsystem includes the motors used, a method that uses the motors, and a default command
* Setting something to a default command requires that says something like requires(Robot.subsystem)
* Setting something as a default command makes it so that the command is running as long as the subsystem exists and as long as another command is not being used
* Create command disable default command-> requires(Robot.subsystem) and set Timeout-> 
setTimeout(seconds) or how long it runs in seconds

***

**Commands**
* Initialize is called right before the first time the command is run
* Execute calls the command repeatedly until it is interrupted or is finished
* isFinished is run after the command is done and leads to the End method
* The End method returns false and stop running the command
* If the command becomes interrupted by another command it goes to the interrupted method and returns false and stops the command

***

**OI**
* OI is helpful to organize our user controls into one class
* Usually has Joysticks and its buttons
* Joystick buttons are separate objects
* They include the port number which signifies the button it is on
* To figure out a buttons port number go to the usb section in the driver station and press the buttons to see the button number
* The buttons are ordered first the top left slot and goes down 
* There are two joystick get methods
* There is the getY and X and the the getRawButton
* The getRawButton takes one int and that int value represent the button id

***

**Autonomous** 
* command groups has no method in it only a constructor, constructor  to require a subsystem and to sequence commands.

