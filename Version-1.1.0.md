<img align="right" img src='https://i.imgur.com/OaWvxJL.png' width='400'>

Version 1.1.0, referred to as **Shine & Brine**, is a major update for Oceanic Expanse released on April 24, 2024. 

It focused on adding additional deep sea/sea floor features such as [Lobsters](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Lobster), Tropical Slimes, additional valuables such as the Pearl and Prismarine Pots, along with adding additional depth and polish to existing features such as the [Crab](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Crab), [Clam](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Clam), [Drowned](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Drowned), [Trident](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Trident), and Heavy Boots. 

## Additions

### Blocks

#### Tropical Slime Block
#### Prismarine Pot
#### Pickled Head
#### Nacre Block
#### Smooth Nacre Block

### Enchantments

#### Mob Stomp

### Items
#### Bleak Mulch
#### Cooked Crab
#### Cooked Lobster
#### Crab Bisque
#### Crustacean Shell
#### Conduit Charm
#### Glow Item Frame
#### Lobster Bisque
#### Raw Crab
#### Raw Lobster
#### Sponge Chunk
#### Tropical Slimeball
#### Palm Boats

### Mobs
#### [Lobster](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Lobster)
#### Tropical Slime

## Changes

### Blocks

#### [Blue Ice](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Blue-Ice)
* Crafted using 9 Packed Ice.

#### [Coquina](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Coquina)
* Recipe changed to Bonemeal and either [Barnacle Shells](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Barnacle-Shells), [Turtle Scute](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Scute), or Crustacean Shell.
* Recipe changed to only give 1.

#### [Palm Planks](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Palm-Planks)
* Can be crafted using [Stripped Palm Log](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Palm-Log).
* Can be crafted using [Stripped Palm Wood](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Palm-Wood).

#### [Tube Sponge](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Tube-Sponge)
* Changed shear harvest to drop 2, if harvested at full age, making tube sponges farmable.
* Now used to craft Sponge Chunks.

### Items

#### [Heart of the Sea](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Heart-of-the-Sea)
* Replaced the Texture.

#### Pearl
* Implemented.
* Replaced the Texture.

#### [Spawn Bucket](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Spawn-Bucket)
* Displays the variant/color name of Lobsters and Crabs.
* Copies less tags.

#### Spawn Egg
* Tweaked the Crab spawn egg color.

#### [Trident](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Trident)
* Added new 1st and 3ed person animations.
* Works with all vanilla combat enchantments, even though they cannot be applied by default.
* Can be shot from Dispensers.
* Passes through ridden mobs.
* Has extra bounce after hitting an entity.
* Cannot hurt other entities when bouncing.
* Makes a smoke puff when extinguished.
* Slightly adjusted the turning.

### Mobs

#### [Clam](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Clam)
* Spawn occasionally carrying Sand, Gravel, or Pearls.
* Have a 100% chance to drop held items on death.
* Held items can be removed by interacting with an empty hand while it is open.
* Empty clams can have items placed into them, by interacting while it is open.
* Now only avoid ambiently opening if a player is near.
* Expanded their detection to 8x8x8.

#### [Crab](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Crab)
* Digging has been completely overhauled, and replaced:
* Can dig on more blocks such as Red Sand, Gravel, Shelly Sand, and Soul Sand.
* Has unique Dig Loot Tables per block.
* Drop Raw Crab and Crustacean Shell when killed.
* Spawns in all vanilla Beach Biomes.
* Comes in 6 new Variants, 2 per beach biome.
* Can be bred using Clownfish. One will then search for a Water block, then spawn the baby crab.
* Will never re-bury a held item if a nearby player is carrying a trading item.
* Raise claws when angry.
* Release ambient bubbles when underwater.
* Added 'CanBarter' nbt tag, setting if the crab can barter with players or floor items.
* Added 'CanDig' nbt tag, setting if the crab can dig to obtain or remove held items.
* Added 'HasEgg' nbt tag, if the crab has to go drop off a baby.
* Replaced the Texture.

#### [Cod](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Cod)
* Smoothed all animations.
* Added side-to-side flopping animations.

#### [Drowned](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Drowned)
* Smoothed trident raising animations, and made more natural.
* Added player-style swimming animations when going directly up or down to a target.
* No longer in-fight with fellow Drowned.
* Added a unique loot table for Drowned Captains.

#### [Pufferfish](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Pufferfish)
* Smoothed all animations.
* Added side-to-side flopping animations.

#### [Salmon](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Salmon)
* Smoothed all animations.
* Added side-to-side flopping animations.

#### Squid
* Has a sound when spraying ink.

#### [Tropical Fish](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Tropical-Fish)
* Smoothed all animations.
* Added side-to-side flopping animations.

#### [Turtle](https://github.com/SirSquidly/Oceanic-Expanse/wiki/Turtle)
* Renders slightly larger when carrying an egg.


## Bugfixes

* Fixed bouncing Tridents repeatedly dealing attack damage.
* Fixed bouncing Tridents repeatedly taking durability damage.
* Fixed Tridents not taking damage when used for a melee attack.
* Fixed Tridents not taking damage when used to mine blocks.