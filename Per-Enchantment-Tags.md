In addition to the enchantment properties and classifications defined via [Global Enchantment Tags](Global-Enchantment-Tags), some behaviors such as item application and compatibility with other enchantments are defined for each individual enchantment.

## Enchantable At Enchanting Table
Items can randomly receive the enchantment in an enchanting table.

**Tag Format:** `<namespace>:enchantable_at_enchanting_table/<path>`

**Example:** `minecraft:efficiency` &rarr; `data/minecraft/tags/item/enchantable_at_enchanting_table/efficiency.json`

## Enchantable At Anvil
Items can receive the enchantment in an anvil when combining with other items of the same type or enchanted books. Also controls behavior of `/enchant`.

**Tag Format:** `<namespace>:enchantable_at_anvil/<path>`

**Example:** `minecraft:sharpness` &rarr; `data/minecraft/tags/item/enchantable_at_anvil/sharpness.json`

## Incompatible With Enchantments
Enchantments that are not allowed to be put on an item when the given enchantment is present.

**Tag Format:** `<namespace>:enchantable_at_anvil/<path>`

**Example:** `minecraft:silk_touch` &rarr; `data/minecraft/tags/enchantment/incompatible/silk_touch.json`