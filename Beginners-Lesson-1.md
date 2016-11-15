# Introduction
This page describe some java basics:
* Syntax
* Modifiers
* Basic Datatypes
* Objects & Classes 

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
* Copy the url to clipboard: https://github.com/beredischool/redischool-app.git
![Clone step 1](https://raw.githubusercontent.com/beredischool/materials/master/images/clone_step1.png)
* Open idea and go to VCS-> Checkout from version control -> Git 
![Clone step 2](https://raw.githubusercontent.com/beredischool/materials/master/images/clone_step2.png)
* In the open text box paste the url in Git Repository URL text box and click clone
![Clone step 3](https://raw.githubusercontent.com/beredischool/materials/master/images/clone_step3.png) 

2. Open Main.java class which is located in folder src/main/java/org/redischool/app
3. Declare a variable of type String called myName inside main method: `String myName = "Aurel";`
4. Print on the console text "Hello REDI School from _your name_". Be aware, you have to concatenate the text **Hello REDI School from** with the text from variable **myName**: `"Hello REDI School from " +  myName`. To print on the console you have to use method `System.out.println`
5. Right click on Main class and click Run
6. You should see on the console the next test **"Hello REDI School from _your name_"**

# Java Modifiers
Like other languages, it is possible to modify classes, methods, etc., by using modifiers.
There are two categories of modifiers:
* Access Modifiers: default, public, protected, private
* Non-access Modifiers: static, final, abstract

## Access modifiers
* Default - The default Java access modifier is declared by not writing any access modifier at all. The default access modifier means that code inside the class itself as well as code inside classes in the same package as this class, can access the class, field, constructor or method which the default access modifier is assigned to
* Private - If a method or variable is marked as `private` (has the private access modifier assigned to it), then only code inside the same class can access the variable, or call the method. Code inside subclasses cannot access the variable or method, nor can code from any external class. Example of private modifier:
```
public class Student {
    private String name;
}
```
* Protected - The `protected` access modifier provides the same access as the default access modifier, with the addition that subclasses can access protected methods and member variables (fields) of the superclass. This is true even if the subclass is not located in the same package as the superclass. Example of protected modifier:
```
public class Person {
    protected String name;
}

public class Student extends Person {
    private String getName() {
        return this.name;
    }
}
```
* Public - The Java access modifier public means that all code can access the class, field, constructor or method, regardless of where the accessing code is located. The accessing code can be in a different class and different package. Example of public modifier:
```
public class Clock {
    public long time = 0;
}

public class ClockReader {
    Clock clock = new Clock();

    public long readClock{
        return clock.time;
    }
}
```
## Non-access Modifiers
We will explain for now only the final modifier. The others will come later.

A variable which is declared final is becoming a constant, this means that you cannot assign an other value to it.

Example of final modifier usage: `final String myName = "Joshua"; `

## Java Modifiers Assignment

* In Idea right click on org.redischool.app and select _New -> Package_
![Create new package](https://raw.githubusercontent.com/beredischool/materials/master/images/create-new-package.png)
* In text box write **model** and click **Ok**
* Right click on org.redischool.app.model and select _New -> Java Class_
![Create new class](https://raw.githubusercontent.com/beredischool/materials/master/images/create-new-class.png)
* In text box write **Person** and click **Ok**
* Open Person class and create one variable of type String called **name** and a variable of type int called **birthYear**, both with modifier private:
```
private String name;
private int birthYear;
```
* In person class declare also next methods: **getName**, **setName** and **setBirthYear** with modifier `public` and **getBirthYear** with modifier `protected`: 
```
    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    protected int getBirthYear() {
        return birthYear;
    }

    public void setBirthYear(int birthYear) {
        this.birthYear = birthYear;
    }
```
* Right click on org.redischool.app.model and select _New -> Java Class_
* In text box write **Student** and click **Ok**
* Open Student class and add `extends Person` (_extends_ keyword is used for inheritance) between class name and {, like in the below example:
```
public class Student extends Person {
}
```
* In the Student class create a method called **getAge** with modifier public and return type int, which will return the student age (do not forget to import Calendar class: `import java.util.Calendar;`):
```
public int getAge() {
    return Calendar.getInstance().get(Calendar.YEAR) - getBirthYear();
}
```
* Open Main class located in package _org.redischool.app_ and in the main method create an object of type Student (if you type first 2 letters of the class name and then press Ctrl + Space idea will autocomplete the object type for you):
```
Student student = new Student();
```
* Set the name and and the year of birth for your student using setName and setBirthYear methods declared in the base class called Person
* Print the name and and the age of the student in the console:
`System.out.println(student.getName() + " is " + student.getAge() + " years old!");`
* Right click on Main class and click Run

# Basic Datatypes

Variables are nothing but reserved memory locations to store values. This means that when you create a variable you reserve some space in the memory.
Based on the data type of a variable, the operating system allocates memory and decides
what can be stored in the reserved memory. Therefore, by assigning different datatypes
to variables, you can store integers, decimals, or characters in these variables.
There are two data types available in Java:
* Primitive Datatypes
* Reference/Object Datatypes

## Primitive Datatypes

byte:
* Byte data type is an 8-bit signed two's complement integer
* Minimum value is -128 (-2^7)
* Maximum value is 127 (inclusive)(2^7 -1)
* Default value is 0
* Byte datatype is used to save space in large arrays, mainly in place of integers,
since a byte is four times smaller than an integer
* Example: byte a = 100 , byte b = -50

short:
* Short datatype is a 16-bit signed two's complement integer
* Minimum value is -32,768 (-2^15)
* Maximum value is 32,767 (inclusive) (2^15 -1)
* Short datatype can also be used to save memory as byte data type. A short is 2
times smaller than an integer
* Default value is 0
* Example: short s = 10000, short r = -20000

int:
* Int datatype is a 32-bit signed two's complement integer
* Minimum value is - 2,147,483,648 (-2^31)
* Maximum value is 2,147,483,647(inclusive) (2^31 -1)
* Integer is generally used as the default data type for integral values unless there
is a concern about memory.
* The default value is 0
* Example: int a = 100000, int b = -200000

long:
* Long datatype is a 64-bit signed two's complement integer
* Minimum value is -9,223,372,036,854,775,808 (-2^63)
* Maximum value is 9,223,372,036,854,775,807 (inclusive) (2^63 -1)
* This type is used when a wider range than int is needed
* Default value is 0L
* Example: long a = 100000L, long b = -200000L

float:
* Float datatype is a single-precision 32-bit IEEE 754 floating point
* Float is mainly used to save memory in large arrays of floating point numbers
* Default value is 0.0f
* Float datatype is never used for precise values such as currency
* Example: float f1 = 234.5f

double:
* double datatype is a double-precision floating point (2 digits after comma)
* This datatype is generally used as the default data type for decimal values,
generally the default choice
* Double datatype should never be used for precise values such as currency
* Default value is 0.0d
* Example: double d1 = 123.4

boolean:
* boolean datatype represents one bit of information
* There are only two possible values: true and false
* This datatype is used for simple flags that track true/false conditions
* Default value is false
* Example: boolean one = true

char:
* char datatype is a single 16-bit Unicode character
* Minimum value is '\u0000' (or 0)
* Maximum value is '\uffff' (or 65,535 inclusive)
* Char datatype is used to store any character
* Example: char letterA ='A'

## Reference Datatypes

* Reference variables are created using defined constructors of the classes. They are
used to access objects. These variables are declared to be of a specific type that
cannot be changed. For example, Employee, Puppy, etc.
* Class objects and various type of array variables come under reference datatype.
* Default value of any reference variable is null.
* A reference variable can be used to refer any object of the declared type or any
compatible type.
* Example: Student student = new Student();

# Objects & Classes

Java is an Object-Oriented Language. As a language that has the Object-Oriented feature,
Java supports the following fundamental concepts:
* Polymorphism
* Inheritance
* Encapsulation
* Abstraction
* Classes
* Objects
* Instance

* Object - Objects have states and behaviors. Example: A dog has states - color,
name, breed as well as behaviors – wagging the tail, barking, eating. An object is
an instance of a class.
* Class - A class can be defined as a template/blueprint that describes the
behavior/state that the object of its type support.

Because classes and objects where already covered in this chapter we will have a look into constructors.

## Constructors

When discussing about classes, one of the most important sub topic would be constructors.
Every class has a constructor. If we do not explicitly write a constructor for a class, the
Java compiler builds a default constructor for that class.

Each time a new object is created, at least one constructor will be invoked. _The main rule_
_of constructors is that they should have the same name as the class_. A class can have
more than one constructor.

Following is an example of a constructor:
```
public class Person {

    private String name;

    private int birthYear;

    public Person(String name, int birthYear) {
        this.name = name;
        this.birthYear = birthYear;
    }
.................
}
```

## Java Objects & Classes Assignment

* Open Student class
* Create 2 constructors, the default one and a constructor which receive as input argument the name and the age:
```
    public Student() {

    }

    public Student(String name, int birthYear) {
        // You have to figure out what you have to write here
    }
```
* Open Main class and modify the student instance to use the constructor which receive as input argument name and birthYear and remove the setters invocation and your program still should run as before

