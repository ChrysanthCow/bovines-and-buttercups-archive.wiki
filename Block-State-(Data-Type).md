An [[Object|Object (Data Type)]] which depicts a `BlockState`.

For vanilla block types, you can view their block states [here](https://minecraft.fandom.com/wiki/Block_states).

### Schema
| Field | Type | Default | Description |
|---|---|---|---|
| `Name` | [[Resource Location\|Resource Location (Data Type)]] | | Defines the resource location of the block type of this block state.
| `Properties` | [[Object\|Object (Data Type)]] | | Defines the individual properties for this block state.

### Examples
```json
{
  "type": "bovinesandbuttercups:block_state",
  "state": {
    "Name": "minecraft:red_mushroom_block",
    "Properties": {
      "north": "false"
    }
  }
}
```
This example is a Red Mushroom Block with a `false` north property.