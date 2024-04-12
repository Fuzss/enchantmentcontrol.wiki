Enchantment Control defines a custom data format implemented in data packs for controlling enchantment properties and behaviors beyond all the tags outlined in [Per Enchantment Tags](Per-Enchantment-Tags) & [Global Enchantment Tags](Global-Enchantment-Tags)

## Data location
All enchantment data `.json` files are located in an `enchantments` sub-directory. 

**Example:** `minecraft:sharpness` → `data/minecraft/enchantments/sharpness.json`

## Data format

### `rarity`
Defines a weight for enchantments in an enchantment pool such as the enchanting table and loot tables. Also affects costs when combining enchantments in an anvil. Less common rarities yield a higher weight and lower anvil costs.

**Allowed Values:** `COMMON`, `UNCOMMON`, `RARE`, `VERY_RARE`

**Method Equivalent:** `Enchantment::getRarity`

### `type`
A definition for all the equipment slots the enchantment will be effective on. E.g. armor enchantments will not work when the enchanted item is held in any player hand, and will only apply their effect while the item is properly equipped.

**Allowed Values:** `HAND`, `ARMOR`, `ALL`, `NONE`

**Field Equivalent:** `Enchantment#slots`

### `slots` (optional)
A definition for all the equipment slots the enchantment will be effective on. When defined is applied instead of any value in `type` (which then can be omitted) to allow for finer control.

**Allowed _Array_ Values:** `MAINHAND`, `OFFHAND`, `FEET`, `LEGS`, `CHEST`, `HEAD`

**Field Equivalent:** `Enchantment#slots`

### `min_level` (optional)
The minimum level for the enchantment, always `1` in vanilla and when omitted.

**Allowed Values:** Any Positive Integer

**Method Equivalent:** `Enchantment::getMinLevel`

### `max_level` (optional)
The maximum level for the enchantment. Always `1` when omitted.

**Allowed Values:** Any Positive Integer

**Method Equivalent:** `Enchantment::getMaxLevel`

### `min_cost` (optional)
Minimum cost function when selecting possible enchantments at the enchanting table based on player experience levels.

**Allowed Values:** See [Enchantment Cost](Enchantment-Cost)

**Method Equivalent:** `Enchantment::getMinCost`

### `max_cost` (optional)
Maximum cost function when selecting possible enchantments at the enchanting table based on player experience levels.

**Allowed Values:** See [Enchantment Cost](Enchantment-Cost)

**Method Equivalent:** `Enchantment::getMaxCost`

### `aliases` (optional)
Allows for delegating hardcoded enchantment checks to another enchantment. This option is designed for cases where it is desirable to disable a duplicate enchantment while allowing internal hardcoded checks to succeed for the replacement.

**Example:** Enchantment `x` and `y` have duplicate functionality (a popular case is e.g. auto-smelt), so it is desirable to disable one, let's say `y`. But the source mod for `y` has a hardcoded check for `y` enabling some functionality that obviously won't activate when only finding `x`. By including `x` as an alias in the enchantment data for `y` this check will be redirected and will be satisfied by `x` in addition to `y`. No functionality is taken away from `y`.

**Allowed _Array_ Values:** Any Registered Enchantment

## Example
`minecraft:fortune` → `data/minecraft/enchantments/fortune.json`

```json5
{
  // Make sure to remove any comments when using this example as a template as the vanilla .json format does not support any comments
  "type": "HAND",           // fortune will apply when found on tools held in either player hand
  "aliases": [
    "minecraft:mending"     // mending inherits all functionality of fortune; will increase block drops in addition the vanilla mending behavior
  ],
  "max_cost": {             // max cost calculations copied from efficiency, will allow fortune levels to become available with way less bookshelves present
    "base_cost": 51,
    "per_level_cost": 10
  },
  "max_level": 8,           // max level for fortune is increased from 3 to 8
  "min_cost": {             // min cost calculations copied from efficiency, will allow fortune levels to become available with way less bookshelves present
    "base_cost": 1,
    "per_level_cost": 10
  },
  "min_level": 1,           // min level for fortune, should probably not be changed and can be omitted
  "rarity": "COMMON"        // rarity is increased from rare, making it more likely for fortune to occur in the enchanting table
}
```