# Java Basics!
### **Primitive types in Java**

***

* int is a data type that includes all whole real numbers
* doubles are all numbers with decimals
* char is one single letter stored between single quotes (apostrophes)
* boolean is either true or false value

***

### **Casting types**
* (type)(value) Ex: (int)(5.0)//This changes the double value and changes into 5

***

### **Creating Variables**
* int n = 5;
* (type) (name) = (value);
* The computer stores this as bits
* There are two parts in a variable
* The declaration and the assignment
* Declaration allocates memory space to a variable/assignment stores value into the memory
* Don't declare too many, takes up a lot of space that roborio cannot handle

* global variables, or fields, are declared inside a class (because everything is declared inside a class) but outside of everything else. This way, it can be used across all methods because it is outside them and thus extends to all of them

Example:


public class CreativeAndInformativeName{

    boolean Audraaron = true;
    //Here is a global variable

    public static void main (String []args){
        boolean AudreyIsShipped = Audraaron;
        //Note that AudreyIsShipped will be set to true, because we can set it to Audraaron. We can use
        //the global variable to affect the local variable.

        System.out.println("Audraaron = " + Audraaron);
        //This code would print Audraaron = True because Audraaron is a global variable.

        System.out.println("Audramir = " + Audramir);
        //This line would cause the program to not work because Audramir is not in the scope of the method,
        //given that Audramir is not a global variable.

        System.out.println("Audrey is shipped = " + AudreyIsShipped);
        //AudreyIsShipped is in the scope of the method, given that it is in the method.
    }

    public void ships () {
        if(Audraaron){
            boolean Audramir = false;
        }
    }
}



***

### **Class**
* 3 different uses
* make objects
* run things
* store stuff
**Names of these actions**
* Blueprint
* Application
* Library

***

### **Objects**
* Data structures that can have things and can 
* 

### **TIPS AND TRICKS**
* Hold ctrl and press / to comment the highlighted section, press again to uncomment it