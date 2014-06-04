This page details some of the core classes within Acquaman, in an attempt to introduce new team members to the structure of the system, as well as a reference for more experienced team members.

## AMDbObject
All Acquaman classes which can be stored to the database for later retrieval are subclasses (directly or indirectly) of AMDbObject. By inheriting from AMDbObject it is possible to store member variables in a consistent way, and not worry about the specifics of saving or reloading them.

In order to define a member variable that should be stored to the database, the Q_PROPERTY macro is used, e.g. 
```C++
    class SGMPersistantObject : public AMDbObject {
        Q_OBJECT                 // Usual Q_OBJECT macro, as AMDbObject is of QObject type
        Q_PROPERTY(QString description READ description WRITE setDescription)
    protected:
        QString description_;    // The variable we wish to store
    public:
        QString description();   // The usual getter
        void setDescription(const QString& newValue);    // The usual setter
    };
```
The above example will ensure that a text field is written to the database called Description

 
