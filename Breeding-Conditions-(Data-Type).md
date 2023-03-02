An [[Object|Object (Data Type)]] that defines the conditions at which two cows need to be bred under to produce a newborn of this cow type.

### Fields
| Field | Type | Default | Description |
|---|---|---|---|
| `texture_location` | [[Resource Location\|Resource Location (Data Type)]] | | Defines the resource location to get the texture from.
| `grass_tinted` | [[Boolean\|Boolean (Data Type)]] | | Defines whether this texture should be tinted to match the grass of the entity's current biome.

### Example
```json
"breeding_conditions": {
  "condition": {
    "type": "bovinesandbuttercups:or",
    "conditions": [
      {
        "type": "bovinesandbuttercups:blocks_in_radius",
        "radius": 6.0,
        "offset": [
          0,
          4,
          0
        ],
        "block_conditions": [
          {
            "type": "bovinesandbuttercups:block_state",
            "state": {
              "Name": "minecraft:rose_bush",
              "Properties": {
                "half": "upper"
              }
            }
          },
          {
            "type": "bovinesandbuttercups:or",
            "conditions": [
              {
                "type": "bovinesandbuttercups:block_location",
                "location": "minecraft:cornflower"
              },
              {
                "type": "bovinesandbuttercups:block_location",
                "location": "minecraft:potted_cornflower"
              }
            ]
          },
          {
            "type": "bovinesandbuttercups:or",
            "conditions": [
              {
                "type": "bovinesandbuttercups:block_location",
                "location": "minecraft:dark_oak_log"
              },
              {
                "type": "bovinesandbuttercups:block_location",
                "location": "minecraft:dark_oak_wood"
              },
              {
                "type": "bovinesandbuttercups:block_location",
                "location": "minecraft:dark_oak_sapling"
              },
              {
                "type": "bovinesandbuttercups:block_location",
                "location": "minecraft:potted_dark_oak_sapling"
              }
            ]
          }
        ]
      },
      {
        "type": "bovinesandbuttercups:blocks_in_radius",
        "radius": 6.0,
        "offset": [
          0,
          4,
          0
        ],
        "block_conditions": [
          {
            "type": "bovinesandbuttercups:or",
            "conditions": [
              {
                "type": "bovinesandbuttercups:block_location",
                "location": "bovinesandbuttercups:hyacinth"
              },
              {
                "type": "bovinesandbuttercups:block_location",
                "location": "bovinesandbuttercups:potted_hyacinth"
              }
            ]
          }
        ]
      }
    ]
  }
```
This Breeding Conditions is defined to work when the main parent entity is near the top of a Rose Bush, a Cornflower or Potted Cornflower, and a Dark Oak Wood, Dark Oak Log, Dark Oak Sapling or a Potted Dark Oak Sapling within a radius of 6.0 or if the entity is near a Hyacinth or a Potted Hyacinth within a radius of 6.0.