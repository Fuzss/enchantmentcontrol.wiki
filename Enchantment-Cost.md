Enchantment cost calculations define a correlation between an [enchanting table's](https://minecraft.wiki/w/Enchanting_Table) enchanting power (boosted by the amount of [bookshelves](https://minecraft.wiki/w/Bookshelf) located nearby) and the availability of certain enchantments at various levels. [Enchantability](https://minecraft.wiki/w/Enchantability) and a fair amount of randomness represent additional factors. 

In practice this allows for more rare enchantments to not be available at weaker enchanting powers, even at their lowest level. For example, `minecraft:sharpness` will show up on an enchanting table without even a single bookshelf nearby, while `minecraft:looting` requires a number of bookshelves to show at just level 1.

Cost calculations are used to define both a **minimum** as well as a **maximum cost**, depending on a given level of the enchantment. The following formula is applied for both:

```java
enchantment_cost = base_cost + per_level_cost * (enchantment_level - 1)
```

## Data format

### `base_cost`
A constant value add to the computed enchantment cost.

**Allowed Single Values:** Any Positive Integer

### `per_level_cost`
A factor multiplied by the current enchantment level.

**Allowed Single Values:** Any Positive Integer

## Vanilla definitions
This section gives an overview over the built-in vanilla enchantment values (as of Minecraft 1.20.5) as an orientation for applying custom values.

|Enchantment|`base_cost`<br>(min)|`per_level_cost`<br>(min)|`base_cost`<br>(max)|`per_level_cost`<br>(max)|
|-|-|-|-|-|
|`minecraft:fire_aspect`|10|20|60|20|
|`minecraft:looting`|15|9|65|9|
|`minecraft:knockback`|5|20|55|20|
|`minecraft:protection`|1|11|12|11|
|`minecraft:infinity`|20|0|50|0|
|`minecraft:unbreaking`|5|8|55|8|
|`minecraft:smite`|5|8|25|8|
|`minecraft:frost_walker`|10|10|25|10|
|`minecraft:fire_protection`|10|8|18|8|
|`minecraft:sweeping_edge`|5|9|20|9|
|`minecraft:silk_touch`|15|0|65|0|
|`minecraft:binding_curse`|25|0|50|0|
|`minecraft:swift_sneak`|25|25|75|25|
|`minecraft:power`|1|10|16|10|
|`minecraft:bane_of_arthropods`|5|8|25|8|
|`minecraft:respiration`|10|10|40|10|
|`minecraft:depth_strider`|10|10|25|10|
|`minecraft:multishot`|20|0|50|0|
|`minecraft:aqua_affinity`|1|0|41|0|
|`minecraft:punch`|12|20|37|20|
|`minecraft:soul_speed`|10|10|25|10|
|`minecraft:efficiency`|1|10|51|10|
|`minecraft:channeling`|25|0|50|0|
|`minecraft:breach`|15|9|65|9|
|`minecraft:flame`|20|0|50|0|
|`minecraft:loyalty`|12|7|50|0|
|`minecraft:projectile_protection`|3|6|9|6|
|`minecraft:quick_charge`|12|20|50|0|
|`minecraft:fortune`|15|9|65|9|
|`minecraft:wind_burst`|15|9|65|9|
|`minecraft:vanishing_curse`|25|0|50|0|
|`minecraft:blast_protection`|5|8|13|8|
|`minecraft:sharpness`|1|11|21|11|
|`minecraft:mending`|25|25|75|25|
|`minecraft:thorns`|10|20|60|20|
|`minecraft:luck_of_the_sea`|15|9|65|9|
|`minecraft:feather_falling`|5|6|11|6|
|`minecraft:lure`|15|9|65|9|
|`minecraft:impaling`|1|8|21|8|
|`minecraft:density`|1|11|21|11|
|`minecraft:riptide`|17|7|50|0|
|`minecraft:piercing`|1|10|50|0|