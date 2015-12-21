# Translation Workflow

In InaSAFE beside we have two branches for developing (`develop` and `master`), we also have `translation` branch to update the string translation. Below the diagram how we do the translation.

![](https://files.gitter.im/inasafe/inasafe/A8Up/Screen-Shot-2015-11-26-at-10.42.10.png)

1. After we finished developing new feature (feature freeze) we will have `string freeze` to minimize the number of changing string before the release. When we have `string freeze` we will update the `translation` branch from develop.
2. From `translation` branch, we update the strings, and then push to transifex.
3. After the translator finished the translation, we will pull it to `translation` branch, compile the strings, make sure there is no untranslated string, and finally make a Pull Request to `develop` branch.
4. If somehow there is last minutes string changes, we need to update `translation` branch from `develop` and re-do all steps in step 2 and 3.
5. After everything is ok, we merge the pull request from `translation` branch. And released the new version. We also update the `master` branch to `develop` (based on gitflow). This time, `master` branch will have the same strings as in `translation` branch.
6. If there is a hot fix, it will be merge to `master` branch. We will need to check if there is new untranslated strings.
7. If there is untranslated string, we will update `translation` branch from `master` and do the routine in step 2 and 3.
8. After the translation is finished, we will merge `translation` branch to master then released the hot fix version.