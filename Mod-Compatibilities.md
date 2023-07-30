Compatibility between mods becomes complicated very fast, as varying standards and expertise in projects may result in unique interactions, intentional or not. That is to say sometimes Oceanic Expanse is built to work with something, or sometimes it catches on fire (not literally).

| Mod Name | Compatibility | Notes |
| ---------------- | ------ | ------ |
| Aqua Acrobatics | Compatable | When installed, the [the Descent effect is intensified to require fast swimming](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Descent#aqua-acrobatics). |
| Enchantment Descriptions | Compatable  | Descriptions are added for [Channeling](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Channeling#enchantment-descriptions), [Impaling](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Impaling#enchantment-descriptions), [Loyalty](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Loyalty#enchantment-descriptions), [Riptide](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Riptide#enchantment-descriptions), and [Waterjet](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Waterjet#enchantment-descriptions). |
| Fluidlogged API | Compatable | Oceanic Expanse blocks are automatically fluidloggable, and worldgen is altered to allow surface plants. **This only functions in a freshly generated world, this is just how Fluidlogged works**. |
| Just Enough Items (JEI) | Compatable  | Detailed Information is added for [Barnacle Shells](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Barnacle-Shells#just-enough-items-jei), [Coconuts](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Coconut#just-enough-items-jei), [Conduits](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Conduit#just-enough-items-jei), [Guardian Spikes](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Guardian-Spike#just-enough-items-jei), [Flowering Palm Leaves](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Flowering-Coconut-Leaves#just-enough-items-jei), [Sea Oats](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Sea-Oats#just-enough-items-jei), [Sea Pickles](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Sea-Pickle#just-enough-items-jei), and [Shelly Sand](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Shelly-Sand#just-enough-items-jei). |
| Potion Descriptions | Compatable  | Descriptions are added for [Descent](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Descent#potion-descriptions) and [Conduit Power](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Conduit-Power#potion-descriptions). |
| RandomTweaks | Major Incompatibility | RandomTweaks alters squid spawning in ways that lead to excessive Drowned spawns. This cannot be fixed on Oceanic Expanse's end. |
| Special AI | Fixable Incompatibility | Drowned will cause crashing, as they are automatically given the Door Breaking AI. Adding `oe:drowned 0.0 oe:pickled 0.0` to the `door_breaking` `mob_list` in the config fixes this issue. |


## History
| Version | Changes |
| ------- | ------- |
| [1.0.7](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Version-1.0.7) | Added Enchantment Descriptions, Potions Descriptions, and JEI support. |