
# Development under Windows

## Overview

In this document we will walk you through the different activities you will
need to do as a windows developer wishing to work on the |project_name|
codebase.
There are a number of steps that need to be performed in order to have a
usable development environment for |project_name| under Windows:

* Install a GIT client.
* Checkout the |project_name| code and the |project_name| standard test data.
* Install QGIS.
* Install pip requirements for running tests.
* Create a custom shell launcher with a python prompt.
* Setup your IDE ( PyCharm).

## Installation of version control tools

### Setup GitHub for windows

To check out the code for development, you first need to install a git client.
We cover [GitHub for Windows](http://windows.github.com/)  but you can use
another client if you prefer.

The download size for this client will be at least 40mb and will vary
depending if you have the application requirements installed (the installer
will download and install the appropriate .NET framework if needed).

After downloading run the installer and follow the prompts as directed.

We recommend that you create an account on github as it will make it
possible to submit bug reports and generally participate in the
inasafe project.

Enter your account details in the GitHub git client as directed.

### Configure the default git shell

Next set your preferred shell to 'git bash' by going to the GitHub window  home
screen (if needed, press the left facing arrow in the top left of the GitHub
windows panel repeatedly until the arrow disappears).

Now use `tools --> options` (in the top center of the window),
to move to the options panel.

In the `default shell` section, select `Git Bash`.

Now click `update` and close the GitHub windows application.

Verify your git shell

We will do all the remaining tasks using the command line git client as it gives
more accurate control over git and the procedure is more closely aligned to that
of other operating systems.
So let us verify that your shell is available:

`Windows Start --> All Programs --> GitHub Inc. --> Git Shell`

Confirm that the window title for the window that appears starts with
'MINGWIN32'.

From now on use this shell for all the commands that follow below.

**Note:** Create a shortcut on your start button to the github shell as you will
   use if often!

### Check out code

In this section we actually check out the source code and the test data using
the tools we installed above.

### Clone the code repository

First open a GIT bash prompt as described above.
The repository can now be cloned by issuing these commands:

Users on windows < Windows 7:

   ``cd  C:/Documents and Settings/<your username>/``

Windows 7 or newer:

   ``cd  C:/Users/<your username>/``

All windows versions:

```
   mkdir -p dev/python
   cd dev/python
   git clone https://<your username>@github.com/inasafe/inasafe.git inasafe-dev
```

**Note** The items in angle brackets above should be replaced with your personal details as required.

When the final command above runs, you should see something like this in the
console when the clone process is completed:

```
   $ git clone https://<your username>@github.com/inasafe/inasafe.git inasafe-dev
   Cloning into 'inasafe'...
   remote: Counting objects: 5002, done.
   remote: Compressing objects: 100% (1526/1526), done.
   remote: Total 5002 (delta 3505), reused 4835 (delta 3338)
   Receiving objects: 100% (5002/5002), 2.38 MiB | 7 KiB/s, done.
   Resolving deltas: 100% (3505/3505), done.
```


Now make a hardlink. Start a terminal (**need to run it as admin**) session and link the source into your `~/.qgis2/python/plugins` folder e.g.:

```
mklink /J c:\Users\Tim\.qgis2\python\plugins\inasafe e:\dev\python\inasafe
```

When run successfully it will report something like this:

```
C:\WINDOWS\system32>mklink /J c:\Users\Tim\.qgis2\python\plugins\inasafe e:\dev\python\inasafe
symbolic link created for c:\Users\Tim\.qgis2\python\plugins\inasafe <<===>> e:\dev\python\inasafe
```

**Note:** Never install InaSAFE from the package manager in QGIS - it will overwrite your git checkout!

## Install QGIS

Download the latest QGIS 'standalone' **Long Term Release** installer from http://download.qgis.org
and install it by running the installation wizard and accepting the defaults
throughout.

After opening QGIS
(`Start-->All Programs-->QGIS-->QGIS Desktop (2.14.11)`)
you need to enable the plugin from the plugin menu by doing
`Plugins --> Manage and Install Plugins...`.
Then search the list for the InaSAFE plugin and enable it.

### Windows Caveats

* Some features of the development environment - particularly the **Make** tools do not run on Windows.
* Some helper scripts have been written to substitute for make but they do not have feature parity with the make scripts.

## Command line setup

### Create a shell launcher

A command line environment is useful for running unit tests and for developing
and testing standalone scripts written to use the |project_name| libraries.

We will create a custom shell launcher that will give you a python
shell environment using the python that comes bundled with QGIS, and that sets
various paths and environment variables so everything works as expected.
Find out the PATHs by using the command `dir /x`.

Save the following listing in qgis-python.bat:

```
@echo off
call "C:\Program Files\QGIS 2.14\bin\o4w_env.bat"
@echo off
path %OSGEO4W_ROOT%\apps\qgis-ltr\bin;%PATH%
set QGIS_PREFIX_PATH=%OSGEO4W_ROOT:\=/%/apps/qgis-ltr
set GDAL_FILENAME_IS_UTF8=YES
rem Set VSI cache to be used as buffer, see #6448
set VSI_CACHE=TRUE
set VSI_CACHE_SIZE=1000000
set QT_PLUGIN_PATH=%OSGEO4W_ROOT%\apps\qgis-ltr\qtplugins;%OSGEO4W_ROOT%\apps\qt4\plugins
set PYTHONPATH=%PYTHONPATH%;C:\Program Files\QGIS 2.14\apps\qgis-ltr\python;C:\Program Files\QGIS 2.14\apps\qgis-ltr\python\plugins
set PATH=%OSGEO4W_ROOT%\\apps\\qgis-ltr\\bin;%PATH%
SET PYTHONHOME=%OSGEO4W_ROOT%\apps\Python27
@cmd.exe
```

**Note:** You need to modify the above file to match your QGIS version and installation paths.


For easy access to this shell launcher, right click on the `qgis-python.bat`
script and (without releasing your initial right click) drag with the file
onto your start / windows button in the bottom left corner of the screen.

### Verifying your system path

To verify your path, launch your qgis python shell (by clicking the qgis-python-shell
.bat) and then start a python shell.
Don't be alarmed when it says "The system cannot find the path specified." It
should work anyway.

Now enter the follow simple script:

```
   import sys
   for item in sys.path:
       print item
```

Which should produce output like this::

```
>>> import sys
>>> for path in sys.path:
...     print path
...     
C:\Program Files (x86)\JetBrains\PyCharm 2016.2.2\helpers\pydev
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\matplotlib-1.3.1-py2.7-win-amd64.egg
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\nose-1.3.3-py2.7.egg
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\tornado-4.0.1-py2.7-win-amd64.egg
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\backports.ssl_match_hostname-3.4.0.2-py2.7.egg
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\certifi-14.05.14-py2.7.egg
c:\osgeo4~1\apps\python27\lib\site-packages\python_dateutil-2.1-py2.7.egg
E:\dev\python\inasafe
C:\Program Files\QGIS 2.14\apps\qgis-ltr\python
C:\Program Files\QGIS 2.14\apps\qgis-ltr\python\plugins
C:\Program Files (x86)\JetBrains\PyCharm 2016.2.2\helpers\pydev
C:\Program Files\QGIS 2.14\bin\python27.zip
C:\PROGRA~1\QGIS2~1.14\apps\Python27\DLLs
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\plat-win
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\lib-tk
C:\Program Files\QGIS 2.14\bin
C:\PROGRA~1\QGIS2~1.14\apps\Python27
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\PIL
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\jinja2-2.7.2-py2.7.egg
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\markupsafe-0.23-py2.7-win-amd64.egg
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\pytz-2012j-py2.7.egg
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\win32
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\win32\lib
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\Pythonwin
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\Shapely-1.2.18-py2.7-win-amd64.egg
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\wx-2.8-msw-unicode
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\xlrd-0.9.2-py2.7.egg
C:\PROGRA~1\QGIS2~1.14\apps\Python27\lib\site-packages\xlwt-0.7.5-py2.7.egg
E:\dev\python\inasafe
```

It is particularly the second and third lines that you need to have in place
so that the QGIS libs can be found. Now do a simple test to see if you can
import the QGIS libs:

```
   from qgis.core import *
   exit()
```


Assuming you get no error messages, you have a functional python command
line environment which you can use to test QGIS functionality with.

## Nose testing tools

### Installing nose

`Nose <http://somethingaboutorange.com/mrl/projects/nose/>`_ is a tool for
automation of running python unit tests. With nose you can run a whole batch
of tests in one go.

With the nosecover plugin you can also generate coverage reports which will
indicate how many lines of your code actually have been tested.

To install these tools, launch your python prompt **as administrator** and then
do:

```
   pip install nose nose-cov
```

### Running tests using nose

Once they are installed, you can run the nose tests from windows by going to
the plugin directory/inasafe-dev folder (in your qgis-python-shell.bat shell
session) and running:

```
   run-tests-win.bat
```

## PEP8 and pylint quality testing tools

To install these tools, launch your python prompt **as administrator** and then
do:

```
   pip install pep8 pylint
```

**Note:** Pep8 is needed for running the full test suite described in the testing section below.


## Developing using PyCharm

**Note:** This is optional - you can use any environment you like for editing
   python, or even a simple text editor.

**Note:** PyCharm is has a FOSS (Free and Open Source Software) version and a professional version.
   They do support the OpenSource Community by providing a "Free Community Edition" of PyCharm 
   (http://www.jetbrains.com/pycharm/) but you need the professional version for remote
   debugging support.

### Download and Install

Download PyCharm from their
`download page <http://www.jetbrains.com/pycharm/download/index.html>`_ and
install it taking all the defaults.
Note that the download is approximately 100 MB.

Once the installation is complete, start PyCharm and accept all the defaults
for the first-run wizard.
You may be prompted to restart pycharm at the end of that process - which you
should do.

### Making PyCharm 'QGIS Aware'

We need to have various environment variables set in the PyCharm context in
a similar way we do with :ref:`windows-commandline_setup`.
Make a copy of your qgis-python,bat batch file and call it qgis-pycharm.bat.
This file will be identical except for the last line which will lauch pycharm:

```
@echo off
call "C:\Program Files\QGIS 2.14\bin\o4w_env.bat"
@echo off
path %OSGEO4W_ROOT%\apps\qgis-ltr\bin;%PATH%
set QGIS_PREFIX_PATH=%OSGEO4W_ROOT:\=/%/apps/qgis-ltr
set GDAL_FILENAME_IS_UTF8=YES
rem Set VSI cache to be used as buffer, see #6448
set VSI_CACHE=TRUE
set VSI_CACHE_SIZE=1000000
set QT_PLUGIN_PATH=%OSGEO4W_ROOT%\apps\qgis-ltr\qtplugins;%OSGEO4W_ROOT%\apps\qt4\plugins
set PYTHONPATH=%PYTHONPATH%;C:\Program Files\QGIS 2.14\apps\qgis-ltr\python;C:\Program Files\QGIS 2.14\apps\qgis-ltr\python\plugins
set PATH=%OSGEO4W_ROOT%\\apps\\qgis-ltr\\bin;%PATH%
SET PYTHONHOME=%OSGEO4W_ROOT%\apps\Python27
@"C:\Program Files (x86)\JetBrains\PyCharm 2016.2.2\bin\pycharm.exe"
```
Now use this PyCharm launcher whenever you need to do development work on
InaSAFE.

**Note:** Right drag the batch file onto your start menu to make an easily
   accessible shortcut to your custom PyCharm launcher.

### Setup InaSAFE project

On the PyCharm welcome screen, choose `Open Directory` and open the
git checkout you made e.g.

```
   <username>\dev\inasafe"
```
Again, note that you should replace **<username>** with the appropriate name
for your user account.

### Verifying that your environment is correct

Open one of the source files that references QGIS e.g. :file:`safe_qgis/widgets/dock.py`
and ensure that the import statements near the top of the file are not underlined in
red. Note that you should wait a few minutes until PyCharm indicates it has completed
updating its indexes in the status bar at the bottom of the PyCharm window.

If the red underline does not disappear, other aspects below may still work fine, but you 
will not have working syntax completion in PyCharm for the QGIS API.

### Running Tests

To run individual tests (or all tests within a package and its subpackages)
simply `right-click` on any package containing test modules
or on an individual test module and choose
`Run Nosetests in ...`.

We also suggest to make a custom configuration so that you can run all tests in the safe package:

![2017-03-05 09_44_26-inasafe - e__dev_python_inasafe - _safe_datastore_test_test_geopackage py -](https://cloud.githubusercontent.com/assets/178003/23585446/78685e3a-0188-11e7-945f-167300d2683c.png)

* **Test**: All in folder
* **Folder**: E:\dev\python\inasafe\safe\ (adjust according to your source path)
* **Inspect only subclasses of unittest.TestCase**: check this option
* **Python Interpreter:** Project Default (make sure it is the one you set up in these notes that points to the QGIS runtime environment)
* **Working directory:** E:\dev\python\inasafe\safe\ (adjust according to your source path)
* **Add content roots to PYTHONPATH**: check this option
* **Add source roots to PYTHONPATH**: check this option


You can easily replicate this approach to create other top level package tests. For example for testing only the GUI package etc.

**Note:** At the time of writing some tests crash the python interpreter when run as the entire suite. We do not currently have a fix for this. As a work around you can run the tests one test package at a time and they should all run successfully.