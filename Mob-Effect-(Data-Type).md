A `MobEffectInstance` which is an instance of a mob effect that is put on a `LivingEntity`.

### Schema
| Field | Type | Default | Description |
|---|---|---|---|
| `type` | [[Resource Location\|Resource Location (Data Type)]] | | Defines the mob effect used for this instance.
| `duration` | [[Integer\|Integer (Data Type)]] | | Defines the duration of this instance.
| `amplifier` | [[Integer\|Integer (Data Type)]] | `0` | Defines the amplifier of this instance.
| `ambient` | [[Boolean\|Boolean (Data Type)]] | `false` | Defines whether this effect's particles are less visible, like those from a beacon.
| `visible` | [[Boolean\|Boolean (Data Type)]] | `false` | Defines whether this effect's particles are visible at all.
| `show_icon` | [[Boolean\|Boolean (Data Type)]] | `true` | Defines whether this effect's icon should show up to the user within HUD elements.

### Examples
```json
{
  "nectar_effect": {
    "effect": "minecraft:strength",
    "duration": 2400
  }
}
```
This Mob Effect is a Strength effect with a duration of 2 minutes.