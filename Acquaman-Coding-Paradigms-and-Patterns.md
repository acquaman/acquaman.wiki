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
The pure function means that an ScanController which inherits from AMScanController has to specify a cancelImplementation:
```C++
class SGMSuperScanController : public AMScanController{
[...]   
    void cancelImplementation();   //Specifies specifically what a SuperScan should do when cancelled
[...]
};
```