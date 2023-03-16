Checks to see if any specified conditions is true.

Resource Location `bovinesandbuttercups:or`

Introduced In: `1.3.0`

### Fields
| Field | Type | Default | Description |
|---|---|---|---|
| `conditions` | [[Array\|Array (Data Type)]] of [[Conditions\|Meta Condition Types (Datapacking)]] | | Defines the conditions to test.

---

### Example
```json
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
          "type": "bovinesandbuttercups:block_location",
          "location": "minecraft:allium"
        }
      ]
    },
    {
      "type": "bovinesandbuttercups:predicate",
      "predicate": "example:is_pink_daisy_moobloom"
    }
  ]
}
```
This example checks if there is a Moss Block within an area originating at the entity with a radius of 6 or if the entity meets the example:is_pink_daisy_moobloom predicate (located in `data/example/predicates/is_pink_daisy_moobloom.json`).