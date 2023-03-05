### Resource Packs in Bovines and Buttercups
Resource packs are used in Bovines and Buttercups for textures. Textures are necessary for any flowers, mushrooms and cows.

They can also optionally be used for Nectar Bowls, although if not specified, they can be handled through the color field in a Moobloom Configured Cow Type.

### The bovinesandbuttercups directory for resource packs
The bovinesandbuttercups directory is used within resource packs to load models for custom blocks and their blockstates, as well as for loading generic models and item models (marked by the `"inventory"` field) in the case of non generic types.


### Bovinestate Schema
| Field | Type | Default | Description |
|---|---|---|---|
| `type` | [[Resource Location\|Resource Location (Data Type)]] | | Defines what the fields of this bovinestate are, also defines where the models will display.
| `linked_block_type` | [[Resource Location\|Resource Location (Data Type)]] | *optional* | Defines which Flower Type or Mushroom Type a "custom" block must have in order to display this texture.
| `multipart` | [[Array\|Array (Data Type)]] of [[Multivariant\|Multivariant (Data Type)]] | *optional* | Defines each individual block model through the multipart system. This works the exact same as how it does with the block state json schema. More information about block states in terms of modelling can be found [here.](https://minecraft.fandom.com/wiki/Tutorials/Models) 

### Bovinestate Types
