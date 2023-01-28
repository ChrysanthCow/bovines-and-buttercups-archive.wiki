**NOTE**
**This page is unfinished and needs to be updated. I'll be doing this within my spare time so don't expect it to be updated immediately.**

### Configured Cow Types
Configured Cow Type files in Bovines and Buttercups are how Moobloom Types are added to the game and Mooshroom Types can be added to the game. They are mostly reloadable through the `/reload` command with the exception of natural spawn logic being handled upon world startup.

Custom textures for configured cow types as well as configured cow type grass backs must be added through a resource pack. These textures must be located at `assets/<namespace>/textures/entity/cow`, `assets/<namespace>/textures/entity/bovinesandbuttercups`, or any subdirectories found in these folders.

Please read [[Resource Pack Information]] for more information on how to implement content from a resource pack into a Bovines and Buttercups data pack.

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
| `thunder_conversion_types` | [[Array\|Array (Data Type)]] of [[Weighted Configured Cow Type\|Weighted Configured Cow Type (Data Type)]] | *optional* | Determines what type(s) this configured cow type has the chance to swap into. `weight/total weight`. This must be the same cow type as the original cow type or else the conversion will not work.

</details>

<details>
<summary><h4>Moobloom Cow Type</h4></summary>

| Field | Type | Default | Description |
|---|---|---|---|
| `texture_location` | [[Resource Location\|Resource Location (Data Type)]] | *optional* | Defines the texture used for this Moobloom type, this value must be found within a resource pack within the file locations mentioned above. If not set, this defaults to `<namespace>:textures/entity/bovinesandbuttercups/moobloom/<path>.png`.
| `flower` | [[Moobloom Flower Type\|Moobloom Flower Type (Data Type)]] | | Defines a blockstate, model location or flower type that this moobloom will use for the flowers on its back as an adult.
| `bud` | [[Moobloom Flower Type\|Moobloom Flower Type (Data Type)]] | | Defines a blockstate, model location or flower type that this moobloom will use for the flowers on its back as a baby.
| `color` | [[Color\|Color (Data Type)]] | | Defines a color used for this moobloom's nectar (of which is desaturated) and successful breeding particles.
| `back_grass` | [[Back Grass\|Back Grass (Data Type)]] | `{ "texture_location": "bovinesandbuttercups:textures/entity/bovinesandbuttercups/moobloom/moobloom_grass.png", "grass_tinted": true }` | Defines a grass texture that is overlayed over this moobloom, and whether that texture is tinted like the grass of the biome that this moobloom is currently in.
| `nectar_effect` | [[Mob Effect\|Mob Effect (Data Type)]] | *optional* | If set, this is the mob effect that is referenced for this Moobloom's nectar's Lockdown effect as well as the duration of the nectar.
| Breeding Conditions | [[Breeding Conditions\|Breeding Conditions (Data Type)]] | *optional* | If set, this allows you to set which blocks must be surrounding the two parents to create a baby moobloom of this type.

## Example
```json
{
  "type": "bovinesandbuttercups:moobloom",
  "flower": {
    "block_state": {
      "Name": "minecraft:poppy"
    }
  },
  "bud": {
    "model_location": "example:bovinesandbuttercups/poppy_bud"
  },
  "color": "#ec302b",
  "nectar_effect": {
    "effect": "minecraft:night_vision",
    "duration": 7200
  },
  "breeding_conditions": {
    "includes_associated_blocks": true
  }
}
```


</details>


<details>
<summary><h4>Mooshroom Cow Type</h4></summary>

| Field | Type | Default | Description |
|---|---|---|---|
| `texture_location` | [[Resource Location\|Resource Location (Data Type)]] | *optional* | Defines the texture used for this Mooshroom type, this value must be found within a resource pack within the file locations mentioned above. If not set, this defaults to `<namespace>:textures/entity/bovinesandbuttercups/mooshroom/<path>.png`

</details>