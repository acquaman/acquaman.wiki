This page defines a few known 'gotchas' that can be encountered when programming C++, as well as a few tips that can help avoid them. In general the format of this page will start each section with a 'short version' and then an explanation as to why this particular piece of advice stands.

## The Dangers of Default Copy Constructors

### Short Version
Always define a copy constructor of the format:
```C++
SomeClass(const SomeClass& other);
```
and a operator=() overload, of the format:
```C++
SomeClass& operator=(const SomeClass& other);
```
... which both result in a deep clone of SomeClass being created and returned.
If you wish for a class to not be copyable, move its copy constructor and operator=() overload into the private access group:
```C++
private:
SomeClass(const SomeClass& other);
SomeClass& operator=(const SomeClass& other);
```

### Why?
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
## Explicit Constructors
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

Imagine then that I want to remove the doSomething(int) function (possibly without ever realizing that a SomeClass version exists), I expect that if I comment out the int version, then compile, I should get compile time errors indicating all the places which doSomething(int) is called. Unfortunately the implicit conversion constructor of SomeClass prevents this happening. The compiler, no longer finding a straight version of doSomething which takes an int argument, will see if it can find another version somewhere else that it can meet the type requirements for by performing an implicit cast (incidentally it is only allowed to perform one of these, but in our example, one is enough). The compiler will implicitly call the constructor of SomeClass which takes the integer argument, and then pass the result to doSomething(const SomeClass& someClass). Not what we intended at all, and in large code bases, potentially pretty difficult to understand why. In this case, the problem can be solved simply by marking any constructor that takes a single argument (or a single non default argument) with the explicit keyword, especially if that argument type is primitive (int, double, etc.)

