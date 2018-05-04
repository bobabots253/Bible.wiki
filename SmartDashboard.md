### **SmartDashboard**
* Useful to display sensor data
* usually displays data as textbox, primary data type: strings, number, boolean, each have individual calls method putNumber, putBoolean, putString
* Formatting: numbers->progress bars and number lines, boolean->boolean box(green true, red false) eric says good thing is very visible to driver, String->none(no need for it) just put it as string
* buttons, use putData method to add commands, these as sendable types, when you add a command on SmartDashbord with putData it appears a button(press once it start(held) press again it stops(release))

***

### **Sendable Choosers**
* can be set to the  SmartDashboard using putData, Radio buttons
* You have to put a generic type when creating a sendable chooser, it has to be an object
* You also have to use a wrapper class, essentially a wrapper class is an object version of primitive types,
stores data the same way as primitive types
* Generic type determines what object the chooser will support
* Apparently all objects can have an access type
* Syntax of a sendable chooser: SendableChooser<generic type> name = new SendableChooser<same generic type>();
*


