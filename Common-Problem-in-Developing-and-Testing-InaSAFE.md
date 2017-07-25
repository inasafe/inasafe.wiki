# Common Problem in Developing and Testing InaSAFE
## Can not load plugin after switching branch (can not import name)
### Problem
After switching branch (e.g. develop to master, or vice versa), you can not load InaSAFE in QGIS and get something like this:
```
Couldn't load plugin inasafe due to an error when calling its classFactory() method 

ImportError: cannot import name global_default_attribute 
Traceback (most recent call last):
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 306, in startPlugin
    plugins[packageName] = package.classFactory(iface)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/__init__.py", line 86, in classFactory
    from safe.plugin import Plugin
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/plugin.py", line 54, in 
    from safe.impact_functions.loader import register_impact_functions
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/impact_functions/loader.py", line 4, in 
    from safe.impact_functions.earthquake.earthquake_building\
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/impact_functions/earthquake/earthquake_building/impact_function.py", line 18, in 
    from safe.impact_functions.bases.continuous_rh_classified_ve import \
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/impact_functions/bases/continuous_rh_classified_ve.py", line 8, in 
    from safe.impact_functions.base import ImpactFunction
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/impact_functions/base.py", line 30, in 
    from safe.impact_statistics.aggregator import Aggregator
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/impact_statistics/aggregator.py", line 62, in 
    from safe.definitions import global_default_attribute, do_not_use_attribute
ImportError: cannot import name global_default_attribute
```
### Explanation
QGIS uses compiled python files (.pyc) for the plugin. When we switched branch, the .pyc files are not updated. If there is a difference in two branch (e.g. a global_default_attribute variable is deleted in the above example), you will not able to load InaSAFE in QGIS.

### Solution
Remove the compiled python files. Run this command in terminal or command prompt inside InaSAFE directory.

On UNIX (OSX, Ubuntu):
`find . -name \*.pyc -delete`

On Windows:
`del /S *.pyc`

## Can not load plugin after switching branch (ImportError: No module named parameters)
### Problem
After switching branch (e.g. from master (before 4.0) to develop (after 4.X)), you can not load InaSAFE in QGIS and get something like this:
```
Couldn't load plugin inasafe due to an error when calling its classFactory() method 

ImportError: No module named parameters.float_parameter 
Traceback (most recent call last):
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 306, in startPlugin
    plugins[packageName] = package.classFactory(iface)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/__init__.py", line 86, in classFactory
    from safe.plugin import Plugin
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/plugin.py", line 38, in 
    from safe.utilities.gis import is_raster_layer
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/utilities/gis.py", line 19, in 
    from safe.utilities.utilities import LOGGER
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/utilities/utilities.py", line 27, in 
    from safe.definitions.versions import inasafe_keyword_version, \
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/definitions/__init__.py", line 15, in 
    from safe.definitions.exposure import *
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/definitions/exposure.py", line 8, in 
    from safe.definitions.fields import (
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/definitions/fields.py", line 1203, in 
    from safe.definitions.minimum_needs import minimum_needs_fields  # noqa
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/definitions/minimum_needs.py", line 7, in 
    from safe.common.parameters.resource_parameter import ResourceParameter
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
  File "/Users/ismailsunni/.qgis2/python/plugins/inasafe/safe/common/parameters/resource_parameter.py", line 13, in 
    from safe_extras.parameters.float_parameter import FloatParameter
  File "/Applications/QGIS.app/Contents/MacOS/../Resources/python/qgis/utils.py", line 572, in _import
    mod = _builtin_import(name, globals, locals, fromlist, level)
ImportError: No module named parameters.float_parameter
```

### Explanations
We use `git submodule` for including some library or repository in InaSAFE V4. You will get this error when you do not have the same state for the `submodule`.

### Solutions
Run these commands inside InaSAFE directory:

`git submodule init`  # Once time only

`git submodule update`  # When you get this error

## Can not switch branch
### Problem
When you switch branch (e.g. from develop (After 4.0) to master (before 4.0)), git complains like this:
```
estragon:inasafe-dev ismailsunni$ git checkout inasafe/master 
error: The following untracked working tree files would be overwritten by checkout:
	safe_extras/parameters/.gitignore
	safe_extras/parameters/README.md
	safe_extras/parameters/__init__.py
	safe_extras/parameters/boolean_parameter.py
	safe_extras/parameters/collection_parameter.py
	safe_extras/parameters/dict_parameter.py
	safe_extras/parameters/float_parameter.py
	safe_extras/parameters/generic_parameter.py
	safe_extras/parameters/group_parameter.py
	safe_extras/parameters/html_widgets/__init__.py
	safe_extras/parameters/input_list_parameter.py
	safe_extras/parameters/integer_parameter.py
	safe_extras/parameters/list_parameter.py
	safe_extras/parameters/metadata.py
	safe_extras/parameters/numeric_parameter.py
	safe_extras/parameters/parameter_exceptions.py
	safe_extras/parameters/qt_widgets/__init__.py
	safe_extras/parameters/qt_widgets/boolean_parameter_widget.py
	safe_extras/parameters/qt_widgets/dict_parameter_widget.py
	safe_extras/parameters/qt_widgets/float_parameter_widget.py
	safe_extras/parameters/qt_widgets/generic_parameter_widget.py
	safe_extras/parameters/qt_widgets/group_parameter_widget.py
	safe_extras/parameters/qt_widgets/input_list_parameter_widget.py
	safe_extras/parameters/qt_widgets/integer_parameter_widget.py
	safe_extras/parameters/qt_widgets/list_parameter_widget.py
	safe_extras/parameters/qt_widgets/numeric_parameter_widget.py
	safe_extras/parameters/qt_widgets/parameter_container.py
	safe_extras/parameters/qt_widgets/qt4_parameter_factory.py
	safe_extras/parameters/qt_widgets/string_parameter_widget.py
	safe_extras/parameters/qt_widgets/text_parameter_widget.py
	safe_extras/parameters/registry.py
	safe_extras/parameters/string_parameter.py
	safe_extras/parameters/text_parameter.py
	safe_extras/parameters/unit.py
Please move or remove them before you switch branches.
Aborting
```

### Explanations
We use git submodule in InaSAFE version 4. When you switch from branch that uses submodule to non-submodule one, but they are in the same directory, git will complains. In the example above, it's `safe_extras/parameters`

### Solutions
Delete the content of the directory. By running this command inside InaSAFE directory.
In Unix:

```rm -rf safe_extras/parameters/```

In Windows:

```rmdir safe_extras/parameters/```

## QPyNullVariant
### Problem
There is some frequent problem after developing new feature, error when adding `QPyNullVariant` with integer / float.
### Explanations
In QGIS, there is null value, it is the `QPyNullVariant`. One should check that his code work with dataset that has null value.
### Solutions 
Add validation for `QPyNullVariant`. Example:
```
from PyQt4.QtCore import QPyNullVariant

if isinstance(value, QPyNullVariant):
    value = 0
```