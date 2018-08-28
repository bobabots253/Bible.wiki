# FINDING THE PATH

[Here's a video.](https://www.youtube.com/watch?v=TrY-VwnVBec&feature=youtu.be)

I think it's better than the walls of text below. Note that the walls of text are also outdated; we went back to Vannaka's after they updated with better things.

### **Vannaka's path generator**
* Very obsolete, do not use
* Puts points and angles on graph, allowed for a visual presentation
* As well as peak velocity, and acceleration 
* generated CSV files, had to read off the files, passed the points in a loop to Talon SRX's and requires us to rely on Talon SRX's own PID loop
* found out that passing and forcing it ourselves, we got a bunch of can frame stale errors
* MORAL OF STORY: do **not** use 

*** 

### **Jaci, aka our lady and savior**
* No interface, no pre-generation of files before usage
* Library in code which defines way points and path is generated when robot code is initiated
* Good things are that there is no generated CSV and also does not rely on SRX PID loop
* Her trajectory follower uses its own PID loop to generate speed  number which is passed to speed controllers
* This makes it so that we don't need to rely on TalonSRX PID loop
* Extremely accurate
* Due to the fact that you are able to use gyro heading as a correction method
* Able to look at our Gyro values and encoder values
* One failure was that our auto path was not fast enough; this was because Eric didn't want the robot to tip and Joe didn't want to change it too much so the auto won't fail
* alternate is a visual version of this, which uses Jaci's code
**MORAL OF STORY: USE THIS BIH**

***

**Now some Technical stuff**
* Jaci's pathfinder runs off trajectory objects
* Creates an array of way points, and trajectory can config objects
* each way point has a value X, Y, and angle
* X and Y are in meters and angles are in degress
* Attempts to follow way points for the path
* The traj object holds the max speed, max acceleration, max jerk, and other things
**Some stuff in GoToTrajec**
* First we make to pairs of objects, trajecRight and trajecLeft, and followerRight and follower Left
* Then two boolean variables invert and isTimed
* We then make a TrajectoryContainer container parameter and a double timeout
* in there we refer to the container in the method with just container parameter and make a timeout 
* In object of trajec that we create we the trajec in the container
* We make a TankModifier and make a new Tank Modifier with trajec inside
* We convert the constant of the wheel base into feet
* We make two ternary statements that ask if invert is false set Left to Left and set Right to Right else we set it opposite
* In the initializing method we reset gyro to 0
* In execute we repeatedly do these couple things
* We calculate the robots position Find the desired heading, which is basically the angle we turn the robot, and If invert is true then we flip the angle by multiplying by -1
* We make a double turn and * it by angle differance
* The we change the drive by adding turn to Left and subtracting from right
* In is finished it checks if the left and right is done or if timed out is done, else we return the finished encoders
**GoToTrajecReverse**
* Some of this is opposite
* this.invert is set to the same this but there is a ! symbol before the assignment
* follower objects are set to the other side when invert is false and set to the same side when invert is true
* the drive is not multiplied by negative and is just positive
* We calculate the robots yaw with the negative
* In the auto command we make our sequential command and makwe with the go to trajec and if position is on the left then we invert it and flip the path
* If the scale is on our side then the add the sequential path 




