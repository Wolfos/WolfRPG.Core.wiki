# Installing the package

- Fork the Github project
- Check out your fork locally in a folder near your Unity project
- Open your manifest.json and add the relative path to the WolfRPG Core package, and the Newtonsoft for Unity converters.
Example:
```
"dependencies": {
    "jillejr.newtonsoft.json-for-unity.converters": "https://github.com/jilleJr/Newtonsoft.Json-for-Unity.Converters.git#1.0.0",
    "nl.eestudio.wolfrpg.core": "file:../../WolfRPG/WolfRPG.Core"
}
```

Note: It is not recommended to add WolfRPG.Core directly from Github. WolfRPG is a gameplay framework and in order to keep things simple, most modules are not intended to be a generic solution for every game.

# Setting up addressables
WolfRPG relies on the Unity addressables system for loading data. We need to setup Addressables for our project in order to use it.
Go to Window > Asset Management > Addressables > Groups, and press the big "Create Addressables Settings" button.

For more information about Addressables see the [Addressables documentation](https://docs.unity3d.com/Packages/com.unity.addressables@1.16/manual/index.html), and the [Getting Started With Addressables tutorial](https://learn.unity.com/project/getting-started-with-addressables).

# Initializing WolfRPG
Open the WolfRPG Database Editor (WolfRPG > Database Editor). A warning will appear in the log stating that no default database was found. To fix this, press the big "Initialize WolfRPG" button. This will create the database object and the necessary folder structure.

WolfRPG is now ready to use.