## In code
The RPGObjectReference type is used to reference objects. 
```cs
[SerializeField] private RPGObjectReference characterReference;
```

The GetObject() method can be used to retrieve the object from the reference. The first time this is called, the asset is loaded from disk and deserialized, but it's cached afterwards
```cs
IRPGObject character = characterReference.GetObject();
```

GetComponent can then be used to retrieve individual components
```cs
ExampleComponent component = character.GetComponent<ExampleComponent>();
```

## Assigning the reference
In the Unity inspector, a string is required to reference the object.

![image](https://user-images.githubusercontent.com/695652/213915445-171df54c-bb68-4b56-9121-e9c4876c58e3.png)

This should be equal to the Object Reference ID that can be found for each object in the database editor:
![image](https://user-images.githubusercontent.com/695652/213915458-43f533bf-fe3b-47be-872f-a6f9f13400fa.png)
