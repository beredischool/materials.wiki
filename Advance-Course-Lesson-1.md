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

