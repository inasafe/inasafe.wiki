This document outlines the steps that need to be carried out in order to issue a new release of the InaSAFE plugin. The steps can be outlined as follows and are described in detail below:

1. Identify what version number the new release will be assigned, and make sure the `metadata.txt` and `safe/definitions/versions.py` use the new release version. Set the status to `final`. Fix the related unit test written in comments.
2. Make sure the dependencies and their versions are correct.
3. Make sure all blockers and regression issues are fixed/closed.
4. Make sure all the unit test is passing.
   1. It will also check the Flake8
   2. Check the coverage, by running it in PyCharm
5. Make sure all strings are translated and compiled.
   1. Run `make docker-update-translation-strings` to update the string.
   2. Run `make docker-test-translation` to see how many untranslated strings.
   3. Run `make docker-compile-translation-strings` to compile the string so that the InaSAFE can use the translation.
   4. Run `tx pull -a -f` to get the translation from transifex
   5. Those commands above need a docker and transifex client, please check the [Internationalisation](https://github.com/inasafe/inasafe/wiki/Internationalisation)
6. Prepare user-friendly changelog in `metadata.txt`
7. Create git changelog by running `./scripts/update-changelog.sh`
8. Create a release package, run `./scripts/release.sh`
9. Test the created package and the windows installer, make sure they work.
10. Tag the release by running `make tag`, follow the instruction from the command's output, and push it to Github.
11. Create a release page in Github, with the tag that's just created (https://github.com/inasafe/inasafe/tags).
    1. Put the same changelog from the `metadata.txt` on the release page.
    2. Upload the zip and the Windows installer
    3. Save it but don't publish it.
12. Upload the package to http://plugins.qgis.org as a new version.
    1. Put the same changelog from the `metadata.txt` for the changelog
    2. Save it, but un-released immediately (since we need an approval first)
13. Run `python setup.py sdist upload` to upload to PyPi (registration is needed, read [here](https://marthall.github.io/blog/how-to-package-a-python-app/) for more explanation)
14. Generate manual for live help, see [here](https://github.com/inasafe/inasafe/wiki/Updating-manual-inasafe-org) for more information.
15. Make announcements and press releases as needed.

Note:
1. All commands are run from the InaSAFE root directory