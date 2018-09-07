# Java Basics!

If you need to learn Java or practice, go to [Codecademy](https://www.codecademy.com/learn/learn-java) to learn things. Because we are busy ~~watching YouTube videos, drinking boba, eating ramen, and looking up memes~~ coding the robot and other programming things.

<sub><sup>~~Also we're too lazy to actually teach.~~</sup></sub>

### **Primitive types in Java**

***

All variables must be declared with a type. While you can create your own types, Java comes with a few built in, called primitive types. Here's a list of a few of them:

| Type | Function | Example |
| --- | --- | --- |
| int | all whole real numbers | `8` `16` `254` `604` |
| double | all numbers with decimals  | `3.14159` `6.022` `15.0` |
| char | single character | `'b'` `'x'` `'l'` |
| boolean | true or false | `true` `false` |

***

### **Strings and println**

A String is a type of object that stores a bit of text.

```
String x = "HeLlO WoRlD.";
```

One can print a String using System.out.println() or System.out.print(). The difference between the two is that println makes a new line, while print just appends text to the end of the last line of text.

```
String x = "There are ";
String y = "to say ";

System.out.println(x);
System.out.println("many different ways ");
System.out.print(y);
System.out.print("many different things.");

/*Prints:
  There are
  many different ways to say many different things.*/
```

***

### **Casting types**
Some types can be converted into others. For example, a double can be converted to an int, and vice versa.

```
double x = 15.49;
x = (int)x;
```

Note that when casting int to double, it will cut off the decimal, rounding down. Ints can also be cast to doubles.

***

### **Creating Variables**
* `int n = 5;`
* (type) (name) = (value);
* The computer stores this as bits
* There are two parts in a variable -- declaration and assignment
* Declaration allocates memory space to a variable/assignment stores value into the memory

* global variables, or fields, are declared inside a class (because everything is declared inside a class) but outside of everything else. This way, it can be used across all methods because it is outside them and thus extends to all of them

***

### **Operators, Conditionals, and Loops**

Relational operators test if something is true or not.
Examples include:
* `==` (equals)
* `!=` (not equals)
* `>` (greater than)
* `<` (less than)
* `>=` (greater than or equal to)
* `<=` (i'm sure you can guess).

```
3==3; //returns true
3==4; //returns false
3!=4; //returns true
3<4; //returns true
3<3; //returns false
3<=3; //returns true
```

Then there are boolean operators, who compare booleans:
* && (and; returns true if both compared booleans are true)
* || (or; returns true if at least one compared boolean is true)
* ! (not; inverts a boolean - false becomes true, true becomes false)

If statements are statements that execute the code inside them if as a certain condition is true.
Else statements are added to if statements and execute if the if statement doesn't execute.
If-else statements are also added to if statements. They're basically if statements of the if statements.

```
boolean Audraaron=true;

if (false){
    System.out.println("YOU WILL NEVER SEE THIS CODE! MUAHAHAHA!"); 
    //In case you couldn't tell, because this is false this prints nothing.
}else if(2+2==5){
    System.out.println("This only executes if you live in an Orwellian dictatorship.");
    //Oceania forever!
}else if(Audraaron){
    System.out.println("I had to put Audraaron somewhere.");
}else{
    System.out.println("End of the line...");
    //This would execute if the above ifs all panned out false. Fortunately, Audraaron never dies.
}
```

While loops execute if a condition is true. The difference between them and if statements is that it keeps executing. Careful, as this could lead to infinite loops. A way to break out of infinite loops is to use a break statement.

```
break;
```

```
int x=0;

while(true){
    System.out.println(x*x);
    x++;
}
/*continually gives squares:
0
1
4
9
16
25
(etc)
Keep in mind this will break things. Code that goes on forever is, unsurprisingly, bad.*/
```

For loops run for a certain number of times determined by the for loop.

```
for (int i=0; i<3; i++){
    System.out.println("Repeat no. " + i);
}
/*Prints:
Repeat no. 0
Repeat no. 1
Repeat no. 2
*/

for (int i=1; i<=3; i++){
    System.out.println("Repeat #"+i);
}
/*Prints:
Repeat #1
Repeat #2
Repeat #3
*/
```

Do while loops are basically while loops that run their code at least once.

```
do{
    System.out.println("This wouldn't run in a while loop.");
}while(false);
//Runs once, even though the condition is false.
```

Example:

```
public class CreativeAndInformativeName{

    boolean Carodan = true;
    //Here is a global variable

    public static void main (String []args){
        boolean CarolynIsShipped = Carodan;
        //Note that CarolynIsShipped will be set to true, because we can set it to Carolyn. We can use
        //the global variable to affect the local variable.

        System.out.println("Carodan = " + Carodan);
        //This code would print Carodan = True because Carodan is a global variable.

        System.out.println("Aidalyn = " + Aidalyn);
        //This line would cause the program to not work because Aidalyn is not in the scope of the method,
        //given that Aidalyn is not a global variable.

        System.out.println("Carolyn is shipped = " + CarodanIsShipped);
        //CarolynIsShipped is in the scope of the method, given that it is in the method.
    }

    public void ships () {
        if(Carodan){
            boolean Aidalyn = false;
        }
    }
//Be sure to badger Aidan and Carolyn about the ship.
}
```



***

### **Class**
* Code goes under classes.
* By popular convention, classes are written with UpperCamelCase.
* 3 different uses:
  * make objects
  * run things
  * store stuff

**Names of these actions**
* Blueprint
* Application
* Library

***

### **Switch Statements**   
* If an int x variable equals 0 and it hits case 0, which has some code and no break, then it goes to case one, but the code still doesn't run anything in case 1 and so forth because it doesn't equal true. This however just wastes time and processing, so add break statements to make code better.
* This is true unless you add a statement in case 0 which reassigns the value of x to equal 1, then it runs case 1 and then it breaks (if there's a break statement in case 1).
* In auto code from Code2018 it runs something like, switch(goal), then case 0 is like if scale is on our side, then do scale, after we break.
* If case 1 is false then case two runs and does switch, our default just goes to baseline.
* Switches are easier to read and quicker to type than if/else statements, but they can't test inequalities like if/else statements can.
* You can only use ints and chars for the cases.

```
public class SwitchExample{

     public static void main (String[]args){
          int chooseAPath = 2;
          String whichWay;
          switch (chooseAPath) {
               //These scenarios test chooseAPath and see if the int is equal to the cases below.
               case 1: whichWay = "Drive robot across baseline.";
                    break;
               case 2: whichWay = "Drive robot to switch. Deliver a power cube.";
                    break;
               case 3: whichWay = "Drive robot to scale. Deliver a power cube.";
                    break;
               //These above cases don't have to be in order; they can be any number.
               //All switch statements require a default, in case none apply.
               default: whichWay = "Robot sits there during the auto period, doing nothing.";
                    break;
          }
          System.out.println(whichWay);
          //Prints out "Drive robot to switch. Deliver a power cube."
     }
}
```

***

### **Overloading**
* When you give two methods with the same name with different parameters. Basically breaks things. Don't do it. Please.

***

### **Enumerated Types**
* Enumerated types are basically custom primitive types, sort of like booleans with limited values. For example, position enumerated types in code 2018 have three values: left, center, and right (for the positions of the robot).
* To create an enumerated type,  header is the access type enum and name, for position enum- public enum position{ define } 
* compare variable to a enum constant. to check for different states without using other data types.