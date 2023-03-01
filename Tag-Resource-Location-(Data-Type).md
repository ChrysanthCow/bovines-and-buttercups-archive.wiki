A data type that is an extension of the [[Resource Location|Resource Location (Data Type)]] data type that can additionally have a `#` in front of a resource location to point towards a tag's resource location instead of a specific object's resource location.

### Example
```json
{
  "spawn_biomes": "#bovinesandbuttercups:has_mooblooms"
}
```
A tag resource location that points towards the `bovinesandbuttercups:has_mooblooms` tag. (Located in `data/bovinesandbuttercups/tags/<registry_location>`/has_mooblooms.json`
