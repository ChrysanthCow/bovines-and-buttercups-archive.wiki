Checks if the specified condition is false instead of true.

Resource Location `bovinesandbuttercups:or`

Introduced In: `1.3.0`

### Fields
| Field | Type | Default | Description |
|---|---|---|---|
| `condition` | [[Condition\|Meta Condition Types (Datapacking)]] | | Defines the condition to test.

---

### Example
```json
"condition": {
  "type": "bovinesandbuttercups:not",
  "condition": {
    "type": "bovinesandbuttercups:predicate",
    "predicate": "example:is_pink_daisy_moobloom"
  }
}
```
This example checks if the entity does **not** meet the `example:is_pink_daisy_moobloom` predicate (located in `data/example/predicates/is_pink_daisy_moobloom.json`).