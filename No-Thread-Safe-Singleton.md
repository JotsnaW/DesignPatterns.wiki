'No Thread Safe Singleton' pattern is a simple implementation of the Singleton pattern that does not address concurrency issues. 
It means that is multiple threads try to access the getInstance() method simultaneously, it may result in the creation of multiple instances of the singleton class, resulting violating the singleton property.

## Example - No Thread Safe Singleton

public closed class NoThreadSafeSingleton 
{
     private NoThreadSafeSingleton () { } // constructor
     private static NoThreadSafeSingleton instances = null;
     public static NoThreadSafeSingleton Instances 
     {
         if (instances == null)
          {
             instances = new NoThreadSafeSingleton ();
          }
          return instances;
      }
}

`When two concurrent threads evaluate that the condition (if instance == null) is accurate, they both create instances of the class, violating the singleton framework pattern.`