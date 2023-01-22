# Explanation
WolfRPG.Core stores data using an object-component model. Objects are generic containers that store components, and components store data.
Every component must be a class inheriting from the IRPGComponent interface.

Both public and private fields and properties are supported.

After creating a class (and compiling, make sure the project compiles!), WolfRPG will automatically detect the component and you will be able to add it to objects.

# Examples
## Basic components
```cs
public class BasicComponent : IRPGComponent
{
    public string MyString { get; set; }
    public int MyInt { get; set; }
}
```
![image](https://user-images.githubusercontent.com/695652/213913686-621ddd1e-3847-4702-92ef-40baa5b4f278.png)

## Unity types
WolfRPG supports all types that can be serialized in the Unity inspector

```cs
public class CharacterProgression : IRPGComponent
{
    public int BaseLevel { get; set; }
    public AnimationCurve XPCurve { get; set; }
}
```
![image](https://user-images.githubusercontent.com/695652/213913875-010c0471-bcde-4d4f-bce9-62bc562a3392.png)

## Referencing Unity assets
The AssetReference type and AssetReferenceAttribute are used to reference assets in WolfRPG. These assets must be marked as Addressable in order to be included.

```cs
public class UnityAssets : IRPGComponent
{
    [AssetReference(typeof(Sprite))]
    public AssetReference MySprite { get; set; }
	
    [AssetReference(typeof(GameObject))]
    public AssetReference MyPrefab { get; set; }
}
```
![image](https://user-images.githubusercontent.com/695652/213914054-57c29a43-c193-46b6-97be-a7b4c3c167c3.png)
