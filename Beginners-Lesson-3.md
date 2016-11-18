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

# Java – Generics

It would be nice if we could write a single sort method that could sort the elements in an
Integer array, a String array, or an array of any type that supports ordering.

Java Generic methods and generic classes enable programmers to specify, with a single
method declaration, a set of related methods, or with a single class declaration, a set of
related types, respectively.
Generics also provide compile-time type safety that allows programmers to catch invalid
types at compile time.

Using Java Generic concept, we might write a generic method for sorting an array of
objects, then invoke the generic method with Integer arrays, Double arrays, String arrays
and so on, to sort the array elements.

## Generic Methods

You can write a single generic method declaration that can be called with arguments of
different types. Based on the types of the arguments passed to the generic method, the
compiler handles each method call appropriately. Following are the rules to define Generic
Methods:
* All generic method declarations have a type parameter section delimited by angle
brackets (< and >) that precedes the method's return type ( < E > in the next
example).
* Each type parameter section contains one or more type parameters separated by
commas. A type parameter, also known as a type variable, is an identifier that
specifies a generic type name.
* The type parameters can be used to declare the return type and act as placeholders
for the types of the arguments passed to the generic method, which are known as
actual type arguments.
* A generic method's body is declared like that of any other method. Note that type
parameters can represent only reference types, not primitive types (like int, double
and char).

**Example**

Following example illustrates how we can print an array of different type using a single
Generic method:

```
public class GenericMethodTest
{
 // generic method printArray
 public static < E > void printArray( E[] inputArray )
 {
 // Display array elements
 for ( E element : inputArray ){
 System.out.printf( "%s ", element );
 }
 System.out.println();
 }
 public static void main( String args[] )
 {
 // Create arrays of Integer, Double and Character
 Integer[] intArray = { 1, 2, 3, 4, 5 };
 Double[] doubleArray = { 1.1, 2.2, 3.3, 4.4 };
 Character[] charArray = { 'H', 'E', 'L', 'L', 'O' };
 System.out.println( "Array integerArray contains:" );
 printArray( intArray ); // pass an Integer array
 System.out.println( "\nArray doubleArray contains:" );
 printArray( doubleArray ); // pass a Double array
 System.out.println( "\nArray characterArray contains:" );
 printArray( charArray ); // pass a Character array
 }
}
```

## Generic Classes

A generic class declaration looks like a non-generic class declaration, except that the class
name is followed by a type parameter section.
As with generic methods, the type parameter section of a generic class can have one or
more type parameters separated by commas. These classes are known as parameterized
classes or parameterized types because they accept one or more parameters.

**Example**

Following example illustrates how we can define a generic class:

```
public class Box<T> {
 private T t;
 public void add(T t) {
 this.t = t;
 }
 public T get() {
 return t;
 }
 public static void main(String[] args) {
 Box<Integer> integerBox = new Box<Integer>();
 Box<String> stringBox = new Box<String>();

 integerBox.add(new Integer(10));
 stringBox.add(new String("Hello World"));
 System.out.printf("Integer Value :%d\n\n", integerBox.get());
 System.out.printf("String Value :%s\n", stringBox.get());
 }
}
```

# Code Assignment

Open project redischool-app.

* In package service create a generic interface called ```StatsCalculatorIntf<T extends Person>``` which will have method calculateAverageAge which will receive as input argument a list of type T
* The abstract class StatsCalculator should implement StatsCalculatorIntf and implement the method calculateAverageAge here.
* The 2 concrete implementations of this class should only inherit StatsCalculator and specify the concrete type for T. Eg.: ```TeachersStatsCalculator extends StatsCalculator<Teacher>``` 
