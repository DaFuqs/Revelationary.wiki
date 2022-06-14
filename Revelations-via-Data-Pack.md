You can specify custom Revelations via data pack via json.
In the data pack, these json files have to be placed in a folder `resources/data/<<mod_id>>/revelations`

# Properties
- `block_states`: A mapping of block state definitions with original block to the block they should be visible as, when not revealed. Same format as the `setBlock` command
- `items`: A mapping of item ids to the item they should be visible as, when not revealed
- `advancement` (Identifier): the name of the advancement that will reveal all blocks and items when gotten

# Example
```json
{
  "block_states": {
    "minecraft:grass": "minecraft:beacon",
    "minecraft:tall_grass": "minecraft:obsidian",
    "minecraft:tall_grass[half=upper]": "minecraft:netherite_block"
  },
  "items": {
    "minecraft:nether_star": "minecraft:gunpowder"
  },
  "advancement": "minecraft:nether/root",
}
```