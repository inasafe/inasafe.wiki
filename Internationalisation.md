# Internationalisation Support

## Prerequisites

These make commands are only available for linux development environment. So, if you want to do ```make compile-translation-strings``` or ```make update-translation-strings```, make sure you follow [Development on Linux](https://github.com/AIFDR/inasafe/wiki/Development-on-Linux). In addition you should also have qt4-linguist-tool installed. Execute:

```
sudo apt-get install qt4-linguist-tools
```

You can also use this docker image: [Docker Translation](https://hub.docker.com/r/ismailsunni/docker-translation/) that contains all the dependencies. There are some Make command that using this image.

## Mark String for Translation

The translation system works differently for different parts of the project:

* Strings that appear in the InaSAFE graphical user interface (safe/gui). These include buttons, help strings, menu items etc.
* Strings that appear in the Python code which constitutes the rest of InaSAFE including the impact functions.
* Strings that appear in data and keywords used by InaSAFE.

Flagging strings for translation is done differently for these three cases
and are treated separately in the next sections.
However, making and deploying the translations is unified and takes care of
all aspects and is described in section "Make translations" below.

### Translation of strings in the gui module

* Classes and anonymous functions that do not inherit from the class QObject should use the format `tr('InaSAFE', 'Translations loaded')`. Whereas `tr` is imported from `from safe.utilities.i18n import tr`
* Classes that inherit from QObject should use the form `self.tr('foo')`
* String replacement arguments should be provided using the QString `arg` method. Example: `self.tr('Error: %1').arg(message)`
* String that comes from .ui file from QtCreator should be marked as translatable.
* Avoid to put long string in the .ui file since it will put html tag around it, and more dificult to translate.


### Translation of strings *not* in the gui such as impact functions

* Import the `tr` method from `safe/utilities/i18n.py`. 

* All strings should be wrapped using the `tr` method and use arguments formating e.g::
  
  ```
  tr('{hazard_name} on {exposure_name} Classifications').format(
       hazard_name=hazard['name'],
       exposure_name=exposure['name'])
  ```
  Make sure the `tr` is not covering the `format` function. See the above example.

* The library will use at run-time the :samp:`LANG` environment variable which
  should be set to the iso code e.g. 'id' for 'Indonesia' of the Locale
  you wish to use.
  This is done automatically for you by the QGIS Plugin,
  but if you are using the InaSAFE library in another context,
  be sure to set it before using any library functions if you want them to
  return translated strings e.g.::

      os.environ['LANG'] = 'id'
      # do stuff with InaSAFE lib

### Translation of strings that appear at runtime

This applies e.g. to titles of layers or attribute names in data.
The translation system works by scanning the Python code for strings marked
as described above.
However, it has know way of knowing about titles of layers or names that
appear in datasets processed by InaSAFE.
However, if such names are known a-priori they can be made visible to the
translation system as follows:

* Edit the file `safe/common/dynamic_translations.py` then add the English string inside `dynamic_translation` method. For example: `tr('college')`
* Update the translation strings as described in the section below

### Translation Workflow

When new strings have been added as described above the procedure to
translate them is (example is given for LANG=id):

* run `make update-translation-strings` to collect all strings marked for translation
* Using either an editor or the tool Qt Linguist or Transifex provide translations in the
  file: i18n/inasafe_id.ts (This is for Bahasa Indonesia translation, you can add another one).
* run `make compile-translation-strings` to make the translations available to InaSAFE

### Adding a new language

To add a new language, edit the `Makefile` file and append the new
locale to LOCALE variable.
For example, to add South African english as a new locale,
change this section::

    # LOCALES = space delimited list of iso codes to generate po files for
    # Please do not remove en here
    LOCALES = en id

By adding the local identified 'af'
`    LOCALES = en id af`

Save and close the Makefile.
Next you need to create the initial translation stringlist for that locale.
After the inital creation of your .ts files using the above commands,
you can update them anytime the strings in the library have been changed by
doing
::

   make update-translation-strings

to generate  Qt Linguist .ts files under `i18n` directory.

.. note:: Don't forget to ``git add`` the new files to place them under version
    control.

After that open file `scripts/create_pro_file.sh` to add the new language to be compiled. In the bottom part of the file you find::

    echo "
    TRANSLATIONS = i18n/inasafe_id.ts \\
                   i18n/inasafe_fr.ts"  >> ${PRO_FILE}

Edit add i18n/inasafe_af.ts to the line::

    echo "
    TRANSLATIONS = i18n/inasafe_id.ts \\
                   i18n/inasafe_fr.ts \\
                   i18n/inasafe_af.ts"  >> ${PRO_FILE}

By doing this, the translation for the new language will be compiled and will appear when we use the localization.

## Transifex

### Initial setup

Things you need to do once per Client Computer:

* Create a Transifex account on http://www.transifex.com
* `sudo pip install transifex-client`
* go to `/tmp` and run `tx init` to create your `.transifexrc` file
* go back to your `inasafe-dev` folder

Your `.transifexrc` should follow this template : 
```
[https://www.transifex.com]
hostname = https://www.transifex.com
password = XXXXXXX
token =
username = YYYYYYYY
```

Transifex calls files 'resources' and each resource you upload can be
translated into any of the locales you have set up in transifex.
Currently, InaSAFE only have one resource under i18n directory. It's a Qt based .ts file.

The methodology for creation of these resources can be reviewed in `scripts/create-transifex-resources.sh`.

.. Note:: You do not need to run this script as it is a once-off activity per
   project.

This script basically does this:

* adds a translation source for each locale (determined by different file under 18n directory)
  for each resource
* pushes the resources and their translation files to transifex

### Pulling and pushing changes from transifex

A typical session to pull update and then push strings to transifex looks like
this
::

    tx pull -a -f
    make update-translation-strings
    git add i18n
    git commit -m "Translation file updates" -a
    tx push -t -s -l id


Which pushes the Indonesian updated translations files to transifex at the end
ready for further input from translators.

### Pushing individual files

You can also push individual files like this
::

    tx push -s -l id -r inasafe-develop.safe_qgis

that will push the source (-s) for language (-l) id for the resource (-r)
safe up to the transifex web server.

Note: In most cases you will want to do a source only push to avoid overwriting ongoing translation work on the transifex server.

Or like this (pushing translation too)
::

    tx push -s -t -l id -r inasafe-develop.safe_qgis

that will push the source (-s) and translation file (-t) for language (-l) id
for the resource (-r) safe up to the transifex web server.

### Pulling individual files

You can pull individual translations from transifex to incorporate them into
your local code tree.::

    tx pull -l id -r inasafe-develop.safe_qgis

Notice that there is no (-s) option for pull - you can only get the translation.

## QtLinguist
Beside Transifex we can also translate by using QtLinguist. This free, open source application can be downloaded and used to translate Qt translation files offline.

## Preparing for a release

As developer, before a release you should do:

* Run `make update-translation-strings` to update the translation files.
* Upload the translation strings to transifex.
* Instruct your translators to open the .ts file for their locale with
  QtLinguist (by downloading from transifex), or to use the online tools
  transifex provides.
* Commit the returned file from the translator when all strings have been
  translated by downloading it from transifex and replacing the file in the
  source tree.
* Run `make compile-translation-strings` to create binary loadable
  translations (.qm files).
* Ensure the .qm files are distributed with the release (the .ts files do not
  need to be released).

Note:
- `make update-translation-strings` is non destructive. That is, you can safely run it as many times as you like, new strings will be added to it, deprecated strings will be left in place and already translated strings will remain translated.
- These commands are tested in Ubuntu only.