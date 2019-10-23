# Development under OSX

In this document we will walk you through the different activities you will need to do as an OSX developer wishing to work on the InaSAFE codebase.

## Installation of version control tools

### Setup Git for OSX

To check out the code for development, you first need to install a git client.

**Option 1:**

You can get detailed instructions including a native OSX client here:
https://help.github.com/articles/set-up-git#platform-mac


**Option 2:**

More simply, on Yosemite or newer versions of OSX, just type ``git`` in a console window and you will be prompted to install xcode (which will provide git and other useful developer tools).

## Check out the code and the test data

In this section we actually check out the source code and the test data using the tools we installed above.

### Clone the code repository

First open a bash prompt. The repository can now be cloned by issuing the
commands listed below.


```bash
   cd ~
   mkdir -p .qgis2/python/plugins
   cd .qgis2/python/plugins/
   git clone --recursive https://<your username>@github.com/inasafe/inasafe.git inasafe-dev
```

**Note**: The items in angle brackets above should be replaced with your personal details as required.

When the final command above runs, you should see something like this in the console when the clone process is completed::

```bash
   $ git clone --recursive git://github.com/inasafe/inasafe.git inasafe-dev
   Cloning into 'inasafe'...
   remote: Counting objects: 5002, done.
   remote: Compressing objects: 100% (1526/1526), done.
   remote: Total 5002 (delta 3505), reused 4835 (delta 3338)
   Receiving objects: 100% (5002/5002), 2.38 MiB | 7 KiB/s, done.
   Resolving deltas: 100% (3505/3505), done.
```

We use git submodule to manage extra package like safe_extras/parameters since 2 November 2016. So, you need to do more command to get the update for the subpackages by doing this if  you do not put `--recursive` when do the cloning.

```bash
   git submodule init
   git submodule update
```

### Checkout the test data

The repository can now be cloned by issuing the commands listed below.

```bash
   cd  ~/.qgis2/python/plugins/
   git clone https://<your username>@github.com/inasafe/inasafe_data.git inasafe_data
```

**Note:** The items in angle brackets above should be replaced with your personal details as required.

When the final command above runs, you should see something like this in the console when the clone process is completed

```bash
   $ git clone git://timlinux@github.com/inasafe/inasafe_data.git inasafe_data
   Cloning into 'inasafe_data'...
   remote: Counting objects: 5002, done.
   remote: Compressing objects: 100% (1526/1526), done.
   remote: Total 5002 (delta 3505), reused 4835 (delta 3338)
   Receiving objects: 100% (5002/5002), 2.38 MiB | 7 KiB/s, done.
   Resolving deltas: 100% (3505/3505), done.

```

## Install QGIS

Download the latest stable QGIS installer by carefully following the instructions at http://www.qgis.org/en/site/forusers/download.html

After opening QGIS you need to enable the plugin from the plugin menu by doing
``Plugins --> Manage Plugins`` and then search for the InaSAFE plugin in the list and enable it.

## OSX Caveats

Our primary development platform is Linux (specifically Ubuntu Linux). Some
features of the development environment - particularly the **Make** tools do not
run on OSX without first installing XCode and the XCode command line tools. Even with
make installed the OSX environment does not yes have feature parity with the
Linux platform.

## Command line environment setup

A command line environment is useful for running unit tests and for developing and testing standalone scripts written to use the |project_name| libraries. Under OSX you need to ensure that your environment is properly configured in order to find QGIS and its libraries.

We have provided scripts that do this as `run-make-osx.sh``,
``run-test-osx.sh`` and ``run-env-osx.sh``.

**Note:** These scripts may need some adjustment if you are using newer versions of GDAL.

The first two scripts mentioned above can be used to run make commands (e.g.
```./runmake-osx.sh pylint``` will do the pylint checks). The last script can be
used to add the QGIS options needed to use QGIS python bindings to your python path
like this

```
    source run-env-osx.sh
```

Which should produce output like this:


```
    QGIS PATH: /Applications/QGIS.app/Contents/MacOS
    PYTHON PATH: :/Applications/QGIS.app/Contents/Resources/python:/Library/Frameworks/
    GDAL.framework/Versions/Current/Python/2.7/site-packages
```

### Verifying your system path

To verify your path, launch your python shell (by typing ```python``` at the prompt).
Now enter the follow simple script which will do a simple test to see if you can import
the QGIS libs:

```
   from qgis.core import *
   exit()
```

Assuming you get no error messages, you have a functional python command line environment which you can use to test QGIS functionality with.

## Nose testing tools

## Installing pip

Use easy setup to install pip (assuming it is not already present):

```
   sudo easy_install pip
```


## Installing nose

Nose is a tool for automation of running python unit tests. With nose you can run a whole batch of tests in one go. With the nosecover plugin you can also generate coverage reports which will indicate how many lines of your code actually have been
tested.

To install these tools do:

```bash
   sudo pip install nose nose-cov
```

**Note:** This is not needed if using the PyCharm IDE (see below).

## Running tests using nose

Once they are installed, you can run the nose tests from OSX by going to the plugin directory/inasafe-dev folder and running:

```
   ./run-test-osx.sh
```

**Note**:: The tests do not all run successfully on OSX yet - we are working to remedy this.

# PyCharm Setup

[PyCharm](http://www.jetbrains.com/pycharm/) is our preferred and supported IDE for InaSAFE. Although the software is not free, as |project_name| is an open source project, InaSAFE developers may use PyCharm without charge - please contact the project team for details on how to activate your copy.

To set up PyCharm on OSX you should first download and install your copy as per the instructions on the PyCharm web site as linked in the paragraph above. After PyCharm is installed (you will need to install a JDK too - PyCharm will direct you to install it with an appropriate link).

**Note:** We do not store the PyCharm .idea directory in the source of InaSAFE, so make sure to set your git rules to **ignore** it. After installing PyCharm, open it and open the InaSAFE checkout folder. 

1) Create a new python environment profile in Preferences --> Project Interpreter --> Python Interpreters called ``Python with QGIS libs`` and add the following paths to it::

```
/Applications/QGIS.app/Contents/Resources/python
# Needed for processing framework imports
/Applications/QGIS.app/Contents/Resources/python/plugins/
# Obsolete I think:
#path to your inasafe checkout/third_party
```

2) Edit your unittest defaults and ensure the key / value pairs below are added:

``Run --> Edit Configurations --> Defaults --> Python Tests --> Unit tests`` then
and click the ellipses (...) next to ``Environment Variables`` set these options:

```
QGIS_PREFIX_PATH : /Applications/QGIS.app/Contents/MacOS
# Obselete I think
PYTHONPATH : $PYTHONPATH:/Applications/QGIS.app/Contents/Resources/python:/Applications/QGIS.app/Contents/Resources/python/plugins/
# Not needed I think
#QGIS_PATH : /Applications/QGIS.app
# To fix Qt Plugin bug
QT_QPA_PLATFORM_PLUGIN_PATH: /Applications/QGIS.app/Contents/Plugins
```

### Known Issue
Since the mac package doesnt put the test module in the QGIS.app bundle we can't run test that uses `QtTest`. You will get `ImportError: No module named QtTest` for running it.