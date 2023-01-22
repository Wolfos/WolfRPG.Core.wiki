When you rename or delete a component class, WolfRPG will be unable to load any objects referencing that component.
If you have to do this, go to WolfRPG/Objects and find the JSON file for the object that failed to load. It should look something like this:
```js
{
  "_components": {
    "Code.ExampleComponent, Assembly-CSharp, Version=0.0.0.0, Culture=neutral, PublicKeyToken=null": {
      "$type": "Code.ExampleComponent, Assembly-CSharp",
      "MySprite": {
        "Guid": "c6943ef5514a84a4eb7923c86a7ed911"
      },
      "MyPrefab": {
        "Guid": "fdb9fe7a2a0bc284894cee488a758a41"
      }
    }
  },
  "Name": "Skeleton",
  "Guid": "26529fe57ff458241994a874b4a83926",
  "Category": 0
}
```

Here we can see two references to "Code.ExampleComponent", which is the Namespace.Class for the component's type. Changing the name for this component is as simple as changing these two values and saving the JSON file.

Alternatively, a SerializationBinder can be setup for your component to migrate the data. [As explained here](https://stackoverflow.com/questions/9908913/handling-namespace-changes-with-typenamehandling-all).

You can also delete the component by deleting every line from "Code.ExampleComponent, Assembly-Csharp (etc)" to its closing bracket. The file with the component deleted should look like this.
```js
{
  "_components": {
    
  },
  "Name": "Skeleton",
  "Guid": "26529fe57ff458241994a874b4a83926",
  "Category": 0
}
```
