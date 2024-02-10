*  Prototype design pattern is used to create a duplicate object or clone of the current object to enhance performance. 
* This pattern is used when the creation of an object is costly or complex/time consuming.
* The concept is to copy an existing object rather than create a new instance from scratch, something that may include costly operations. The existing object acts as a prototype and contains the state of the object.
* One of the best available ways to create an object from existing objects is the clone() method.
* Suppose a user creates a document with a specific layout, fonts, and styling, and wishes to create similar documents with slight modifications. Instead of starting from scratch each time, the user can use the Prototype pattern. 
* The original document becomes the prototype, and new documents are created by cloning this prototype. This approach ensures that the new documents inherit the structure and styling of the original document while allowing for customization.