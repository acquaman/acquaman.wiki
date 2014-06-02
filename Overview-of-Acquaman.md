This page provides a general overview of Acquaman.

## Qt and C++
Acquman is written in C++, using the Qt library (currently version 4.8.4)  for enhanced OOP functionality and to provide a basis from which the Acquaman GUI is derived. It is strongly recommended to use QtCreator to do all development for Acquaman, owing to the nature of the Qt meta object system and the qmake build system. For anyone new to Qt development, it is highly recommended to look at some of the many tutorials provided for Qt at the Qt [tutorials](http://qt-project.org/doc/qt-4.8/tutorials.html) website.

**Note:**
* Acquaman does not use the ui WYSIWYG/QML designer to do any of its user interface construction. All GUI elements are to be written in C++ and Qt code.

## The General Structure of Acquaman
Acquaman is designed from the beginning to be beamline, and even facility, agnostic. Each beamline has its own project file in which all the code specific to it resides, each using the common Acquaman project. To facilitate this the structure of the classes is broken down into three main areas:
- Base Acquaman classes ~ These are classes which are at the core of Acquaman, and are both beamline and facility agnostic. Classes which are denoted by the prefix AM (such as AMDbObject) are shared by all Acquaman projects.
- CLS classes ~ These are classes which are specific to the Canadian Light Source, but are still beamline agnostic. Classes which are denoted by the prefix CLS (such as CLSMAXvMotor) are shared by all beamlines within the CLS which make use of Acquman.
- Beamline specific classes ~ These are classes which are required by a single beamline and are included only in that beamline's project. Referencing another beamline's class from within your project will cause a compile error when it comes time to build the project in which it was referenced. Classes which are denoted by the prefix BEAMLINE (such as SGMBeamlineInfo, VESPERSXASDataLoader or REIXSAppController) are specific to the named beamline.