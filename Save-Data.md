**TL;DR:** 
You can add custom data to a save file, including custom classes, 
without breaking the save file when you uninstall the mod. 
See [full example](#full-example).

## How it works

There are two sets of classes available in redscript that can define data in a save file:

- Classes based on `ScriptableSystem`: Many game systems that you get using `ScriptableSystemsContainer`
- Classes based on `PersistentState`: Persistent data related to game objects, conventionally have `PS` suffix

Any immediate field of such classes with the `persistent` modifier is written to the save file. 
This also includes any `persistent` fields found in the object tree when the immediate field holds a class or a struct.

## Compiler support

The current redscript compiler must be updated to allow the `persistent` modifiers on new fields. 

Big part of persistent data is based on structs, but we can't add fields to existing structs yet.

## Adding custom data

### Full example

The systems `GameSessionDataSystem` and `UIScriptableSystem` seem to be good points 
to add general state data and UI state data respectively.

The following example initializes the data if it's not present in the save file, 
and then increments the counter on each load. 

```swift
public class MySaveData {
  public persistent let counter: Int32;
  public let temp: Int32;
}

@addField(GameSessionDataSystem)
private persistent let m_mySaveData: ref<MySaveData>;

@wrapMethod(GameSessionDataSystem)
private final func Initialize() -> Void {
  wrappedMethod();

  if !IsDefined(this.m_mySaveData) {
    this.m_mySaveData = new MySaveData();
    this.m_mySaveData.counter = 1;
    this.m_mySaveData.temp = 777;
  } else {
    this.m_mySaveData.counter += 1;
  }

  LogChannel(n"DEBUG", "Persist: " + ToString(this.m_mySaveData.counter) + " / " + ToString(this.m_mySaveData.temp));
}
```

The output after several consecutive save-loads:

```
Persist: 1 / 777
Persist: 2 / 0
Persist: 3 / 0
Persist: 4 / 0
```

### Known issues

#### Game objects state

The `PersistentState` classes are deserialized differently, resulting in a crash when excessive data is found in the save file. 

If you add the following code to scripts, create a save file, and then remove that code from scripts, 
the game will crash when you try to load the resulting save file. 

> ⚠️ Do not use this example in your mod!

```swift
@addField(PlayerPuppetPS)
private persistent let m_data: Int32;

@wrapMethod(PlayerPuppetPS)
protected cb func OnInstantiated() -> Bool {
  wrappedMethod();
  this.m_data = 1; // This is required because default value is not serialized
}
```

If you want to add persistent data to a game object, you should look for nested persistent classes.

In other cases the excessive data is discarded on load and will not be added to the next save file.

#### Save editing

Current save editors can't handle custom classes and/or fields added by mods.
To support custom data, save editors can be updated to load custom metadata files 
created by mod authors and supplied with the mod.

### Final recommendations

1. Do not add immediate `persistent` fields to descendands of the `PersistentState`.
2. Always check if the save file created with your mod installed successfully loads without your mod.
3. Notify users that save file cannot be edited until custom save data support is implemented in save editors.  
   * Creating a new save file without the mod installed will strip all custom data from the save file and make it editable again.
