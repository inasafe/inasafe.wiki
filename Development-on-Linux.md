# Development under Gnu/Linux

InaSAFE is written in python and runs as a plugin in QGIS.
## Manual Installation Guide - Linux (Debian based) with QGIS 3

1. Install QGIS 3.2 or later ([Install QGIS on Debian-Ubuntu](https://qgis.org/en/site/forusers/alldownloads.html#debian-ubuntu))
2. Checkout InaSAFE source code to your preferable directory (e.g. `/home/ismailsunni/dev/python/`) by running this command in your directory: `git clone --recursive https://github.com/inasafe/inasafe.git`
3. Make a symbolic link to your QGIS profile's python plugin directory. Your profile plugin should be in this location: `/home/[USER]/.local/share/QGIS/QGIS3/profiles/[PROFILE_NAME]/python/plugins` for example `/home/ismailsunni/.local/share/QGIS/QGIS3/profiles/default/python/plugins`. You can do it by running this command:`ln -s ~/dev/python/inasafe ~/.local/share/QGIS/QGIS3/profiles/default/python/plugins`. If the destination directory is not found, you can create it manually.
4. Open QGIS, and see that InaSAFE is already installed. If not, go to the Plugin Manager, and enable it.

## Setup PyCharm for IDE
### Python Interpreter
1. Install PyCharm Community or Professional version ([Download PyCharm](https://www.jetbrains.com/pycharm/download/#section=linux). You can use another IDE if you want. The setup probably similar.
2. Open InaSAFE from your PyCharm
3. Open Python Interpreter setting for you InaSAFE Project, from `File-->Settings-->Project-->Project Interpreter`
4. Add new project interpreter by clicking the gear button, click Add from the pop-up, then choose `System Interpreter` in the left tab.
5. Set interpreter to `/usr/bin/python3.6`, click Ok
6. Add path by clicking the gear button, then click Show All. It will open new window
7. Choose your interpreter then click the `path` button (the bottom one).
8. Add these path to it:
   - `/usr/share/qgis/python`
   - `/usr/share/qgis/python/plugins`
   - [Your InaSAFE directory], e.g. `/home/ismailsunni/dev/python/inasafe`
   - [Your safe_extras directory], e.g. `/home/ismailsunni/dev/python/inasafe/safe_extras` (probably not needed).
9. Click Ok
10. Make sure `Unittests` is the default test runner. Find it on `Tool-->Python Integrated Tools-->Testing`
11. Click Apply then Ok in the main settings window
12. You should be able to have auto-complete for the IDE on this step.

### Run Unit test configuration
1. Open Run/Debug Configuration (in a drop down in the top right part of the window)
2. Go to `Templates --> Python Tests --> Unittest`
3. Add environment variable `QGIS_PREFIX_PATH` with value `/usr`
4. Make sure the python interpreter is your chosen one.
5. Click Apply and Ok.
6. You should be able to run a unittest on this step, by right clicking a unit test, and run.

## Notes
- Plugin Reloader may not work for InaSAFE. It's suggested to restart QGIS after modifying the code.
- PyCharm CE is free, but it has fewer feature compared to the Professional one. For me (Ismail) the missing important feature is the remote debugger.


***

### The manual after this sentence may be outdated, but you may use it for a reference

***



### QGIS installed in a non-standard location

For running unit tests that need QGIS, you may need to adjust *PYTHONPATH* and
*QGIS_PREFIX_PATH* if QGIS is running in a non standard location. For example
with QGIS built from source into /usr/local (and python bindings global install
option disabled), you could run these commands (or add them to your ~/
.bashrc)::
```
   export QGIS_PREFIX_PATH=/usr/local
   export PYTHONPATH=$PYTHONPATH:/usr/local/share/qgis/python/
```
.. note:: The above can be set within Eclipse's project properties if you are
    running your tests using the PyDev IDE environment. We also provide an
    example helper script ``run-env-linux.sh`` that you can use to set up your
    environment (it will work with the fabgis install described above). To
    use it do ``source run-env-linux.sh`` after which make targets etc. should
    work.

Adding InaSAFE to your python path:
..........................................

Lastly, you should add the |project_name| plugin folder to your PYTHONPATH so
that package and module paths can be resolved correctly. E.g::

   export PYTHONPATH=$PYTHONPATH:${HOME}/.qgis2/python/plugins/inasafe-dev

Once again you could add this to your .bashrc or set it in Eclipse for
convenience if needed.

.. _running-tests-label:

Running tests
.............

You can run all tests (which includes code coverage reports and other
diagnostics) by doing this within the |project_name| plugin folder::

   source run-env-linux.sh     (optional, depends on your setup)
   make test

You can also run individual tests using nose. For example to run the
safe_qgis tools tests you would do::

   nosetests -v safe_qgis.tools.test


If you wish to run tests under xvfb (a virtual framebuffer), you can do::

    sudo apt-get install xvfb

To run tests under xvfb you can now do::

    xvfb-run --server-args="-screen 0, 1024x768x24" make guitest

Achievements
............

.. note:: This is optional and thus not hard coded into the Makefile.

Optionally you can enable nose achievments which is a motivational
tool that gives you little achievement awards based on your test
results::

   sudo pip install git+git://github.com/exogen/nose-achievements.git

Now create this file in the root of your |project_name| git checkout
:file:`setup.cfg`::

   [nosetests]
   with-achievements=1

When you run tests occasionally achievements will be displayed
to you at the end of the test run. See the achievements home page
at http://exogen.github.com/nose-achievements/.

Developing using Eclipse (Linux)
--------------------------------
.. note:: This is optional - you can use any environment you like for editing
   python, or even a simple text editor.

.. warning:: This section of the documentation is no longer maintained -
    we recommend using PyCharm Professional rather. We have a project wide
    license for PyCharm Professional so please contact us if you need it.

If you wish to use an IDE for development, please refer to
`this article <http://linfiniti.com/2011/12/remote-debugging-qgis-python-plugins-with-pydev/>`_
for detailed information on how to get the basic Eclipse with PyDev setup.

Creating a project
..................

The procedure for doing this is to do:
:menuselection:`File --> New --> Project...` and
then from the resulting dialog do :menuselection:`PyDev --> PyDev Project`.

In the resulting project dialog, set the following details:

* :guilabel:`Project name:` : :kbd:`inasafe`
* :guilabel:`Use default` : :kbd:`uncheck`
* :guilabel:`(linux) Directory` :
  :kbd:`/home/<your user name>/.qgis2/python/plugins/inasafe/`
* :guilabel:`(windows) Directory` :
  :kbd:`/home/<your user name>/.qgis2/python/plugins/inasafe/`
* :guilabel:`Choose project type` : :kbd:`Python`
* :guilabel:`Grammar Version` : :kbd:`2.7`
* :guilabel:`Add project directory to PYTHONPATH?` : :kbd:`check`

At this point you should click the link entitled 'Please configure an
interpreter in related preferences before continuing.' And on the resulting
dialog do:

* :guilabel:`Python Interpreters: New...` : :kbd:`click this button`

In the dialog that appears do:

* :guilabel:`Interpreter Name` : :kbd:`System Python 2.7`
* :guilabel:`Interpreter Executable` : :kbd:`/usr/bin/python`
* :guilabel:`OK Button` : :kbd:`click this button`

Another dialog will appear. Tick the first entry in the list that points to
your::

   ~/.eclipse/org.eclipse.platform_3.7.0_155965261/plugins/org.python.pydev_2.3.0.2011121518/

(or simply click the 'Select All' button)

* :guilabel:`OK Button` : :kbd:`click this button`

You will be returned to the Python Interpreters list and should see an entry
for System Python 2.7 listed there. Now do in the *Libraries* tab:

* :guilabel:`Finish` : :kbd:`click this button`

Remote Debugging with Eclipse
.............................

For remote debugging, you should add pydevd to your PYTHONPATH before
starting *QGIS* for example (you will need to adjust these paths to match
your system)::

  export PYTHONPATH=$PYTHONPATH:/home/timlinux/.eclipse/org.eclipse.platform_3.7.0_155965261/plugins/org.python.pydev.debug_2.3.0.2011121518/pysrc/

.. note::

   If you are running with remote debugging enabled, be sure to start the
   PyDev debug server first before launching the |project_name| QGIS plugin
   otherwise QGIS will likely crash when it can't find the debug server.

You will need to ensure that the PYTHONPATH containing your pydev package
folder is set before you launch QGIS - for example by adding the above line
to your ~/.bashrc or by making a small batch file containing the above export
and then sourcing the file before launching QGIS e.g.::

    source riab_paths.sh
    /usr/local/bin/qgis

Running Unit tests from the IDE
...............................

Python has very good integrated support for unit testing. The first thing you
should do after setting up the IDE project is to run the tests. You can run
tests in the following ways:

* For the entire |project_name| package
* For individual sub packages (e.g. engine, gui, storage, impact_functions)
* for an individual test module within a package
* for an class within a test module
* for an individual method within a test class

You can view these individual entities by browsing and expanding nodes in the
project panel in the left of the IDE.

.. note:: If you run the test suite for the entire |project_name| package, it
    will mistakenly treat the sphinx documentation conf.py (docs.source.conf)
    as a test and fail for that test. This is 'normal' and can be ignored.