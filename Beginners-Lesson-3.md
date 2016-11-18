# Java – Interfaces
An interface is a reference type in Java. It is similar to class. It is a collection of abstract
methods. A class implements an interface, thereby inheriting the abstract methods of the
interface.
Along with abstract methods, an interface may also contain constants, default methods,
static methods, and nested types. Method bodies exist only for default methods and static
methods.
Writing an interface is similar to writing a class. But a class describes the attributes and
behaviors of an object. And an interface contains behaviors that a class implements.
Unless the class that implements the interface is abstract, all the methods of the interface
need to be defined in the class.
An interface is similar to a class in the following ways:
* An interface can contain any number of methods.
* An interface is written in a file with a .java extension, with the name of the
interface matching the name of the file.
* The byte code of an interface appears in a .class file.
* Interfaces appear in packages, and their corresponding bytecode file must be in a
directory structure that matches the package name.
However, an interface is different from a class in several ways, including:
* You cannot instantiate an interface.
* An interface does not contain any constructors.
* All of the methods in an interface are abstract.
* An interface cannot contain instance fields. The only fields that can appear in an
interface must be declared both static and final.
* An interface is not extended by a class; it is implemented by a class.
* An interface can extend multiple interfaces.

The `interface` keyword is used to declare an interface. Here is a simple example to declare
an interface.

**Example**

Following is an example of an interface:

```
/* File name : Animal.java */
interface Animal {
   void eat();
   void travel();
}
```

A class uses the implements keyword to implement an interface. The implements
keyword appears in the class declaration following the extends portion of the declaration.

```
/* File name : MammalInt.java */
public class MammalInt implements Animal{
 public void eat(){
     System.out.println("Mammal eats");
 }
 public void travel(){
     System.out.println("Mammal travels");
 }
 public int noOfLegs(){
     return 0;
 }
}
```

When overriding methods defined in interfaces, there are several rules to be followed:

* The signature of the interface method and the same return type or subtype should
be maintained when overriding the methods.
* An implementation class itself can be abstract and if so, interface methods need
no implementation.

When implementation interfaces, there are several rules:

* A class can implement more than one interface at a time.
* A class can extend only one class, but implement many interfaces.
* An interface can extend multiple interfaces.

# Java – Packages 

Packages are used in Java in order to prevent naming conflicts, to control access, to make
searching/locating and usage of classes, interfaces, enumerations and annotations easier,
etc.

A Package can be defined as a grouping of related types (classes, interfaces,
enumerations and annotations ) providing access protection and namespace management.

Some of the existing packages in Java are:
* java.lang - bundles the fundamental classes
* java.io - classes for input, output functions are bundled in this package

Programmers can define their own packages to bundle group of classes/interfaces, etc. It
is a good practice to group related classes implemented by you so that a programmer can
easily determine that the classes, interfaces, enumerations, and annotations are related.

Since the package creates a new namespace there won't be any name conflicts with names
in other packages. Using packages, it is easier to provide access control and it is also
easier to locate the related classes.

# Java – Collections Framework

Prior to Java 2, Java provided ad hoc classes such as Dictionary, Vector, Stack,
and Properties to store and manipulate groups of objects. Although these classes were
quite useful, they lacked a central, unifying theme. Thus, the way that you used Vector
was different from the way that you used Properties.

The collections framework was designed to meet several goals, such as:

* The framework had to be high-performance. The implementations for the
fundamental collections (dynamic arrays, linked lists, trees, and hashtables) were
to be highly efficient.
* The framework had to allow different types of collections to work in a similar
manner and with a high degree of interoperability.
* The framework had to extend and/or adapt a collection easily.
