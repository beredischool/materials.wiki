# Introduction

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

In this class we will discuss about polymorphism, inheritance and abstraction.

## Inheritance

Inheritance can be defined as the process where one class acquires the properties
(methods and fields) of another. With the use of inheritance the information is made
manageable in a hierarchical order.
The class which inherits the properties of other is known as subclass (derived class, child
class) and the class whose properties are inherited is known as superclass (base class,
parent class).

### extends Keyword

extends is the keyword used to inherit the properties of a class. Following is the syntax
of extends keyword.

### The super keyword

The super keyword is similar to this keyword. Following are the scenarios where the
super keyword is used.
* It is used to differentiate the members of superclass from the members of
subclass, if they have same names.
* It is used to invoke the superclass constructor from subclass.

If a class is inheriting the properties of another class. And if the members of the superclass
have the names same as the sub class, to differentiate these variables we use super
keyword as shown below.

```
super.variable
super.method();
```
## Polymorphism

Polymorphism is the ability of an object to take on many forms. The most common use of
polymorphism in OOP occurs when a parent class reference is used to refer to a child class
object.
Any Java object that can pass more than one IS-A test is considered to be polymorphic.
In Java, all Java objects are polymorphic since any object will pass the IS-A test for their
own type and for the class Object.
It is important to know that the only possible way to access an object is through a
reference variable. A reference variable can be of only one type. Once declared, the type
of a reference variable cannot be changed.
The reference variable can be reassigned to other objects provided that it is not declared
final. The type of the reference variable would determine the methods that it can invoke
on the object.
A reference variable can refer to any object of its declared type or any subtype of its
declared type. A reference variable can be declared as a class or interface type.

```
public interface Vegetarian{}
public class Animal{}
public class Deer extends Animal implements Vegetarian{}
```

Now, the Deer class is considered to be polymorphic since this has multiple inheritance.
Following are true for the above examples:
* A Deer IS-A Animal
* A Deer IS-A Vegetarian
* A Deer IS-A Deer
* A Deer IS-A Object

When we apply the reference variable facts to a Deer object reference, the following
declarations are legal:

```
Deer d = new Deer();
Animal a = d;
Vegetarian v = d;
Object o = d;
```
### Virtual Methods

In this section, I will show you how the behavior of overridden methods in Java allows you
to take advantage of polymorphism when designing your classes.
We already have discussed method overriding, where a child class can override a method
in its parent. An overridden method is essentially hidden in the parent class, and is not
invoked unless the child class uses the super keyword within the overriding method.

```
public class Employee
{
 private String name;
 private String address;
 private int number;
 public Employee(String name, String address, int number)
 {
 System.out.println("Constructing an Employee");
 this.name = name;
 this.address = address;
 this.number = number;
 }
 public void mailCheck()
 {
 System.out.println("Mailing a check to " + this.name
 + " " + this.address);
 }
 public String toString()
 {
 return name + " " + address + " " + number;
 }
 public String getName()
 {
 return name;
 }
 public String getAddress()
 {
 return address;
 }
public void setAddress(String newAddress)
 {
 address = newAddress;
 }
 public int getNumber()
 {
 return number;
 }
}
```

Now suppose we extend Employee class as follows:

```
/* File name : Salary.java */
public class Salary extends Employee
{
 private double salary; //Annual salary
 public Salary(String name, String address, int number, double
 salary)
 {
 super(name, address, number);
 setSalary(salary);
 }
 public void mailCheck()
 {
 System.out.println("Within mailCheck of Salary class ");
 System.out.println("Mailing check to " + getName()
 + " with salary " + salary);
 }
 public double getSalary()
 {
 return salary;
 }
 public void setSalary(double newSalary)
 {
 if(newSalary >= 0.0)
 {
 salary = newSalary;
}
 }
 public double computePay()
 {
 System.out.println("Computing salary pay for " + getName());
 return salary/52;
 }
}
```

Now, you study the following program carefully and try to determine its output:

```
public class VirtualDemo
{
 public static void main(String [] args)
 {
 Salary s = new Salary("Mohd Mohtashim", "Ambehta, UP", 3, 3600.00);
 Employee e = new Salary("John Adams", "Boston, MA", 2, 2400.00);
 System.out.println("Call mailCheck using Salary reference --");
 s.mailCheck();
 System.out.println("\n Call mailCheck using Employee reference--");
 e.mailCheck();
 }
}
```

This will produce the following result:

```
Constructing an Employee
Constructing an Employee
Call mailCheck using Salary reference --
Within mailCheck of Salary class
ailing check to Mohd Mohtashim with salary 3600.0
Call mailCheck using Employee reference--
Within mailCheck of Salary class
ailing check to John Adams with salary 2400.0
```

Here, we instantiate two Salary objects. One using a Salary reference s, and the other
using an Employee reference e.
While invoking s.mailCheck(), the compiler sees mailCheck() in the Salary class at compile
time, and the JVM invokes mailCheck() in the Salary class at run time. Invoking mailCheck() on e is quite different because e is an Employee reference. When the compiler
sees e.mailCheck(), the compiler sees the mailCheck() method in the Employee class.
Here, at compile time, the compiler used mailCheck() in Employee to validate this
statement. At run time, however, the JVM invokes mailCheck() in the Salary class.
This behavior is referred to as virtual method invocation, and the methods are referred to
as virtual methods. All methods in Java behave in this manner, whereby an overridden
method is invoked at run time, no matter what data type the reference is that was used
in the source code at compile time.

## Abstraction 

As per dictionary, abstraction is the quality of dealing with ideas rather than events. For
example, when you consider the case of e-mail, complex details such as what happens as
soon as you send an e-mail, the protocol your e-mail server uses are hidden from the
user. Therefore, to send an e-mail you just need to type the content, mention the address
of the receiver, and click send.
Likewise in Object-oriented programming, abstraction is a process of hiding the
implementation details from the user, only the functionality will be provided to the user.
In other words, the user will have the information on what the object does instead of how
it does it.
In Java, abstraction is achieved using Abstract classes and interfaces.

A class which contains the abstract keyword in its declaration is known as abstract class.

* Abstract classes may or may not contain abstract methods, i.e., methods without
body ( public void get(); )
* But, if a class has at least one abstract method, then the class must be declared
abstract.
* If a class is declared abstract, it cannot be instantiated.
* To use an abstract class, you have to inherit it from another class, provide
implementations to the abstract methods in it.
* If you inherit an abstract class, you have to provide implementations to all the
abstract methods in it.

This section provides you an example of the abstract class. To create an abstract class,
just use the abstract keyword before the class keyword, in the class declaration.

```
public abstract class Employee
{
 private String name;
 private String address;
 private int number;
 public abstract double computePay();
}
```
## Java Objects & Classes Assignment 2

Open project redischool-app.

* In package model create a class called Teacher which extends the Person class
* Create a package called service
* In this package create an abstract class called StatsCalculator which will have one abstract method calculateAverageAge which will receive as input argument a list of type person
* Create 2 concrete implementations of this class: one called TeachersStatsCalculator and one called StudentsStatsCalculator.