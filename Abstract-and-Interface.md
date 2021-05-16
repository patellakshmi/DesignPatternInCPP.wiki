### Abstract and Interface
In java there is dedicated keys _**abstract**_ & **interface** but there is not a such key in c++, for that we need to use virtual key and end of function name = 0.
***
 make any class as abstract class.  
### Virtual function
A virtual function makes its class a polymorphic base class. Derived classes can override virtual functions. Virtual functions called through base class pointers/references will be resolved at run-time. That is, the dynamic type of the object is used instead of its static type.
A pure virtual function is a virtual function whose declaration ends in =0:
A pure virtual function implicitly makes the class it is defined for abstract (unlike in Java where you have a keyword to explicitly declare the class abstract). Abstract classes cannot be instantiated. Derived classes need to override/implement all inherited pure virtual functions.  
  
example:  
class Base {
  virtual void f() = 0;
}
