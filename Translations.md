There are several text resources to support localization for different languages.
These resources are located into [values](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values) folder and split in several categories:
* [menu.xml](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values/menu.xml) - menu resources
* [actions.xml](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values/actions.xml) - action resources (tap zones action description)
* [help.xml](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values/help.xml) - help resources
* [pref.xml](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values/pref.xml) - preference resources
* [langs.xml](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values/langs.xml) - list of supported languages
* [strings.xml](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values/strings.xml) - other resources

...and so on.

Each resource file is a xml file with a list of string tags that contains id of resource `resourceId`
(which should stay unchanged) and localized text (in example below it's English localization):

`<string name="resourceId">Text for translation</string>`

For localization to any language:
1. Download preferred resource files or full project
2. Translate text inside string tags (`Text for translation` in example above) to chosen language
3. Send it back via pull request, [issue](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/issues) or simply by e-mail

You could use [Android Studio translation editor](https://developer.android.com/studio/write/translations-editor).

Errors in existing translations could be simply fixed via github file edit action.


### Availiable translations:

* [Chinese](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-zh) by Bruce Li
* [English](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values)
* [French](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-fr) by Claude Dellacherie
* [German](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-de) by Johannes Römer
* [Hebrew](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-iw) by Alexander Goldberg
* [Italian](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-it) by Alberto Pettarin
* [Russian](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-ru)
* [Spanish](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-es) by Marc Armengol
* [Ukrainian](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-ua) by Yuriy Chorniy


Please use [English](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values) or [Russian](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-ru) resources as reference one for translations!

