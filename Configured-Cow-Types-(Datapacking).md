```
NOTE
This page is unfinished and needs to be updated. I'll be doing this within my spare time so don't expect it to be updated immediately.
```

**Configured Cow Types**
Configured Cow Type files in Bovines and Buttercups are how Moobloom Types are added to the game and Mooshroom Types can be added to the game. They are mostly reloadable through the `/reload` command with the exception of natural spawn logic being handled upon world startup.

Custom textures for configured cow types as well as configured cow type grass backs must be added through a resource pack. These textures must be located at `assets/<namespace>/textures/entity/cow`, `assets/<namespace>/textures/entity/bovinesandbuttercups`, or any subdirectories found in these folders.

You are able to add your own configured cow types through adding JSON files to the `data/<namespace>/bovinesandbuttercups/configured_cow_type` directory of your datapack.

### JSON Schemas

<details>
<summary><h4>Common Configured Cow Type Fields</h4></summary>

| Field | Type | Default | Description |
|---|---|---|---|
| `type` | [[Cow Type\|Cow Type (Data Type)]] | | Defines what cow type the configured cow type is, this affects what entities the cow type can apply to as well as the fields to add to this JSON. Acceptable types in the base mod include; `bovinesandbuttercups:moobloom`, `bovinesandbuttercups:mooshroom`
| `loading_priority` | [[Integer\|Integer (Data Type)]] | `0` | Defines the order at which this Moobloom will load, higher values will be loaded later than lower ones.
| `spawn_biomes` | [[Tag Resource Location\|Tag Resource Location (Data Type)]] | *optional* | Defines which biome(s) that this configured cow type will spawn in.
| `natural_spawn_weight` | [[Integer\|Integer (Data Type)]] | `0` | Determines the spawn chance `weight/total weight` when compared to other cow types of the same `type` that also apply to the current biome when selecting a random configured cow type.
| `thunder_conversion_types` | [[Weighted Configured Cow Type\|Weighted Configured Cow Type (Data Type)]] | *optional* | Determines what type(s) this configured cow type has the chance to swap into. `weight/total weight`. This must be the same cow type as the original cow type or else the conversion will not work.

</details>

<details>
<summary><h4>Moobloom Cow Type</h4></summary>

| Field | Type | Default | Description |
|---|---|---|---|
| `texture_location` | [[Resource Location\|Resource Location (Data Type)]] | *optional* | Defines the texture used for this Moobloom type, this value must be found within a resource pack within the file locations mentioned above. If not set, this defaults to `<namespace>:textures/entity/bovinesandbuttercups/moobloom/<path>.png`.
</details>


<details>
<summary><h4>Mooshroom Cow Type</h4></summary>

| Field | Type | Default | Description |
|---|---|---|---|
| `texture_location` | [[Resource Location\|Resource Location (Data Type)]] | *optional* | Defines the texture used for this Mooshroom type, this value must be found within a resource pack within the file locations mentioned above. If not set, this defaults to `<namespace>:textures/entity/bovinesandbuttercups/mooshroom/<path>.png`
</details>