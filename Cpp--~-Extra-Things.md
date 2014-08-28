This page defines a few known 'gotchas' that can be encountered when programming C++, as well as a few tips that can help avoid them. In general the format of this page will start each section with a 'short version' and then an explanation as to why this particular piece of advice stands.

This page currently applies to code written in the C++98/03 standard (as Acquaman is)

## The Dangers of Default Copy Constructors

### Short Version
For a new class always define a copy constructor of the format:
```C++
SomeClass(const SomeClass& other);
```
and a operator=() overload, of the format:
```C++
SomeClass& operator=(const SomeClass& other);
```
... which both result in a deep clone of SomeClass being created (and returned in the case of operator=()).
If you wish for a class to not be copyable, move its copy constructor and operator=() overload into the private access group:
```C++
private:
SomeClass(const SomeClass& other);
SomeClass& operator=(const SomeClass& other);
```

### Why?
Copy constructors, and overloads of operator =() are useful in many instances, and are referred to by the compiler in many situations, even if they are never explicitly called in code. For example:
```C++
class SomeClass {
public:
    SomeOtherClass memberOtherClass() const {
        return memberOtherClass_;    // Will still call the copy constructor of SomeOtherClass, passing memberOtherClass_ as the 'other' variable
        // return SomeOtherClass(memberOtherClass_); // Explicit call to SomeOtherClass copy constructor
    }
private:
    SomeOtherClass memberOtherClass_;
};
```
The two return statements in the getter for memberOtherClass_ both actually perform the same function (though the second simply does so explicitly rather than implicitly). SomeOtherClass's copy constructor is invoked either way. Do note that the above statement, assuming the copy constructor of SomeOtherClass performs a deep clone, is effectively the same as returning by value (but for more complex class types). If a reference to an object is required by a getter, then consider returning the class by reference explicitly.

It might then be logical to assume that if we wish a class to not be copyable, we simply omit the copy constructor, and operator=() overload. Unfortunately this is not the case (although Qt does provide a measure of protection in this case when you're within it's class hierarchy). The C++ standard states that if no copy constructor is provided for a class, a default copy constructor is assumed, which will simply perform a shallow copy of all member variables. This will mean that any pointer variables in the copied version of the class will still point to the same address as those in the original. Therefore, if we wish to ensure that a class is never copied, we move its operator=() and copy constructor to the private access modifier group. This will ensure that, though the function will be located during overload resolution, the compiler will produce an error doing the access modifier check.

## Virtual Destructors

### Short Version

Public destructors for any class that is derived from should be marked as virtual

### Why?
In fact, the short version of this could be a little longer:
```
A base class destructor should be either public and virtual, or protected and nonvirtual. - Herb Sutter
```
...and a more in depth analysis of virtual classes than I could ever provide can be found [here](http://www.gotw.ca/publications/mill18.htm)

For Acquaman, however, it is sufficient to say that for all classes that are intended to be polymorphically deleted, it is necessary to mark the base class destructor as virtual. Failing to do so will invoke undefined behaviour when deleting a derived class stored in a base class pointer.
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
    NonVirtualBase* b;
    b = new Derived();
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
    VirtualBase* b;
    b = new Derived();
    delete b;    // Safe!!
```
## Explicit Constructors

### Short Version

Always mark constructors that take a single argument (but are not copy constructors) with the explicit keyword, especially if the argument is of a primitive type.

### Why?
Often, both within Qt and Acquaman, constructors will be marked as explicit. This is a keyword used to prevent bugs which can be very hard to track down. In essence the explicit keyword stops the implicit conversion from the argument type, to the constructor's class type.

Okay, so take the example where we have a class, with a constructor that takes a primitive type as an argument, and is **not** marked as explicit:
```C++
class SomeClass {
public:
    SomeClass(int i); /// Not marked as explicit!
};
```
then imagine we have two other headers, somewhere else in system, each of which defines a function "doSomething", one taking an integer argument, and the other a SomeClass argument:

**Header1.h**
```C++
void doSomething(const SomeClass& someClass) { [...] }
```
**Header2.h**
```C++
void doSomething(int i) { [...] }
```
Then, in a final section of code somewhere else, a call is made to doSomething with an integer argument:
```C++
doSomething(10);
```

Imagine then that I want to remove the doSomething(int) function (possibly without ever realizing that a SomeClass version exists), I expect that if I comment out the int version, then compile, I should get compile time errors indicating all the places where doSomething(int) is called. Unfortunately the implicit conversion constructor of SomeClass prevents this happening. The compiler, no longer finding a straight version of doSomething which takes an int argument, will try its best to find a match. In our case it will find the other version of our doSomething version and see that it can do an implicit conversion from int to doSomething. It will implicitly call the constructor of SomeClass which takes the integer argument, and then pass the result to doSomething(const SomeClass& someClass). Not what we intended at all, and very easy to miss. In this case, the problem can be solved simply by marking any constructor that takes a single argument (or a single non default argument) with the explicit keyword, especially if that argument type is primitive (int, double, etc.). This does not, however, apply to copy constructors (doing so will break a lot of the implicit places in which copy constructors are called).

