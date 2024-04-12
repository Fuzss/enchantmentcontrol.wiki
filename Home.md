Welcome to the Enchantment Control, a mod geared towards mod pack developers that gives you full control over all enchantments via data packs, most importantly giving you the ability to disable enchantments, change maximum enchantment levels and allow enchantments to be compatible with more or fewer items!

## Some use cases
Let's dive in with a few simple examples:

- You have a number of mods that all add the same enchantment (like soulbound, for keeping an item in the player inventory on death).<br>Now you can disable all these enchantments but one!
- You have some mods that absolutely clutter the enchantment pool, making it hard for players to obtain basic vanilla enchantments at an enchanting table.<br>Now you can remove all those unwanted enchantments from the enchanting table pool!
- You want to bump up the max level on some basic enchantments beyond the vanilla limit, e.g. sharpness.<br>Now you can do that by simply changing a value in the enchantment data.

## Feature outline

Here is a quick outline of much you are now able to change about enchantments:

- Disable enchantments from showing up anywhere in-game, like at enchanting tables, on loot, in creative, in the `/enchant` command (see [`is_unobtainable`](Global-Enchantment-Tags#enchantmentcontrolis_unobtainable))
- Control if an enchantment should be considered a treasure enchantment (see [`is_treasure`](Global-Enchantment-Tags#enchantmentcontrolis_treasure))
- Control if an enchantment should be considered a curse enchantment (see [`is_curse`](Global-Enchantment-Tags#enchantmentcontrolis_curse))
- Control if an enchantment can be obtained from trading with villagers (see [`is_tradeable`](Global-Enchantment-Tags#enchantmentcontrolis_tradeable))
- Control if an enchantment can be selected at an enchanting table and for randomly enchanted loot (see [`is_discoverable`](Global-Enchantment-Tags#enchantmentcontrolis_discoverable))
- Control if an enchantment can be put and found on books (see [`is_allowed_on_books`](Global-Enchantment-Tags#enchantmentcontrolis_allowed_on_books))
- Control the maximum enchantment level obtainable at an enchanting table / anvil / via the `/enchant` command (see [`max_level`](Enchantment-Data#max_level-optional))
- Control the minimum enchantment level (see [`min_level`](Enchantment-Data#min_level-optional))
- Adjust what items can receive an enchantment at an enchanting table (see [`enchantable_at_enchanting_table`](Per-Enchantment-Tags#enchantable-at-enchanting-table))
- Adjust what items can receive an enchantment at an anvil (see [`enchantable_at_anvil`](Per-Enchantment-Tags#enchantable-at-anvil))
- Adjust what enchantments are incompatible with each other (see [`incompatible`](Per-Enchantment-Tags#incompatible-with-enchantments))
- Override enchanting power calculations, defining a correlation between bookshelves found around an enchanting table and obtainable enchantments at various levels (see [`min_cost`](Enchantment-Data#min_cost-optional) and [`max_cost`](Enchantment-Data#max_cost-optional))
- Control an enchantment's rarity, defining how likely it is to be randomly selected in an enchanting pool, like at the enchanting table (see [`rarity`](Enchantment-Data#rarity))

## Implementation goals
While other projects offering some similar functionality in regard to making enchantments more configurable in-game exist, here is what Enchantment Control aims to do differently.

- A soft dependency: Any mod or data pack can use the features Enchantment Control provides without enforcing it to be present, in both development and production environments. 
- Fully data-driven via data packs: Most features are controlled via Minecraft's tags, the rest uses a simple custom `.json` format which is also a part of data packs.
- Automatic compatibility with any mod: Instead of introducing custom hooks and patching call-sites which other mods will miss out on, Enchantment Control modifies enchantment classes directly and is automatically compatible.

## Important notice

Although Enchantment Control allows you to change almost all enchantment properties and behaviors, please keep in mind
that enchantments in the game code are mostly hardcoded (meaning there are a lot of special cases checking for some
specific enchantment & item combinations to be present).

This means just because you can now change a certain behavior does not necessarily mean it will work as you'd image
in-game. This is especially important to keep in mind when dealing with modded content.