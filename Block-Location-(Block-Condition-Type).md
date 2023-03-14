Tests to see if a block's type's resource location matches a specified resource location.

Type Resource Location: `bovinesandbuttercups:block_location`

### Fields
| Field | Type | Default | Description |
|---|---|---|---|
| `location` | [[Resource Location\|Resource Location (Data Type)]] | | Defines a block resource location that is checked against the block resource location.

---

### Example
```json
"condition": {
  "type": "bovinesandbuttercups:block_location",
  "location": "minecraft:moss_carpet"
}
```
This example checks if a block is a Moss Carpet.