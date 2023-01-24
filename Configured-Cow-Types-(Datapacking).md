**Configured Cow Types**
Configured Cow Type files in Bovines and Buttercups are how Moobloom Types are added to the game and Mooshroom Types can be added to the game. They are mostly reloadable through the `/reload` command with the exception of natural spawn logic being handled upon world startup.

Custom textures for configured cow types as well as configured cow type grass backs must be added through a resource pack. These textures must be located at `assets/<namespace>/textures/entity/cow`, `assets/<namespace>/textures/entity/bovinesandbuttercups` or any subdirectories found in these folders. Any mods that add their own should say where else you can place textures, 

You are able to add your own configured cow types through adding JSON files to the `data/<namespace>/bovinesandbuttercups/configured_cow_type` directory of your datapack.

### Configured Cow Type JSON
| Field | Type | Default | Description |
|---|---|---|---|
| `type` | [[Cow Type\|Cow Type (Data Type)]] | | Defines what cow type the configured cow type is, this affects what entities the cow type can apply to as well as the fields to add to this JSON. Acceptable types in the base mod include; `bovinesandbuttercups:moobloom`, `bovinesandbuttercups:mooshroom`
| `loading_priority` | [[Integer\|Integer (Data Type)]] | `0` | Defines the order at which this Moobloom will load, higher values will be loaded later than lower ones.

### Provided Cow Types

<details>
<summary><h3>Moobloom Cow Type</h3></summary>
| Field | Type | Default | Description |
|---|---|---|---|
| `texture_location` | [[Resource Location\|Resource Location (Data Type)]] | *optional* | Defines the texture used for the Moobloom type. The value must be found within a resource pack
</details>