This page describes how to install nightly builds on your system - typically something only power users and testers would want to do. Please note the caution at the end of this page!

You may also want to read [the experimental builds](Experimental-build-repo) page - it may be more suitable since that repository containts test builds that are not automatically updated.

# Usage procedure:

* Click on ``Plugins -> Manage and Install Plugins`` in the plugin manager
* Click on the ``Settings`` tab on the left of the plugin manager
* Ensure that ``Show also experimental plugins`` is checked in the plugin manager settings
* Scroll down on the settings main content area until you see the `Add`` button - then click the add button
* Set the ``Name`` to ``InaSAFE Nightly``
* Set the ``URL`` to ``http://nightly.inasafe.org/plugins.xml`` - leave all other options in their default state
* Click OK
* Click back on the ``All`` tab on the left
* Search for ``InaSAFE`` in the plugin manager
* You should find a plugin called ``InaSAFE-Nightly`` listed
* Select it and then press ``Install Plugin`` or ``Reinstall Plugin`` if you are trying to update it


# Pictorial overview

![repository details_003](https://cloud.githubusercontent.com/assets/178003/9439462/8e4495cc-4a67-11e5-8609-c0b9b57710da.png)

![plugins settings_004](https://cloud.githubusercontent.com/assets/178003/9439464/94cc03c6-4a67-11e5-852a-95883dbd69fc.png)

![plugins installed 42 _005](https://cloud.githubusercontent.com/assets/178003/9439466/99067804-4a67-11e5-828a-f3207872871d.png)

# Some caveats:

* Currently we are building the test builds nightly (despite the name of this page)
* The version number is not updated with each build
* Since the version number is not updated, you will not receive upgrade notices in the QGIS plugin manager - you should manually remove and reinstall the plugin.


# Warning:

* Ensure that your git checkout is moved aside from your ``{HOME}/.qgis2/python/plugins`` folder before attempting to install the nightly - otherwise it will trash anything that was already in ``{HOME}/.qgis2/python/plugins/inasafe``