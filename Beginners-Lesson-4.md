# Java – Collections Framework

A collections framework is a unified architecture for representing and manipulating
collections. All collections frameworks contain the following:
* Interfaces: These are abstract data types that represent collections. Interfaces
allow collections to be manipulated independently of the details of their
representation. In object-oriented languages, interfaces generally form a
hierarchy.
* Implementations, i.e., Classes: These are the concrete implementations of the
collection interfaces. In essence, they are reusable data structures.
* Algorithms: These are the methods that perform useful computations, such as
searching and sorting, on objects that implement collection interfaces. The
algorithms are said to be polymorphic: that is, the same method can be used on
many different implementations of the appropriate collection interface.

In addition to collections, the framework defines several map interfaces and classes. Maps
store key/value pairs. Although maps are not collections in the proper use of the term, but
they are fully integrated with collections.

## The Collection Interfaces

The collections framework defines several interfaces. This section provides an overview of
each interface:

1. The Collection Interface: This enables you to work with groups of objects; it is at the top of the collections
hierarchy.
1. The List Interface: This extends Collection and an instance of List stores an ordered collection of
elements.
1. The Set: This extends Collection to handle sets, which must contain unique elements.
1. The SortedSet: This extends Set to handle sorted sets.
1. The Map: This maps unique keys to values.
1. The Map.Entry: This describes an element (a key/value pair) in a map. This is an inner class of
Map.
1. The SortedMap: This extends Map so that the keys are maintained in an ascending order.
1. The Enumeration: This is legacy interface defines the methods by which you can enumerate
(obtain one at a time) the elements in a collection of objects. This legacy
interface has been superceded by Iterator.

## The Collection Interface

The Collection interface is the foundation upon which the collections framework is built. It
declares the core methods that all collections will have. These methods are summarized
in the following table.
Because all collections implement Collection, familiarity with its methods is necessary for
a clear understanding of the framework. Several of these methods can throw
an **UnsupportedOperationException**.

