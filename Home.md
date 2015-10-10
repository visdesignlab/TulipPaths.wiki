# Setting up a development environment for TulipPaths.

**Download and install dependencies**
* [python 2.7.10 (64 bit)](https://www.python.org/downloads/release/python-2710/)
* [tulip 4.7.0 (64 bit)](http://sourceforge.net/projects/auber/files/tulip/tulip-4.7.0/)
* [pycharm professional edition](https://www.jetbrains.com/pycharm/)

**Setup the environment (tell python where to find tulip)**
* Open the python interpreter that was installed to C:\Python27\python and type 'import tulip'. You should see this error: 'ImportError: No module named tulip'
* Next, we need to tell python where to find tulip. We'll do this using environment variables. [Here's](https://kb.wisc.edu/cae/page.php?id=24500) an example of how to set an environment variable.
* Follow the steps in that tutorial to change two environment variables:
* First, create a variable named PYTHONPATH with a value equal to 'C:\Program Files\Tulip-4.7.0\bin\python' but without the quotes.
* Next, add this to your variable named PATH ';C:\Program Files\Tulip-4.7.0\bin' Note that the PATH is a list of folders, so you need the ; between entries (and again remove the quotes).
* After setting your environment variables -- now exit the python interpreter. Relaunch the python interpreter. You should be able to run the command 'import tulip' without any errors. 


