This page details the procedure required for obtaining the source for Acquaman, as well as the required dependencies and configuring the build environment.

## Obtain the Acquaman Project(s) code
* Create a directory in which will eventually contain the three acquaman projects (for the rest of this guide we will refer to this as **PROJECT_ROOT**):  
`mkdir PROJECT_ROOT`

* Navigate to the created directory:  
`cd PROJECT_ROOT`

* Clone the acquaman repository (HTTPS is recommended):  
`git clone https://github.com/acquaman/acquaman.git`

* Clone the MPlot repository (HTTPS is recommended):  
`git clone https://github.com/acquaman/MPlot.git`

* Clone the AcquamanDataServer repository (HTTPS is recommended):  
`git clone https://github.com/acquaman/AcquamanDataServer.git`

## Obtain the Dependencies
NOTE 1: For SL5.4 at the cls these steps can be skipped. The dependencies are already pre-installed on OPI machines.  
NOTE 2: The paradigm for where to place these libraries is generally in PROJECT_ROOT/acquaman/contrib/... For example the GSL library might live in PROJECT_ROOT/acquaman/contrib/GSL. This is not strictly enforced and can be configured.
### GSL (GNU Scientific Library)
* Create a directory in which the GSL library will live (for the rest of this guide we will refer to this as **GSL_INSTALL**):  
`mkdir GSL_INSTALL`

* Create a directory in which the GSL build will take place (for the rest of this guide we will refer to this as **GSL_BUILD**):  
`mkdir GSL_BUILD`

* Navigate to the created directory:  
`cd GSL_BUILD`

* Download GSL:  
`wget http://mirror.csclub.uwaterloo.ca/gnu/gsl/gsl-1.14.tar.gz`

* Extract the downloaded package:  
`tar -zxvf gsl-1.14.tar.gz -C .`

* Configure the GSL build:  
`./configure --disable-shared --prefix=GSL_INSTALL`

* Make:  
`make`

* Install:  
`make install`







