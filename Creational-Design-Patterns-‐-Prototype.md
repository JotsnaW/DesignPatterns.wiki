*  Prototype design pattern is used to create a duplicate object or clone of the current object to enhance performance. 
* This pattern is used when the creation of an object is costly or complex/time consuming.
* The concept is to copy an existing object rather than create a new instance from scratch, something that may include costly operations. The existing object acts as a prototype and contains the state of the object.
* One of the best available ways to create an object from existing objects is the clone() method.
* Suppose a user creates a document with a specific layout, fonts, and styling, and wishes to create similar documents with slight modifications. Instead of starting from scratch each time, the user can use the Prototype pattern. 
* The original document becomes the prototype, and new documents are created by cloning this prototype. This approach ensures that the new documents inherit the structure and styling of the original document while allowing for customization.
* In C#, when we try to copy one object to another using the assignment (=) operator, both objects share the same memory address. The reason is the assignment operator (=) copies the reference, not the object, except when there is a value type field. This operator will always copy the reference, not the actual object when working with the Reference type.

## What is Object Cloning in C#?
* When we talk about Object Cloning in C#, it means it is all about the _**Call By Value**_. So, if we change one object, it will not affect the other.
* To do so, C# provides one method called _**MemberwiseClone()**_, which will create a new complete copy of the object having a different memory.

Example - 

![image](https://github.com/JotsnaW/DesignPatterns/assets/88473934/c991f6c0-abb4-46db-8f89-789ae264cdfb)

As shown in the above image, within the Employee class, we created one method, i.e., _**GetClone()**_. As part of that method, we return a clone object using the _**MemberwiseClone()**_ method. Then, from the client code, we create a new instance of the Employee class and assign the properties with some values. 
Next, we create the second object by calling the _**GetClone()**_ method, which returns a new complete copy of the emp1 object. Now, both the objects (i.e., emp1 and emp2) are independent, and if we make any changes to any object, it will not affect other objects.

### Points to Remember about the MemberwiseClone Method in C#:
* The MemberwiseClone method is part of the System.Object class and creates a shallow copy of the given object. 
* MemberwiseClone Method only copies the non-static fields of the object to the new object.
* In copying, if a field is a value type, a bit-by-bit copy of the field is performed. If a field is a reference type, the reference is copied, but the referenced object is not.

## When to Use Prototype Design Pattern in C#?
1. The cost of creating an object is more expensive or complex than copying an existing object.
2. A limited number of state combinations exist in an object.
3. Reducing Database Calls: In scenarios involving heavy database operations to fetch object states, a prototype can reduce these operations by cloning pre-loaded objects.
4. In scenarios where many similar objects are needed, it’s more efficient to clone a prototype than to create each object from scratch.

## Shallow vs. Deep Copy:
* **Shallow Copy:** The MemberwiseClone method in C# performs a shallow copy. It copies the values of the fields of an object to a new object. If the field is a value type, a bit-by-bit copy of the field is performed. For reference types, the reference is copied, not the object itself.

* **Deep Copy:** If your object has reference types fields, you might need to implement deep cloning to avoid shared references in your cloned objects. Deep cloning involves creating copies of the objects referenced by the fields.

## Components of Prototype Design Pattern
1. Prototype Interface or Abstract Class -
* Declares the method(s) for cloning itself.
* It defines the common interface that concrete prototypes must implement, ensuring that all prototypes can be cloned in a consistent manner.
* The main role is to provide a blueprint for creating new objects by specifying the cloning contract.
* It declares the clone method, which concrete prototypes implement to produce copies of themselves.

2. Concrete Prototype - 
* Implements the clone method declared in the prototype interface, providing the cloning logic specific to the class.
* It defines the details of how the cloning process should be carried out for instances of that class.

3. Client - 
* Creates a new object by asking a prototype to clone itself.

4. Clone Method - 
* The Clone Method is declared in the prototype interface or abstract class. 
* It specifies how an object should be copied or cloned.
* Concrete prototypes implement this method to define their unique cloning behavior.


