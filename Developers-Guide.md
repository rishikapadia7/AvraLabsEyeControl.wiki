### Building the Software
The software was developed and built in the free version of Visual Studio 2017. Use PrecisionGazeMouse.sln. Simply "Build All" and you want the Release build x86. That is what's used and distributed. When using on another computer, currently there is no installation wizard and you can simply run it. This app is portable from 1 computer to another and there is no App Preferences specific to a Windows user.

Here is the Optikey source code used in conjunction with the mouse replacement: [https://github.com/rishikapadia7/OptiKey-AvraLabs](https://github.com/rishikapadia7/OptiKey-AvraLabs)
It is included as a git submodule of this project, and hence you will need to do a _git submodule update_ to fetch it's contents. You can also add the project to be tracked as part of PrecisionGazeMouse.sln and then build it there. To make debug with this source code, in PrecisionGazeMouseForm.cs .. set "useVsOptikey" to true and launch both VS projects simultaneously.

### Build Package Contents
The current method of distributing the software is through a ZIP file. The zip file shall contain 2 folders, 1 for Avra Mouse replacement and 1 for Optikey keyboard replacement. There will also be a RunAvra.cmd file which will kill any current instances of Avra or Optikey and start a new instance of Avra. It also ensures that the application scales correctly by using the HIGHDPIAWARE registry key. Avra start up sequence includes launching Optikey, and hence the folders should never be separated from the current directory structure.

**caladjust.csv** contains the accuracy adjustments of the Avra calibration relative to the Tobii calibration to offset it.

**configManagerExport.xml** contains all the settings and preferences for the Avra application.

**cursors** folder contains cursor icons that are transparent so that when eye-tracking is used the cursor icon doesn't render on the screen.

### Software Architecture
Program.cs and PrecisionGazeMouseForm.cs are where the action begin. Where possible, the top of each file has a comment block indicating the purpose of the file. Enjoy.