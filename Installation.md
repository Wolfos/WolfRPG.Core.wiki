# Installing the package

Open the Unity Package Manager (UPM) by going to Window > Package Manager.
Click the plus icon in the top left of the package manager window, choose "Add package from git URL" and enter the following URL:
https://github.com/Wolfos/WolfRPG.Core.git

# Setting up addressables
WolfRPG relies on the Unity addressables system for loading data. We need to setup Addressables for our project in order to use it.
Go to Window > Asset Management > Addressables > Groupw, and press the big "Create Addressables Settings" button.

For more information about Addressables see the [Addressables documentation](https://docs.unity3d.com/Packages/com.unity.addressables@1.16/manual/index.html), and the [Getting Started With Addressables tutorial](https://learn.unity.com/project/getting-started-with-addressables).

# Initializing WolfRPG
Open the WolfRPG Database Editor (WolfRPG > Database Editor). A warning will appear in the log stating that no default database was found. To fix this, press the big "Initialize WolfRPG" button. This will create the database object and the necessary folder structure.

WolfRPG is now ready to use.