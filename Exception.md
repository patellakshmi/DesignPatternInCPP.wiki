### Exception
An exception is a problem that arises during the execution of a program. A C++ exception is a response to an exceptional circumstance that arises while a program is running, such as an attempt to divide by zero.  

Following is key words uses in handling the exception.
1. try
2. catch
3. throw

catch(throwing-item variable){
   handling...
}

throw throwable-item

### throwable-item
When I say throwable item, it means any type of data-type along with exception whether it is user-define class or build in class.
1. throw 5;
2. throw "Operation failed";
3. throw MyException();
4. throw runtime_error("hi"); //build in exception throwing

https://github.com/patellakshmi/DesignPatternInCPP/tree/main/basic/exception


