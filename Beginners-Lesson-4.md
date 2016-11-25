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

Methods with Description:

* boolean add(Object obj): Adds obj to the invoking collection. Returns true if obj was added to the
collection. Returns false if obj is already a member of the collection, or if the
collection does not allow duplicates.
* boolean addAll(Collection c): Adds all the elements of c to the invoking collection. Returns true if the operation
succeeds (i.e., the elements were added). Otherwise, returns false.
* void clear( ): Removes all elements from the invoking collection.
* boolean contains(Object obj): Returns true if obj is an element of the invoking collection. Otherwise, returns
false.
* boolean containsAll(Collection c): Returns true if the invoking collection contains all elements of c. Otherwise,
returns false.
* boolean equals(Object obj): Returns true if the invoking collection and obj are equal. Otherwise, returns
false.
* int hashCode( ): Returns the hash code for the invoking collection.
* boolean isEmpty( ): Returns true if the invoking collection is empty. Otherwise, returns false.
* Iterator iterator( ): Returns an iterator for the invoking collection.
* boolean remove(Object obj): Removes one instance of obj from the invoking collection. Returns true if the
element was removed. Otherwise, returns false.
* boolean removeAll(Collection c): Removes all elements of c from the invoking collection. Returns true if the
collection changed (i.e., elements were removed). Otherwise, returns false.
* boolean retainAll(Collection c): Removes all elements from the invoking collection except those in c. Returns
true if the collection changed (i.e., elements were removed). Otherwise,
returns false.
* int size( ): Returns the number of elements held in the invoking collection.
* Object[ ] toArray( ): Returns an array that contains all the elements stored in the invoking
collection. The array elements are copies of the collection elements.
* Object[ ] toArray(Object array[ ]): Returns an array containing only those collection elements whose type
matches that of array

## The List Interface

The List interface extends Collection and declares the behavior of a collection that stores
a sequence of elements:
* Elements can be inserted or accessed by their position in the list, using a zerobased
index.
* A list may contain duplicate elements.
* In addition to the methods defined by Collection, List defines some of its own,
which are summarized in the following table.
* Several of the list methods will throw an UnsupportedOperationException if the
collection cannot be modified, and a ClassCastException is generated when one
object is incompatible with another.

Methods with Description:

* void add(int index, Object obj): Inserts obj into the invoking list at the index passed in the index. Any preexisting
elements at or beyond the point of insertion are shifted up. Thus,
no elements are overwritten.
* boolean addAll(int index, Collection c): Inserts all elements of c into the invoking list at the index passed in the
index. Any pre-existing elements at or beyond the point of insertion are
shifted up. Thus, no elements are overwritten. Returns true if the invoking
list changes and returns false otherwise.
* Object get(int index): Returns the object stored at the specified index within the invoking
collection.
* int indexOf(Object obj): Returns the index of the first instance of obj in the invoking list. If obj is
not an element of the list, -1 is returned.
* int lastIndexOf(Object obj): Returns the index of the last instance of obj in the invoking list. If obj is
not an element of the list, -1 is returned.
* ListIterator listIterator( ): Returns an iterator to the start of the invoking list.
* ListIterator listIterator(int index): Returns an iterator to the invoking list that begins at the specified index.
* Object remove(int index): Removes the element at position index from the invoking list and returns
the deleted element. The resulting list is compacted. That is, the indexes
of subsequent elements are decremented by one.
* Object set(int index, Object obj): Assigns obj to the location specified by index within the invoking list.
* List subList(int start, int end): Returns a list that includes elements from start to end.1 in the invoking
list. Elements in the returned list are also referenced by the invoking object.

## The Set Interface

A Set is a Collection that cannot contain duplicate elements. It models the mathematical
set abstraction.
The Set interface contains only methods inherited from Collection and adds the restriction
that duplicate elements are prohibited.
Set also adds a stronger contract on the behavior of the equals and hashCode operations,
allowing Set instances to be compared meaningfully even if their implementation types
differ.

Methods with Description:

* add( ): Adds an object to the collection.
* clear( ): Removes all objects from the collection.
* contains( ):
Returns true if a specified object is an element within the collection.
* isEmpty( ): Returns true if the collection has no elements.
* iterator( ): Returns an Iterator object for the collection, which may be used to retrieve an
object.
* remove( ): Removes a specified object from the collection.
* size( ): Returns the number of elements in the collection.

## The Map Interface

The Map interface maps unique keys to values. A key is an object that you use to retrieve
a value at a later date.
* Given a key and a value, you can store the value in a Map object. After the value
is stored, you can retrieve it by using its key.
* Several methods throw a NoSuchElementException when no items exist in the
invoking map.
* A ClassCastException is thrown when an object is incompatible with the elements
in a map.
* A NullPointerException is thrown if an attempt is made to use a null object and null
is not allowed in the map.
* An UnsupportedOperationException is thrown when an attempt is made to change
an unmodifiable map.

Methods with Description:

* void clear( ): Removes all key/value pairs from the invoking map.
* boolean containsKey(Object k): Returns true if the invoking map contains k as a key. Otherwise, returns false.
* boolean containsValue(Object v): Returns true if the map contains v as a value. Otherwise, returns false.
* Set entrySet( ): Returns a Set that contains the entries in the map. The set contains objects of
type Map.Entry. This method provides a set-view of the invoking map.
* boolean equals(Object obj): Returns true if obj is a Map and contains the same entries. Otherwise, returns
false.
* Object get(Object k): Returns the value associated with the key k.
* int hashCode( ): Returns the hash code for the invoking map.
* boolean isEmpty( ): Returns true if the invoking map is empty. Otherwise, returns false.
* Set keySet( ): Returns a Set that contains the keys in the invoking map. This method provides
a set-view of the keys in the invoking map.
* Object put(Object k, Object v): Puts an entry in the invoking map, overwriting any previous value associated
with the key. The key and value are k and v, respectively. Returns null if the
key did not already exist. Otherwise, the previous value linked to the key is
returned.
* void putAll(Map m): Puts all the entries from m into this map.
* Object remove(Object k): Removes the entry whose key equals k.
* int size( ): Returns the number of key/value pairs in the map.
* Collection values( ): Returns a collection containing the values in the map. This method provides a
collection-view of the values in the map.

## Java - equals and hashCode methods

### Introduction

The Java super class java.lang.Object has two very important methods defined in it. They are:

* public boolean equals(Object obj)
* public int hashCode()

These methods prove very important when user classes are confronted with other Java classes, when objects of such classes are added to collections etc.

### equals method

This particular method is used to make equal comparison between two objects. There are two types of comparisons in Java. One is using “==” operator and another is “equals()”. More specifically the “.equals()” refers to equivalence relations. So in broad sense you say that two objects are equivalent they satisfy the “equals()” condition.

equals() is used in most collections to determine if a collection contains a given element.

The equals() method is also used when removing elements. 

### hashCode method

The hashCode method of objects is used when you put/get them into/from a HashTable, HashMap or HashSet.

When inserting an object into a hash you use a key. The hash code of this key is calculated, and used to determine where to store the object internally. When you need to lookup an object in a hash you also use a key. The hash code of this key is calculated and used to determine where to search for the object.

The hash code only points to a certain "area" (or list, bucket etc) internally. Since different key objects could potentially have the same hash code, the hash code itself is no guarantee that the right key is found. The hash then iterates this area (all keys with the same hash code) and uses the key's equals() method to find the right key. Once the right key is found, the object stored for that key is returned.

So, as you can see, a combination of the hashCode() and equals() methods are used when storing and when looking up objects in a hash map/set.

Here are two rules that are good to know about implementing the hashCode() method in your own classes, if the hashtables in the Java Collections API are to work correctly:

* If object1 and object2 are equal according to their equals() method, they must also have the same hash code.
* If object1 and object2 have the same hash code, they do NOT have to be equal too (ideally they should be).

In shorter words:

* If equal, then same hash codes too.
* Same hash codes **no guarantee of being equal**.

## Code Assignment

Open project redischool-app.

