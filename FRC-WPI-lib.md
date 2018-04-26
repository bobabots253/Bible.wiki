**Subsystems** 
* Defined by motors, how it moves, and how it is controlled
* The general structure of a subsystem includes the motors used, a method that uses the motors, and a default command
* Setting something to a default command requires that says something like requires(Robot.subsystem)
* Setting something as a default command makes it so that the command is running as long as the subsystem exists and as long as another command is not being used
* Create command disable default command-> requires(Robot.subsystem) and set Timeout-> setTimeout(seconds) or how long it runs in seconds
