Enchantment Control dynamically patches all `Enchantment` classes, injecting into the following methods:

- `Enchantment::getMinLevel`
- `Enchantment::getMaxLevel`
- `Enchantment::canEnchant`
- `Enchantment::isTreasureOnly`
- `Enchantment::isCurse`
- `Enchantment::isTradeable`
- `Enchantment::isDiscoverable`
- `Enchantment::isAllowedOnBooks` (Forge & NeoForge only)
- `Enchantment::canApplyAtEnchantingTable` (Forge & NeoForge only)

All injectors are optional, meaning they all set `require = 0`.

Targeting all enchantment classes is possible by dynamically expanding the `@Mixin#targets` field to include
all `Enchantment` classes. The underlying approach is heavily based
upon [Fabric-ASM](https://github.com/Chocohead/Fabric-ASM). Targets are retrieved from the enchantment
registry (`BuiltInRegistries#ENCHANTMENT`) and stored in a cache file during a previous launch.

This approach is chosen in favor of patching the callsites (an approach the [Apotheosis](https://github.com/Shadows-of-Fire/Apotheosis) mod has taken), since there is no
way for preventing other mods from using the vanilla methods, and mods that want to support such a system must
introduce a hard-dependency to do so to use the new methods for retrieving up-to-date enchantment data values.