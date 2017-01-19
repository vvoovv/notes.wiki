# Installation and Configuration
 
* Install Eclipse IDE for C/C++ Developers from [eclipse.org](http://www.eclipse.org)
 
* Install PyDev with the Eclipse update site following the instructions at [pydev.org](http://pydev.org/manual_101_install.html)
 
* Configure PyDev:<br>
Window -> Preferences -> PyDev -> Interpreter Python<br>
Add a Python Interpreter here
 
* Configure PyDev:<br>
Window -> Customize Perspective -> Command Groups Availability<br>
Check _PyDev Debug_
 
* Download zip archive from [airplanes3d.net](http://www.airplanes3d.net/downloads/pydev/pydev-blender.zip) or from the [mirror](https://raw.githubusercontent.com/wiki/vvoovv/notes/assets/pydev-blender.zip) and unzip it.
Insert the full path to the blender executable in the following line of the file _doc/refresh_python_api.bat_:
 
`blender -b -P python_api/pypredef_gen.py`
	
* Execute _refresh_python_api.bat_. Also execute it after installation of a new version of Blender.
This Windows batch file calls the pypredef_gen.py script from _doc/python_api_ directory. The result of the _pypredef_gen.py_ script — the *.pypredef files for the corresponding Python API — are placed in the _doc/python_api/pypredef_ directory. This directory should be referenced in the PyDev project configuration as the external library as described below.
 
* Select the PyDev project, Project -> Properties -> PyDev PYTHONPATH -> External Libraries -> Add source folder
Add _doc/python_api/pypredef_ directory
Press _Force restore internal info_ after any change of the _doc/python_api\pypredef_ directory
 
* Download [Run.py](https://gist.githubusercontent.com/vvoovv/55b87a01ccdde6774da5/raw/b7b463c9d2c0187631feb5caeb9d7c37cdb42b95/Run.py) and adjust it in accordance with your settings

* It is highly recommended to add _Git_ perspective in Eclipse:<br>
Window -> Open Perspective -> Other...<br>
Select _Git_ in the list


# Debugging
 
* Start the pydev server in the Eclipse
 
* Switch to the Debug perspective in the Eclipse
 
* Place _Run.py_ in the Text Editor of the current Blender file
 
* Press _Run Script_ in the Text Editor of Blender with open _Run.py_ file to start debugging