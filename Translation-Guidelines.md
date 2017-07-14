# Translation Guidelines

This wiki is inteded for translator who wants to translate the InaSAFE plugin. There are some notes to make the translation easier (and in the right way):

1. Do not translate string between `{` and `}` symbol. Reason: the string between `{` `}` is a token that will be replace by a value in run time
2. In general, do not translate the one that has underscore. For example layer_purpose. Let the developer know about it since he/she should put the human friendly name (e.g. without underscore)
3. Do not translate `%s`, `%d`, `%f`, or something with `%` next to it. Reason: it will be replaced in run time.
4. HTML tags must be written as it is. E.g. `<b>Rice</b>` will be translated as `<b>Nasi</b>` in Indonesia.
5. If you are not sure, find some strange string, or find a typo , please let the developers know about it so that they can fix it or explain it to you.
6. We use transifex as the main tool to do the translation. You will need the account and ask to join the translation team if you want to contribute. Just ping them in the email or gitter.