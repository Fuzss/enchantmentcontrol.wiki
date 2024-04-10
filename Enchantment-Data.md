Enchantment Control defines a custom data format implemented in data packs for controlling enchantment properties and behaviors beyond all the tags outlined in [Per Enchantment Tags](Per-Enchantment-Tags) & [Global Enchantment Tags](Global-Enchantment-Tags)

## Properties

### `rarity`
Defines a weight for enchantments in an enchantment pool such as the enchanting table and loot tables. Also affects costs when combining enchantments in an anvil.

**Allowed Single Values:** `COMMON`, `UNCOMMON`, `RARE`, `VERY_RARE`

**Method Equivalent:** `Enchantment::getRarity`

### `type`
A definition for all the equipment slots the enchantment will be effective on. E.g. armor enchantments will not work when the enchanted item is held in any hand, and will only apply their effect while the item is properly equipped.

**Allowed Single Values:** `HAND`, `ARMOR`, `ALL`, `NONE`

**Field Equivalent:** `Enchantment#slots`

### `slots` (optional)
A definition for all the equipment slots the enchantment will be effective on. When defined is applied instead of any value in `type` to allow for finer control.

**Allowed Array Values:** `MAINHAND`, `OFFHAND`, `FEET`, `LEGS`, `CHEST`, `HEAD`

**Field Equivalent:** `Enchantment#slots`

### `min_level`
The minimum level for the enchantment, always `1` in vanilla.

**Allowed Single Values:** Any Positive Integer

**Method Equivalent:** `Enchantment::getMinLevel`

### `max_level`
The maximum level for the enchantment.

**Allowed Single Values:** Any Positive Integer

**Method Equivalent:** `Enchantment::getMaxLevel`

### `min_cost` (optional)
Minimum cost function when selecting possible enchantments at the enchanting table based on player experience levels.

**Method Equivalent:** `Enchantment::getMinCost`

### `max_cost` (optional)
Maximum cost function when selecting possible enchantments at the enchanting table based on player experience levels.

**Method Equivalent:** `Enchantment::getMaxCost`

### `aliases` (optional)

**Allowed Array Values:** Any Registered Enchantment

**Method Equivalent:** `Enchantment::getMaxCost`

## Example

