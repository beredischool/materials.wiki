# Getting Started

### Checkout user-service project

1. Go to [https://github.com/beredischool/user-service](https://github.com/beredischool/user-service)
2. On the top right click on "Fork" button like in the picture:
![Fork user-service](https://raw.githubusercontent.com/beredischool/materials/master/images/fork-user-service.PNG)
3. Open idea and click on VCS -> Checkout from version control -> GitHub:
![Access GitHub](https://raw.githubusercontent.com/beredischool/materials/master/images/clone-from-github1.png)
4. From the list of your project select user-service project and click Clone:
![Clone project](https://raw.githubusercontent.com/beredischool/materials/master/images/clone-from-github2.png)
5. From alert window click on Yes button
6. In the next window check "Use gradle wrapper task configuration" and click Ok:
![Import project](https://raw.githubusercontent.com/beredischool/materials/master/images/import-project.PNG)

### Project structure

This project contains 4 packages, each of them having a name that says what should be inside:
- org.redischool.user.config - will contains only configuration classes
- org.redischool.user.model - will contain only the domain model classes
- org.redischool.user.resources - will containe only http rest resources
- org.redischool.user.rest - will contain only rest configurations (JAX-RS jersey2 related configurations)
- org.redischool.user.services - will contain only the services

### Create domain models

We have to create the user domain models.
We should have 3 models with their fields:
* User
* Role
* Address

A user can have multiple roles and addresses.
Roles and addresses of an user must be unique.
In order to proper define the members of an user which contains the roles and addresses we have to choose the right collection type for it.
In java we have next collections interfaces:
* java.util.Collection - this enables you to work with groups of objects; it is at the top of the collections
hierarchy
* java.util.List - this extends Collection and an instance of List stores an ordered collection of
elements
* java.util.Set - this extends Collection to handle sets, which must contain unique elements
* java.util.SortedSet - this extends Set to handle sorted sets
* java.util.Map - this maps unique keys to values
* java.util.SortedMap - this extends Map so that the keys are maintained in an ascending order

Also we have to override equals and hashCode methods from base java class java.lan.Object.
You have to identify the field that will be used in hashCode and equals methods.

Obs: All models should be immutable POJO's and they should be instantiated using _Builder pattern_. For that we will use project lombok, in order to write less code. Important is to understand the concept and not to write thousand lines of code. 

### Create a services which handle CRUD (create, read, update, delete)

Create service classes which handle CRUD operations for each model:
* UserService - save, update, delete, find by id, find by email, find by user name, find all
* RoleService - find by id, find by name and find all
* AddressService - save, update, delete, find by id, find by user id, find by city, find by country, find by street name

For each method we should have a test class which test all the methods.

### Materials for lesson 1
* [Spring data jpa](http://docs.spring.io/spring-data/jpa/docs/1.10.4.RELEASE/reference/html/)
* [Spring framework](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/)
* [JPA annotations](http://www.oracle.com/technetwork/middleware/ias/toplink-jpa-annotations-096251.html)
* [Project lombok](https://projectlombok.org/)