# Introduction
This page describe some java basics:
* Syntax
* Modifiers
* Variables
* Keywords

# Java Basic Syntax
When we consider a Java program, it can be defined as a collection of objects that
communicate via invoking each other's methods. Let us now briefly look into what do class,
object, methods, and instance variables mean.
* **Object** - Objects have states and behaviors. Example: A dog has states - color,
name, breed as well as behavior such as wagging their tail, barking, eating. An
object is an instance of a class.
* **Class** - A class can be defined as a template/blueprint that describes the
behavior/state that the object of its type supports.
* **Methods** - A method is basically a behavior. A class can contain many methods.
It is in methods where the logics are written, data is manipulated and all the
actions are executed.
* **Instance Variables** - Each object has its unique set of instance variables. An
object's state is created by the values assigned to these instance variables.

**First Java Program:**
Below you can find a simple code that will print the words **_Hello REDI School!_**:
```
package org.redischool.app;

public class Main {

    public static void main(String[] args) {
        System.out.println("Hello REDI School!");
    }
}
```
About Java programs, it is very important to keep in mind the following points:
* Case Sensitivity - Java is case sensitive, which means
identifier Helloand hello would have different meaning in Java.
* Class Names - For all class names the first letter should be in Upper Case.
If several words are used to form a name of the class, each inner word's first letter
should be in Upper Case.
**Example**: class MyFirstJavaClass
* Method Names - All method names should start with a Lower Case letter and the first word should be a verb.
If several words are used to form the name of the method, then each inner word's
first letter should be in Upper Case.
**Example**: public void startProcess()
* Program File Name - Name of the program file should exactly match the class
name.
When saving the file, you should save it using the class name (Remember Java is
case sensitive) and append '.java' to the end of the name (if the file name and the
class name do not match, your program will not compile).
**Example**: Assume 'MyFirstJavaProgram' is the class name. Then the file should
be saved as 'MyFirstJavaProgram.java'
* public static void main(String args[]) - Java program processing starts from
the main() method which is a mandatory part of every Java program.

## Basic Syntax Assignment
1. Open redischool-app with Idea (if you don't have it on you PC you can clone it from here: [redischool-app](https://github.com/beredischool/redischool-app))
2. Open Main.java class which is located in folder src/main/java/org/redischool/app
3. Declare a variable of type String called myName inside main method: `String myName = "Aurel";`
4. Print on the console text "Hello REDI School from _your name_". Be aware, you have to concatenate the text **Hello REDI School from** with the text from variable **myName**: `"Hello REDI School from " +  myName`. To print on the console you have to use method `System.out.println`
5. Right click on Main class and click Run
6. You should see on the console the next test **"Hello REDI School from _your name_"**

# Java Modifiers

