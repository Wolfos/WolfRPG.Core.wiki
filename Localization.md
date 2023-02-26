## Setup
In order to setup the localization system, make sure Addressables is enabled. Refer to the [Installation](https://github.com/Wolfos/WolfRPG.Core/wiki/Installation) page for instructions on how to do this.

In the menu bar, go to WolfRPG > Create Localization File. 
It should now be setup correctly.

## Adding localized text
The text is stored under your project's Assets/WolfRPG in the file Localization.csv. This can be opened with any spreadsheet editor and should work out of the box.
The properties are separated by the ; character so make sure not to use that in text.

All texts have an identifier in the first column. Use this to reference the localized string in the WolfRPG editor or Unity inspector.

![image](https://user-images.githubusercontent.com/695652/221410097-5857def6-03fa-4d2e-b67f-822607d27063.png)

Out of the box, WolfRPG supports every language included in Unity's [SystemLanguage](https://docs.unity3d.com/ScriptReference/SystemLanguage.html) enum.


## Code samples
WolfRPG component:
```csharp
public class LocalizationTest : IRPGComponent
{
    public LocalizedString TestString { get; set; }
}
```
Unity component
```csharp
public class LocalizationTest : MonoBehaviour
{
    [SerializeField] private LocalizedString _testString;
}
```

Retrieving the localized text:
```csharp
string localizedText = _testString.Get();
```

Retrieving localized text in a specific language:
```csharp
string localizedTextInDutch = _testString.Get(SystemLanguage.Dutch);
```

## Supported languages
WolfRPG supports every language included in Unity's [SystemLanguage](https://docs.unity3d.com/ScriptReference/SystemLanguage.html) enum.
* Afrikaans
* Arabic
* Basque
* Belarusian
* Bulgarian
* Catalan
* Chinese
* Czech
* Danish
* Dutch
* English
* Estonian
* Faroese
* Finnish
* French
* German
* Greek
* Hebrew
* Hungarian
* Icelandic
* Indonesian
* Italian
* Japanese
* Korean
* Latvian
* Lithuanian
* Norwegian
* Polish
* Portuguese
* Romanian
* Russian
* Serbo-Croatian (as SerboCroatian)
* Slovak
* Slovenian
* Spanish
* Swedish
* Thai
* Turkish
* Ukrainian
* Vietnamese
* ChineseSimplified
* ChineseTraditional
