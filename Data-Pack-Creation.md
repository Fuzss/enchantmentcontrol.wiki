**This page assumes you are already familiar with the concept of Minecraft's [data packs](https://minecraft.wiki/w/Data_pack), including how to use them and how to enable them in your world.**

As mentioned previously, Enchantment Control is configured via data packs. No additional config files need to be edited, and all data is automatically synced to clients when joining a server.

This page mainly serves to give some tips and provide useful information when creating your own data pack.

## Exporting the active configuration
Enchantment Control adds a useful client-side command for exporting the currently applied enchantment information of a world. Simply run `/enchantmentcontrol export` to save all tags and enchantment data to disk, serving as a foundation for your own data pack or simply to get a glance at default values.

The output is stored in `.minecraft/enchantmentcontrol/export/`.

## Removing tag entries
One very useful but lesser known feature of tag definitions on Forge & NeoForge consists of the ability to forcefully remove individual entries or whole tags via an additional `remove` field which behaves just like vanilla's `values` field. This comes in very handy when adjusting minor enchantment details.

**Example:** We want mending to no longer be a treasure enchantment, so it can be obtained directly from enchanting an item at the enchanting table.
```json
{
  "replace": false,
  "remove": [
    "minecraft:mending"
  ]
}
```

On Fabric no such feature exists by default, but mods like [Inverted Tag Entries](https://github.com/Apollounknowndev/inverted-tag-entries) offer the same functionality with the same syntax.

Alternatively without relying on the `remove` field it is possible to copy the whole tag file from the exported data, switch `replace` to `true` and adjust the `values` field as you wish.