How to set up QGIS to use InaSAFE experimental builds

Our experimental builds are provided at

```
http://experimental.inasafe.org
```

To enable experimental builds do the following:

* ``Open QGIS``
* ``Plugins menu -> Manage and Install Plugins``
* Click on ``settings`` tab on the left
* Check ``Show also experimental builds``
* If needed, resize the plugins dialog a little so that you can see the ``Add | Edit | Delete`` buttons at the bottom
* Click on ``Add ...``
* Set the Name to : ``InaSAFE Experimental``
* Set the URL to ``http://experimental.inasafe.org/plugins.xml``
* Click ``OK`` to save the new repository definition
* Click on the ``All`` tab on the left
* Type ``InaSAFE``
* Disable any InaSAFE plugins that may already be loaded
* Enable the ``InaSAFE-Test`` plugin

I recommend restarting QGIS after switching to the experimental build plugin.

This page describes how to install nightly builds on your system - typically something only power users and testers would want to do. Please note the caution at the end of this page!


# Pictorial overview

![repository details_003](https://cloud.githubusercontent.com/assets/178003/9439462/8e4495cc-4a67-11e5-8609-c0b9b57710da.png)

![plugins settings_004](https://cloud.githubusercontent.com/assets/178003/9439464/94cc03c6-4a67-11e5-852a-95883dbd69fc.png)

![plugins installed 42 _005](https://cloud.githubusercontent.com/assets/178003/9439466/99067804-4a67-11e5-828a-f3207872871d.png)

# Some caveats:

* Currently we are building the experimental builds nightly
* The version number is not updated with each build
* Since the version number is not updated, you will not receive upgrade notices in the QGIS plugin manager - you should manually remove and reinstall the plugin.


# Warning:

* Ensure that your git checkout is moved aside from your ``{HOME}/.qgis2/python/plugins`` folder before attempting to install the nightly - otherwise it will trash anything that was already in ``{HOME}/.qgis2/python/plugins/inasafe``

**See also [Nightly Builds](Nightly Builds)**