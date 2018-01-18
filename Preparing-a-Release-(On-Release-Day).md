This document outlines the steps that need to be carried out in order to issue a new release of the InaSAFE plugin. The steps can be outlined as follows and are described in detail below:

1. Identify what version number the new release will be assigned, and make sure the `metadata.txt` and `safe/definitions/versions.py` use the new release version. Set the status to `final`. Fix the related unit test written in comments.
2. Make sure the dependencies and their version is correct.
2. Make sure all blockers and regression issues are fixed / closed.
3. Make sure all the unit test is passing
   1. It will also check the Flake8
   2. Check the coverage, by running it in PyCharm
4. Make sure all strings are translated and compiled.
   1. Run `make docker-update-translation-strings` to update the string.
   2. Run `make docker-test-translation` to see how many untranslated strings.
   3. Run `make docker-compile-translation-strings` to compile the string so that the InaSAFE can use the translation.
   4. Run `tx pull -a -f` to get translation from transifex
   5. Those commands above need a docker and transifex client, please check the [Internationalisation](https://github.com/inasafe/inasafe/wiki/Internationalisation)
5. Prepare user-friendly changelog in `metadata.txt`
6. Create git changelog by running `./scripts/update-changelog.sh`
7. Create a release package, run `./scripts/release.sh`
8. Test the created package and the windows installer, make sure they work.
9. Tag the release by running `make tag [New Version]`, and push it to Github.
10. Create a release page in Github, with the tag that's just created (https://github.com/inasafe/inasafe/tags)
   1. Put the same changelog from the `metadata.txt` on the release page.
   2. Upload the zip and the Windows installer
   3. Save it but don't publish it.
11. Upload the package to http://plugins.qgis.org as a new version.
   1. Put the same changelog from the `metadata.txt` for the changelog
   2. Save it, but un-released immediately (since we need an approval first)
12. Upload InaSAFE to PyPi (need to [upload parameters](https://github.com/inasafe/parameters/wiki/Releasing-New-Version-(to-PyPi-and-Github)) also if it's updated)
13. Make announcements and press releases as needed.