In addition to the enchantment properties and classifications defined via [Global Enchantment Tags](Global-Enchantment-Tags), some behaviors such as item application and compatibility with other enchantments are defined for each individual enchantment. 

|Enchantment Tag|Description|Tag Example|
|-|-|-|
|`<namespace>:enchantable_at_enchanting_table/<path>`|Items can randomly receive the enchantment in an enchanting table.|`minecraft:efficiency` &rarr; `minecraft:enchantable_at_enchanting_table/efficiency`|
|`<namespace>:enchantable_at_anvil/<path>`|Items can receive the enchantment in an anvil when combining with other items of the same type or enchanted books. Also controls behavior of `/enchant`.|`minecraft:sharpness` &rarr; `minecraft:enchantable_at_anvil/sharpness`|
|`<namespace>:incompatible/<path>`|Enchantments that are not allowed to be put on an item when the given enchantment is present.|`minecraft:silk_touch` &rarr; `minecraft:incompatible/silk_touch`|