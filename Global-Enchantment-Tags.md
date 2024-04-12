Each `Enchantment` class defines certain enchantment properties and classifications. Enchantment Control converts all those into easily configurable global enchantment tags.

## `enchantmentcontrol:is_treasure`
Enchantments that _cannot_ be obtained at an enchanting table. They are usually found in chest loot, or obtained from trading. Librarian villagers will charge double for these.

**Example:** Mending, Frost Walker

**Method Equivalent:** `Enchantment::isTreasureOnly`

## `enchantmentcontrol:is_curse`
Enchantments that are considered to provide negative effects, show their name colored red on tooltips and cannot be removed from an item via repairing or in a grindstone.

**Example:** Curse of Vanishing, Curse of Binding

**Method Equivalent:** `Enchantment::isCurse`

## `enchantmentcontrol:is_tradeable`
Enchantments that will be offered by librarian villagers on enchanted books.

**Counterexample:** Soul Speed, Swift Sneak

**Method Equivalent:** `Enchantment::isTradeable`

## `enchantmentcontrol:is_discoverable`
Enchantments that can be selected at an enchanting table and for randomly enchanted loot.

Enchantments disabling this flag can still be added to loot via the `minecraft:enchant_randomly` loot function.

**Counterexample:** Soul Speed, Swift Sneak

**Method Equivalent:** `Enchantment::isDiscoverable`

## `enchantmentcontrol:is_allowed_on_books`
Enchantments that can be put on books at an enchanting table.

Enchantments disabling this flag have their enchanted books removed from the creative mode inventory and do not show up on enchanted books generated as part of loot.

**Example:** All Vanilla Enchantments

**Method Equivalent:** `Enchantment::isAllowedOnBooks` (Method available for Forge & NeoForge only)

## `enchantmentcontrol:is_unobtainable`
Enchantments that are disabled in-game. They will not be accessible in commands, will not be added to any loot, will not show up in trades, in the creative inventory, and when still somehow obtained will not have any effect.

## `enchantmentcontrol:is_untouched`
Enchantments that will not have any changes at all applied by this mod. Functions like a blacklist.