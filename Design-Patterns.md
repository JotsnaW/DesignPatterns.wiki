##  Design Patterns - 
* Design patterns provide general solutions or a flexible way to solve common design problems.
* It is a template or description of how to solve problems that can be used in many situations.
* Developers use patterns for their specific designs to solve their problems. 
* Pattern choice and usage among various design patterns depend on individual needs and concerns. 

There are **23** design patterns grouped into 3 main categories:
## A. Creational Design Patterns
### 1. Singleton
### 2. Prototype
### 3. Factory Method
### 4. Builder
### 5. Abstract Factory

## B. Structural Design Patterns
6. Adapter
7. Bridge
8. Composite
9. Decorator
10. Facade
11. Flyweight 
12. Proxy

## C. Behavioral Design Patterns
13. Chain of responsibility
14. Command
15. Interpreter
16. Iterator
17. Mediator
18. Memento
19. Observer
20. State
21. Strategy
22. Template method
23. Visitor
***

# **Creational Design Patterns**
## 1. Singleton
* Singleton is a class which only allows a single instance of itself to be created and provide a global point of access to it throughout the life of an application.

![image](https://github.com/JotsnaW/DesignPatterns/assets/88473934/94381fd5-9222-4cb4-a49c-025630f51088)

### Common characteristics of Singleton Design Pattern - 
1. Sealed class 
2. Single constructor - Private and parameterless 
3. static variable which holds a reference to the single created instance.
4. A static method to return an instance.
5. Minimum have one non-static public method for a singleton operation.

### When to use Singleton Method Design Pattern? 
* when a class in a program should have only one instance available to all clients. 
* It is useful in scenarios where you need to control access to shared resources, such as a database connection pool or a logging system, and ensure that there is only one instance of that resource throughout the application's lifetime.

### Advantages of Singleton Design Pattern - 
* Controlled access - 
It provides global point of access to a single instance, allowing controlled access to shared resource.

* Resource Sharing -
It allows for efficient resource sharing by ensuring that only one instance of the class exists, reducing memory consumption.

* Lazy Initialization - 
Singleton instances can be lazy initialized, means they are created only when needed, improving performance by avoiding unnecessary instantiation.

* Global access - 
It provides a single, well defined point of access throughout the application, making it easy to manage and use.

* Thread Safety -
Singleton patterns can be implemented to be thread-safe., ensuring that concurrent access does not result in unexpected behavior.

* Reduced Memory Usage -
By having only one instance of the class, memory usage is optimized, especially in scenarios where multiple instances are not necessary.

* Promotes Modularity -
It promotes modularity by encapsulating the singleton instance, making it easy to replace or extend functionality without affecting other parts of the codebase.

### Disadvantages of Singleton Design Pattern - 
* Global state - 
Singleton introduces a global state into the application which can lead a tight coupling between components and make it harder to track dependencies and debug issues. 

* Difficulty in Testing - 
Because Singletons are globally accessible, it can be challenging to isolate them for unit testing. It leads to dependencies on external resources and making tests more complex. 

* Concurrency Issues - 
If singleton not implemented carefully, can introduce concurrency issues, especially in multithreaded environments, leading to race conditions or deadlocks.

* Lifetime Management -
Since singletons persist throughout the lifetime of the application, it can be challenging to manage their lifecycle, specially in scenarios where cleanup or disposal is necessary.

* Harder to Mock - 
Singleton classes can be harder to mock in testing scenarios, making it difficult to simulate different behaviors or states for testing purposes.

### Initialization Types of Singleton - 
1. Early/Eager initialization - 
* In this type, the instance of the Singleton class is created when the class is loaded, even if it is not immediately needed.
* Its drawback is that class is always initialized whether it is being used or not.

2. Lazy initialization - 
* In this type, class in initialized only when it is required.
* This may prevent resource wastage. An implementation of getInstance() method is required which return the instance.
* It can be used in a single threaded environment because multiple threads can break singleton property as they can access get instance method simultaneously and create multiple objects. 

