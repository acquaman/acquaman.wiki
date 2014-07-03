# Deploying on the Beamline

Regardless of where development is done for a beamline application, we need to have a common place and manner for deploying. There are two tools _clsMake_ and _clsDeploy_ designed to help with this.

1. From the command line navigate to your acquaman directory:
* cd ~/beamline/programming/acquaman

2. If this is your first time using _clsMake_ or _clsDeploy_ you'll have to build the program, so make sure to have the right version of qmake in use
* qmake --version (should come back as 2.01a or something like that, certainly not 1.07a)
* If you have the wrong qmake, use the command `source /home/beamline/tools/qt/startup/startup.qt-4.7.3.sh'
* qmake AMDeploy.pro
* make
* You'll only need to do these steps the first time you use _clsMake_ or _clsDeploy_ or when the program is updated (which will likely not be often)

3. Either make or deploy
* ./clsMake yourProject.pro (this will make your project in place and place the executable in ~/beamline/programming/acquaman/build/)
* ./clsDeploy yourProject.pro (this will test your git repository to make sure that you don't have any uncommitted changes before doing a _clsMake_)
* _clsMake_ will clear the AMBuildReporter information to give you "invalid" for all of the fields (you aren't deploying right now)
* _clsDeploy_ will build AMBuildReporter with your current git repository information built right into Acquaman

As a note, both _clsMake_ and _clsDeploy_ will make sure to use the right version of qmake. You can also expect a long build time the first time, as you're basically building from scratch if you're using QtCreator and a shadow build directory.