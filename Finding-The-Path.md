# FINDING THE PATH
###**Vannakas path generator**
* Very obsolete, do not use
* Puts points and angles on graph, allowed for a visual presentation
* As well as peak velocity, and acceleration 
* generated CSV files, had to read off the files, passed the points in a loop to Talon SRX's and requires us to rely on Talon SRX's own PID loop
* found out that passing and forcing it ourselves, we got a bunch of can frame stale errors
* MORAL OF STORY: do **not** use 

*** 

###**Jaci, aka our lady and savior**
* This is what Vannaka was based off of
* Eric thot
* HE WAS WRONG
* No interface, no pre-generation of files before usage
* Library in code which defines way points and path is generated when robot code is initiatied
* Good things are that there is no generated CSV and also does not rely on SRX PID loop
* Her trajectory follower uses its own PID loop to generate speed  number which is passed to speed controllers
* This makes it so that we don't need to rely on TalonSRX PID loop
* Extremely accurate
* Due to the fact that you are able to use gyro heading as a correction method
* Able to look at our Gyro values and encoder values
* One failure was that our auto path was not fast enough, this was because eric didn't want the robot to tip and joe didn't want to change it too much so the auto won't fail
* alternate is a visual version of this, which uses Jaci's code
**MORAL OF STORY: USE THIS BIH**
**Now some Technical stuff**
* Jaci's pathfinder runs off trajectory objects
* Creates an array of way points, and trajectory can config objects
* each way point has a value X, Y, and angle
* X and Y are in meters and angles are in degress
* Attempts to follow way points for the path
* The traj object holds the max speed, max acceleration, max jerk, and other things
* 






