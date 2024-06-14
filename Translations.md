There are 2 different ways to contribute translations: via WebLate platform or via direct resource tranlation.

## WebLate
Using online translation platform [WebLate](https://hosted.weblate.org/projects/orion-viewer/), that suggests a lot of automation and tips. 

 <img src="https://docs.weblate.org/en/latest/_images/secondary-language.webp" alt="Example" width="60%" height="60%">

  
## Direct resource translation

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
1. Download preferred resource files or full project (see simplified project setup instruction below)
2. Translate text inside string tags (`Text for translation` in example above) to chosen language
3. Send it back via pull request, [issue](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/issues) or simply by e-mail

You could use [Android Studio translation editor](https://developer.android.com/studio/write/translations-editor).

Errors in existing translations could be simply fixed via github file edit action.

### Simplified local project setup

Please note that in this setup you will not be able to build project, but can work with translation resources via Android Studio or any other editors.

1. Download Android Studio [Android Studio](https://developer.android.com/studio) if you want to use it
2. Check out project sources via *git* or [download it directly via zip archive](https://github.com/max-kammerer/orion-viewer/archive/refs/heads/master.zip)  
     `git clone https://github.com/max-kammerer/orion-viewer.git`  
or if you have [configured ssh access](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)  
   `git clone git@github.com:max-kammerer/orion-viewer.git`
3. Open project in Android Studio: *Main Menu/File/Open...* and select project folder to open.
4. Now you can start work with [Android Translation Editor](https://developer.android.com/studio/write/translations-editor)

### Availiable translations:

* [Chinese](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-zh) by Bruce Li
* [English](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values)
* [French](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-fr) by Claude Dellacherie
* [German](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-de) by Johannes Römer
* [Hebrew](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-iw) by Alexander Goldberg
* [Italian](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-it) by Alberto Pettarin
* [Russian](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-ru)
* [Spanish](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-es) by Marc Armengol
* [Turkish](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-tr) by Ali Beyaz
* [Ukrainian](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-ua) by Yuriy Chorniy


Please use [English](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values) or [Russian](https://github.com/max-kammerer/orion-viewer/tree/master/orion-viewer/src/main/res/values-ru) resources as reference one for translations!

