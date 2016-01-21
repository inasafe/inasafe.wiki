How to set up QGIS to use InaSAFE experimental builds

## **Note:** Experimental builds are currently disabled - please use the **[Nightly Builds](Nightly Builds)**.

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

**See also [Nightly Builds](Nightly Builds)**