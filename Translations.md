You can contribute to application translation to new language or fix errors or missed string translation in available ones.

There are several text resources to support localizations for different languages.
This resources are placed into [values](orion-viewer/src/main/res/values) folder and split in several categories:
* [menu.xml](orion-viewer/src/main/res/values/menu.xml) - menu resources
* [actions.xml](orion-viewer/src/main/res/values/actions.xml) - action resources (tap zones action description)
* [help.xml](orion-viewer/src/main/res/values/help.xml) - help resources
* [pref.xml](orion-viewer/src/main/res/values/pref.xml) - preference resources
* [langs.xml](orion-viewer/src/main/res/values/langs.xml) - list of supported languages
* [strings.xml](orion-viewer/src/main/res/values/strings.xml) - other resources

...and so on.

Each resource file is an xml file with a list of string tags that contains id of resource `resourceId`
(which should stay unchanged) and localized text (in example below it's english localization):

`<string name="resourceId">Text for translation</string>`

For localization to any language:
1. Download preferred resource files or full project
2. Translate text inside string tags ("Text for translation" in example above) to chosen language
3. Send it back via github pull request, [github issue](https://github.com/max-kammerer/orion-viewer/issues) or simply with e-mail

Errors in existing translations could be simply fixed withing github UI with file edit action.
For translation you also could use [Android Studio translation editor](https://developer.android.com/studio/write/translations-editor)

Availiable translations:

*[Chinese](orion-viewer/src/main/res/values-zh)
*[English](orion-viewer/src/main/res/values)
*[French](orion-viewer/src/main/res/values-fr)
*[German](orion-viewer/src/main/res/values-de)
*[Hebrew](orion-viewer/src/main/res/values-iw).
*[Italian](orion-viewer/src/main/res/values-it)
*[Russian](orion-viewer/src/main/res/values-ru)
*[Spanish](orion-viewer/src/main/res/values-es)
*[Ukrainian](orion-viewer/src/main/res/values-ua)


Please use [English](orion-viewer/src/main/res/values) or [Russian](orion-viewer/src/main/res/values-ru) resources as reference one for translations!

