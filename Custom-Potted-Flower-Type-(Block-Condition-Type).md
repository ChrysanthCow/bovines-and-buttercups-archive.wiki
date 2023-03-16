Tests to see if a block's type is `bovinesandbuttercups:potted_custom_flower` and if its associated flower type's resource location matches a given resource location.

Type Resource Location: `bovinesandbuttercups:custom_potted_flower_type`

Introduced In: `1.3.0`

### Fields
| Field | Type | Default | Description |
|---|---|---|---|
| `location` | [[Resource Location\|Resource Location (Data Type)]] | | Defines the flower type resource location to be used in checks.

---

### Example
```json
"condition": {
  "type": "bovinesandbuttercups:custom_potted_flower_type",
  "location": "example:fire_flower"
}
```
This example checks if a block is a Potted Custom Flower with the `example:fire_flower` flower type.