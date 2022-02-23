## Complete examples

### New item with vendor stock

```yaml
Items.My_Glasses_01:
  $copy: Items.GenericFaceClothing
  entityName: my_item_mod_001
  appearanceName: my_item_mod_001_
  displayName: MyItemMod-Glasses-01-Name
  localizedDescription: MyItemMod-Glasses-01-Desc
  icon:
    atlasResourcePath: base\gameplay\gui\common\icons\items\my_item_mod_001.inkatlas
    atlasPartName: item_slot_1

Vendors.wat_lch_clothingshop_01:
  itemStock:
    - !append
      item: Items.My_Glasses_01
      quantity: [ Vendors.IsPresent ]
```

### Prevention System configuration

```yaml
PreventionSystem.setup.totalEntitiesLimit: 40
PreventionSystem.vehicle_spawn_setup.vehicleDespawnDistance: 75.0
```

### Make vehicles addable to player's garage

```yaml
Vehicle.vehicle_list.list:
  - !append Vehicle.v_standard2_archer_hella_police
  - !append Vehicle.v_standard2_villefort_cortes_police
  - !append Vehicle.v_standard3_chevalier_emperor_police
```

## Type resolving

The loader auto resolves the type of the entry when it's possible.
The type is usually known for record properties and any existing flat value.

You can define the type explicitly:

```yaml
Tweak.newVectorEntry:
  $type: Vector3
  $value: { X: 1.0 }
```

But it's not necessary in most cases as every type has it's own distinctive syntax.
For example, if you define an object with three properties `X`, `Y` and `Z`, it will be recognized as `Vector3`:

```yaml
Tweak.newVectorEntry: { X: 1, Y: 2, Z: 3 }
```

When you define the type explicitly, it's possible to use a simplified syntax for the value.
Like in the first example with vector there's only one property `X` is defined.
But if you omit the type, then you have to use a full syntax so the loader can infer the type.
When working with record properties the type is always known.

## Values

### Fundamentals

```yaml
Tweak.int: 123
Tweak.float_1: 1.0
Tweak.float_2: 123.0
Tweak.bool: true
Tweak.string: "Standard quoted string"
```

### Name

```yaml
Tweak.name_1: n"Name"
Tweak.name_2: CName("Name")
```

### TweakDBID

```yaml
Tweak.tdbid_1: t"Package.Item"
Tweak.tdbid_2: TweakDBID("Package.Item")
Tweak.tdbid_3: <TDBID:12345678:12> # Can be used for IDs with unknown original names
```

### LocKey

```yaml
Tweak.lockey_1: l"Secondary-Loc-Key"
Tweak.lockey_2: LocKey("Secondary-Loc-Key")
Tweak.lockey_3: LocKey(12345) # Primary key
```

### Resource

```yaml
Tweak.resource_1: r"base\gameplay\resource.ext" # Can use single...
Tweak.resource_2: r"base\\gameplay\\resource.ext" # ...and double slashes
Tweak.resource_3: ResRef("base\gameplay\resource.ext")
Tweak.resource_4: ResRef(123456789) # Can use hash instead of the path
```

### Arrays

```yaml
Tweak.arrayOneLine: [ "Item A", "Item B", "Item C" ]
Tweak.arrayMultiLine:
  - "Item A"
  - "Item B"
  - "Item C"
```

### Structures

```yaml
Tweak.vector3: { X: 1.0, Y: 2.0, Z: 3.0 }
Tweak.vector2: { X: 20.0, Y: 40.0 }
Tweak.euler: { Roll: 1.0, Pitch: 2.0, Yaw: 3.0 }
Tweak.quaternion: { i: 1.0, j: 2.0, k: 3.0, r: 0.0 } # The only structure with lowercase fields
Tweak.color: { Red: 10, Green: 20, Blue: 30, Alpha: 255 }
```

### Ambiguous definitions

Unquoted string will only work for record properties and already existing flats.

```yaml
Tweak.newThing: This will throw an error
```

## Records

### Create new record

```yaml
Items.My_Glasses_01:
  $type: Clothing
  entityName: my_item_mod_001
  appearanceName: my_item_mod_001_
```

Undefined properties will have default values.

### Clone existing record

```yaml
Items.My_Glasses_01:
  $copy: Items.GenericFaceClothing
  entityName: my_item_mod_001
  appearanceName: my_item_mod_001_
```

### Update existing record

When updating existing record there is no need to specify the type.

```yaml
Items.Glasses_01_basic_01:
  entityName: my_entity_override
```

### Inline records

This will create additional `UIIcon` record and link it with `Clothing` record.

```yaml
Items.My_Glasses_01:
  $type: Clothing
  entityName: my_item_mod_001
  icon:
    atlasResourcePath: base\gameplay\gui\common\icons\items\my_item_mod_001.inkatlas
    atlasPartName: item_slot_1
```
