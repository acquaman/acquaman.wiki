This page details some of the coding patterns and paradigms used in Acquaman, in order to assist with usage of classes, inheriting from classes, or simply to provide a guideline for how to approach the creation of classes in the future.

## Model/View
Acquaman uses an adapted Model/View paradigm for all classes. Classes are either designed to model a concept, or display that modelled concept to a user. In general:
* Model classes _do_ things
* View classes _visualize_ things
* One model instance can be viewed by many view instances, or different types of views (one-to-many)
* One view may only look at one model (one-to-one)

Acquaman uses a slightly modified model/view paradigm from the one in Qt, however:
* All classes that aren't views can be considered models
* Views are generally passed a model in their constructor, listen to signals from the models to change their display, and call slots to update values in the model with they are edited
* Can use composition - One model may be made up of one or more other models
* One view can instantiate the views for its model's composite models

## State Machines
Many of the classes in Acquaman represent [state machines](http://en.wikipedia.org/wiki/Finite-state_machine). In general the approach in Acquaman has been to allow subclasses to handle as much of the responsibility for state switching as possible, using implementation functions. This, for instance, will allow specific types of scan controllers to run processes specific to them should a user choose to cancel them.

```C++
class AMScanController{
[...]
   void cancel();                 // Calls cancelImplementation
   virtual void cancelImplementation() = 0;
[...]
};
```
The pure function means that a ScanController which inherits from AMScanController has to specify a cancelImplementation:
```C++
class SGMSuperScanController : public AMScanController{
[...]   
    void cancelImplementation();   //Specifies specifically what a SuperScan should do when cancelled
[...]
};
```
## Singletons
Many of the classes in Acquaman use the [singleton pattern](http://en.wikipedia.org/wiki/Singleton_pattern), eg There is only one SGM beamline, and it should be globally accessible from anywhere within SGM Acquaman's code. In order to create and use a singleton class, the usual convention is used in Acquaman:
* Include a static instance of the class within itself, marked either protected or private
* Ensure the constructor for the class is private
* Create a public getter function which initializes the instance, if it hasn't been already, and returns it

Creation:
```C++
class ExampleSingleton{
private:
    static ExampleSingleton* exampleInstance_;
    ExampleSingleton();    //Constructor is private, to ensure only place that the singleton can be constructed is within the class itself

public:
    static ExampleSingleton* s() {
        if(exampleInstance_ == 0)
            exampleInstance_ = new ExampleSingleton(); //Only place constructor is ever called

        return exampleInstance_;
    }

};
```
Usage:
```C++
#include "ExampleSingleton.h"
    [...]
    ExampleSingleton* referenceToSingleton_ = ExampleSingleton::s();
    [...]
```

This ensures that where ever ExampleSingleton::s() is called from, it was always refer to the same object as any other call.

## Registrations
Some Acquaman classes use a registration system to manage a relationship between co-ordinated types. This is usually managed through a 'support' class, which has a templated register function within it. 

Registering:
```C++
AMAppControllerSupport::registerClass<SGMXASScanConfiguration, AMExporterGeneralAscii, AMExporterOptionGeneralAscii>(matchIDs.at(0), dbSGM->connectionName());
```

Calling:
```C++
AMExporterOption* autoExporterOption = AMAppControllerSupport::createExporterOption(config);
```

## Const Keyword
* Like Qt, Acquaman makes use of the const keyword	
* Many classes have member functions that are declared 
```C++
const QString name() const;
``` 
This indicates that calling this function won’t make any changes to the instance you call it on	
* Acquaman also returns many const objects (or const pointers to objects) ~ This means that you can access some member, but you are not allowed to change it

**Note** The const keyword is pervasive: if a function returns a const pointer you can only call const functions on it

## Const lValue References
As with Qt, many object values are passed to functions as const lValue references. This allows Qt to avoid unnecessary copying of parameters which represent potentially large data classes. As such class instances are often passed to functions with the argument format:
```C++
void someFunction (const SomeClass& lValueRefToClass);
```
Copying of lValueRefToClass will be avoided unless the operator overload = is called:
```C++
void someFunction (const SomeClass& lValueRefToClass)
{
    lValueRefToClass.isEmpty();  //This call to member function isEmpty does not prompt a copy. IsEmpty() can only be called if it specifies it is const ( bool SomeClass::isEmpty() const; )
    memberVersionSomeClass_ = lValueRefToClass;  //This calls operator =() for someClass (usually performing a deep copy)
}
```
Copying will also be performed on any class which is stored as a member variable, and then returned through some getter:

```C++
class SomeClass {
public:
    SomeOtherClass memberOtherClass() const {
        return memberOtherClass_;    // This call will invoke the copy constructor for SomeOtherClass.
    }

private:
    SomeOtherClass memberOtherClass_;
};
```
**Note** At the moment the version of Qt used for Acquaman does not inherently support the C++11 standard, as such move semantics (as defined in move constructors being passed rValue references) are not supported.

## The Dangers of Default Copy Constructors
As per the C++98/03 standard, most of the classes in Qt provide a copy constructor of the form:
```C++
SomeClass(const SomeClass& other);
```
This constructor is intended to perform the necessary operations required to instantiate a deep copy of SomeClass other. Usually it will perform a value copy of all member variables, and recursively deep copy all the member classes by calling their copy constructors (assuming they also allow deep copies). The compiler will automatically make use of copy constructors in a lot of instances, even if they are never explicitly called in code. It is easy to assume that if we require that a class not be copyable in this fashion, then we simply provide no copy constructor, however the C++ standard states that all classes have an assumed implicit copy constructor, which will simply perform a shallow copy of all contained variables (i.e. pointers contained in the created copy will point to the same address as that in passed other).
As such, for all classes a copy constructor should be provided. If you require a class to not be copyable, then it is necessary to overload the operator=() and provide a copy constructor, but place them under the private access group:
```C++
class SomeNonCopyableClass {
private:
    SomeNonCopyableClass(const SomeNonCopyableClass& other) {};
    SomeNonCopyableClass& operator=(const SomeNonCopyableClass& other) {};
};
```
## Virtual Destructors

For all classes that are intended to be polymorphically deleted, it is necessary to mark the base class destructor as virtual. Failing to do so will invoke undefined behaviour when deleting a derived class stored in a base class pointer.
eg.
```C++
class NonVirtualBase {
    // Constrcutor
    NonVirtualBase();
    // Copy Constructor
    NonVirtualBase(const NonVirtualBase& other);
    // NON VIRTUAL desctructor
    ~NonVirtualBase();
};

class Derived : public NonVirtualBase {
    // Constructor
    Derived();
    // Copy Constructor
    Derived(const Derived& other);
    // ~Derived();
};
```

In this case initializing a Derived* and storing it in a NonVirtualBase*, then deleting it from NonVirtualBase* will cause undefined behaviour.
```C++
    NonVirtualBase b*;
    b* = new Derived();
    delete b;    // Undefined Behaviour!!
```

In order to fix this issue, the destructor of the base class needs to be marked virtual:
```C++
class VirtualBase {
    // Constrcutor
    VirtualBase();
    // Copy Constructor
    VirtualBase(const VirtualBase& other);
    // VIRTUAL desctructor
    virtual ~VirtualBase();
};

class Derived : public VirtualBase {
    // Constructor
    Derived();
    // Copy Constructor
    Derived(const Derived& other);
    // Destructor
    ~Derived();
};
```

In our updated example of VirtualBase above, the destructor of VirtualBase is marked as virtual, and thus calling the following code is valid:
```C++
    VirtualBase b*;
    b* = new Derived();
    delete b;    // Safe!!
```