# 1.4.x
## 1.4.0
- Add a command console
## 1.4.1
- Properties with JsonIgnore attribute are now hidden in the database editor, because they wouldn't be saved anyway
- Allow hiding (but still serializing) properties with the HideInInspector attribute
- Bugfixes for command console
- Add more properties to status effects, as required by the implementation in WolfRPG.Character
# 1.3.x
## 1.3.0
- Add support for arrays
- Add support for complex types
## 1.3.1
- Add an undo button
## 1.3.1
- Add a category dropdown for objects, so they can be moved to a different category

# 1.2.x
## 1.2.0
- Add initial support for localization
## 1.2.1
Fixes:
- Localization: Added a default language as a fallback, if system language is not available
- Localization: Fixed a bug where the localization file could not be created if WolfRPG was not setup previously
- Localization: Fixed an issue where LocalizedString wasn't marked Serializable
- Localization: Fixed an issue with line breaks on Windows systems

Features:
- Localization: Add custom PropertyDrawer to show LocalizedString in the Inspector
- Localization: Add support for LocalizedString in the WolfRPG editor
## 1.2.2
- Release addressable operations after loading is done. This does not release the asset if that is still referenced somewhere
## 1.2.3
- Fix a bug that made it possible to create two objects with the same name.
- Fix a bug where deleting an object with an unsaved name change would not delete the file
- Deselect object if it was deleted
## 1.2.4
- Add support for booleans in components

***

# 1.1.x
## 1.1.0
- Add support for saving game data



***


# 1.0.x
## 1.0.1
- Fix an exception being thrown upon package import about a missing stylesheet
## 1.0.2
- Fix a bug where objects didn't show as selected in the database editor
## 1.0.3
- Add a changelog URL to the manifest
- Remove unused dependency
## 1.0.4
- Add documentation URL to the manifest
## 1.0.5
- Remove test component
- Display an error message in the log when an object fails to load, but resume loading
