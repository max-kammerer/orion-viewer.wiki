You can contribute to application translation to new language or fix errors or missed string translation in available ones.

There are several text resources to support localizations for different languages.
This resources are placed into [values](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values) folder and split in several categories:
* [menu.xml](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values/menu.xml) - menu resources
* [actions.xml](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values/actions.xml) - action resources (tap zones action description)
* [help.xml](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values/help.xml) - help resources
* [pref.xml](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values/pref.xml) - preference resources
* [langs.xml](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values/langs.xml) - list of supported languages
* [strings.xml](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values/strings.xml) - other resources

...and so on.

Each resource file is an xml file with a list of string tags that contains id of resource `resourceId`
(which should stay unchanged) and localized text (in example below it's english localization):

`<string name="resourceId">Text for translation</string>`

For localization to any language:
1. Download preferred resource files or full project
2. Translate text inside string tags ("Text for translation" in example above) to chosen language
3. Send it back via github pull request, [github issue](https://github.com/max-kammerer/https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/issues) or simply with e-mail

Errors in existing translations could be simply fixed withing github UI with file edit action.
For translation you also could use [Android Studio translation editor](https://developer.android.com/studio/write/translations-editor)

Availiable translations:

* [Chinese](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-zh)
* [English](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values)
* [French](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-fr)
* [German](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-de)
* [Hebrew](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-iw).
* [Italian](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-it)
* [Russian](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-ru)
* [Spanish](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-es)
* [Ukrainian](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-ua)


Please use [English](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values) or [Russian](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-ru) resources as reference one for translations!

