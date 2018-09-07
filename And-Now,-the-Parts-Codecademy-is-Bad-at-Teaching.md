### **Methods**

Methods are where most code goes in, and serve as chunks that solve a problem. So far the only method you've been using is probably:
```
public static void main (String[]args)
```
This is the main method, and the basic program goes here.

The basic template of a method goes like so:
```
public static void <nameOfMethod> (<parameters>)
```
The public part means the method can be identified and used by every other piece of code. Sometimes you don't want that, so one should use private or protected. At the moment, you don't need to worry about that, so ignore that.

Static means one can call a method without making an object. This can also be applied to variables. Really, you just need to know that anything that falls outside of a method and methods themselves are best added static to. Aidan's never written a method without static in it, and he's done most of the code, so you probably don't need to too.

Void refers to what the method returns. Change this to say what the method returns. For example, you can replace this with float, or int, or char, or whatever. Void just means the method returns nothing.

Parameters refer to what variables are passed into the method. This way, methods can use variables from outside its scope.