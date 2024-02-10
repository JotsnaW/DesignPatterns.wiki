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



