Tests to see if a block's state matches a specified block state.

Type Resource Location: `bovinesandbuttercups:block_state`

Introduced In: `1.3.0`

### Fields
| Field | Type | Default | Description |
|---|---|---|---|
| `state` | [[Block State\|Block State (Data Type)]] | | Defines the block state to be used in checks.

---

### Example
```json
"condition": {
  "type": "bovinesandbuttercups:block_state",
  "state": {
    "Name": "minecraft:sunflower",
    "Properties": {
      "half": "upper"
    }
  }
}
```
This example checks if a block is an upper half of a Sunflower.