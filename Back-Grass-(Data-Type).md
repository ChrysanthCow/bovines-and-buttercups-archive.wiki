An [[Object|Object (Data Type)]] that defines anything relating to the texture on a cow's back.

### Fields
| Field | Type | Default | Description |
|---|---|---|---|
| `texture_location` | [[Resource Location\|Resource Location (Data Type)]] | | Defines the resource location to get the texture from.
| `grass_tinted` | [[Boolean\|Boolean (Data Type)]] | | Defines whether this texture should be tinted to match the grass of the entity's current biome.

### Example
```json
"back_grass": {
  "texture_location": "bovinesandbuttercups:textures/entity/bovinesandbuttercups/moobloom/moobloom_grass.png"
  "grass_tinted": true
}
```
This Back Grass will show as the texture at the location `bovinesandbuttercups:textures/entity/bovinesandbuttercups/moobloom/moobloom_grass.png` and will be tinted like the grass of the entity's current biome.