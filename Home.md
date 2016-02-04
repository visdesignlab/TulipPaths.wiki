# Setting up a development environment for TulipPaths.

**Download and install dependencies**
* [python 2.7.10 (64 bit)](https://www.python.org/downloads/release/python-2710/)
* [tulip 4.8.0 (64 bit)](http://sourceforge.net/projects/auber/files/tulip/tulip-4.8.0/)
* [pycharm professional edition](https://www.jetbrains.com/pycharm/)

Do this before moving onto the next step: open the python interpreter that was installed to C:\Python27\python and type 'import tulip'. You should see this error: 'ImportError: No module named tulip'

**Next, tell python where to find tulip**

The following directions are for setting up environment variables on windows. For other OSes, configure the environment variables as it says to do [here](http://tulip.labri.fr/Documentation/current/tulip-python/html/gettingstarted.html#using-the-bindings-from-the-python-interpreter).


We'll do this using environment variables. [Here's](https://kb.wisc.edu/cae/page.php?id=24500) an example of how to set an environment variable. Follow the steps in that tutorial to change two environment variables:


First, create a variable named PYTHONPATH with a value equal to 'C:\Program Files\Tulip-4.8.0\bin\python' but without the quotes.


Next, if you have a variable called PATH, edit that variables value and add this to the end of it:
';C:\Program Files\Tulip-4.8.0\bin' Note that the PATH is a list of folders, so you need the ; between entries (and again remove the quotes).


If you don't have a variable called PATH then create it and give it the value 'C:\Program Files\Tulip-4.8.0\bin'


After setting your environment variables -- now exit the python interpreter. Relaunch the python interpreter. You should be able to run the command 'import tulip' without any errors. 

**A possible error**

When you try to run 'import tulip' then you may get an error that says something like 'The procedure entry point _Z5qFreePv could not be located in the dynamic link library QtCore4.dll.'


_What this means:_ Qt is a commonly used GUI library. Some applications will come bundled with the Qt dlls. To save space, these same applications may also remove functions from the dlls that they don't use. This error is python's way of saying: the QtCore4.dll is missing some functions that I need. 

_What causes it:_ (forgive me if you know all this, I wish someone had explained this stuff to me when I first got into development...) When we launch the python interpreter, it essentially says to the OS "I need QtCore4.dll" and so windows searches all the folders in the PATH variable until it finds a file with that name. As soon as it finds that file it stops searching and moves onto the next dll file that the application needs. This error means that the QtCore4.dll that windows found first was one that had some functions stripped from it to save space. 

_How to fix it:_ we need windows to find the complete QtCore4.dll before it finds the incomplete one. To do this, we just put the 'C:\Program Files\Tulip-4.8.0\bin' at the start of the PATH variable value. This way windows finds the complete QtCore4.dll file that came with tulip.

**Run the project in pycharm**

* Clone this project into a folder called TulipPaths
* Run pycharm
* Click file->open project and select TulipPaths
* Right click on the file 'demos/simply.py' and select 'Run' 
* This should launch a tulip gui window.