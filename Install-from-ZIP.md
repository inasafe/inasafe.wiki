This page describes the procedure for installing a development snapshot from a zip file.

## QGIS 3
1. Download the inasafe zip file. You can get it from one of the release version page in https://github.com/inasafe/inasafe/releases (e.g. https://github.com/inasafe/inasafe/releases/tag/version-5_0_0-alpha-2 for https://github.com/inasafe/inasafe/releases/download/version-5_0_0-alpha-2/inasafe.5.0.0.alpha.zip)
2. Open QGIS 3
3. Go to **Settings** --> **User Profile** --> **Open Active Profile Folder**, it will open file manager in your profile directory. For example in MacOS: `/Users/ismailsunni/Library/Application Support/QGIS/QGIS3/profiles/default`
4. Go to `python` directory, then go to `plugins` directory inside it. You can create if you can't find it.
5. Unzip your inasafe zip file in that directory (e.g. `/Users/ismailsunni/Library/Application Support/QGIS/QGIS3/profiles/default/python/plugins`
6. Restart QGIS 3
7. Open the **Plugins** --> **Manage and Install Plugins**
8. Make sure that InaSAFE is enabled


## QGIS 2
1. Close QGIS if you have it open.
1. Fetch the latest zip file from [the GitHub develop branch](https://github.com/AIFDR/inasafe/archive/develop.zip).
1. Extract the zip file into your QGIS plugins directory.
  * Under Linux this would be ``/home/<your user name>/.qgis2/python/plugins``
  * Under OSX this would be ``/Users/<your user name>/.qgis2/python/plugins``
  * Under Windows this will be in your home directory e.g. ``c:\Documents and Settings\<your user name>\.qgis2\python\plugins``
1. **Important:** Make sure that the zip file is unzipped as a subdirectory i.e. ``...\plugins\inasafe`` and that there are not double subdirectories e.g. ``...\plugins\inasafe\inasafe``
1. Start QGIS again
1. Open the plugin manager
1. In the installed tab, make sure that InaSAFE is enabled

You should now have a running snapshot of the latest InaSAFE code.


**Some notes:** 

* Whilst it is possible that you can have two copies of InaSAFE installed side-by-side (e.g. in ``...\plugins\inasafe`` and ``...\plugins\inasafe-dev``), we recommend that **do not do this** and rather move/remove any other InaSAFE plugins directories from the plugins folder because it is possible that two copies may cause conflicts.
* Also please note that although we try very hard to keep the code in the develop branch stable and usable, there may be occasions where the code is broken due to ongoing development work.
* The zip archives represent a snapshot of the code at the tip of the chosen code branch. So this means that you cannot use the extracted zip as a Git repository and apply e.g. pull requests to it.