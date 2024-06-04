# Overview

In vanilla Minecraft, the only component that can be used to increase the power of your Enchantment Table is the [Bookshelf](https://minecraft.wiki/w/Bookshelf). However, Atheneum overhauls this mechanic, adding many new stats and bonuses that different blocks can provide to your enchantment library. These library components are divided into three categories: [Bookshelves](#Bookshelves), [Artifacts](#Artifacts), and [Tomes](#Tomes). Beware of adding too many components to your library however, as there is a limit to the number of components of each type you may use (based on your [Enchanting Level](Enchanting-Mechanics#Enchanting-Level)), and exceeding this limit will cause your table to become [overloaded](#Overloading)!

# Bookshelves

Currently there is only one type of bookshelf in the default Atheneum config: the vanilla Minecraft [Bookshelf](https://minecraft.wiki/w/Bookshelf).

| IDs                   | Boosts |
|-----------------------|-|
| `minecraft:bookshelf` |maxPower: 1|

# Artifacts

Artifacts are special blocks that provide stat boosts. Basically anything that is not a [Bookshelf](#Bookshelf) or a [Tome](#Tomes) would fall into this category.

| IDs                                                                       | Boosts     |
|---------------------------------------------------------------------------|------------|
| `minecraft:lantern`                                                       | insight: 3 |
| `minecraft:soul_lantern`                                                  | insight: 7 |
| `minecraft:wither_skeleton_skull`, `minecraft:wither_skeleton_wall_skull` | chaos: 12  |
| `minecraft:candle`, ...all candle colors                                  | synergy: 3 |

# Tomes

Tomes are special books that contain enchanting knowledge. To apply bonuses to your Enchantment Table, they must be placed in a [Tomeshelf](#Tomeshelf) by right-clicking it. Tomes have a level from 1 to 5 (I - V like enchantments), and higher levels multiply the base boost values by the level.

| IDs                         | Boosts Per Level |
|-----------------------------|------------------|
| `atheneum:ancient_tome`     | power: 3         |
| `atheneum:dreamers_tome`    | insight: 3       |
| `atheneum:verdant_tome`     | synergy: 3       |
| `atheneum:shadowborne_tome` | chaos: 3         |

# Overloading

When the number of active library components for a particular library component category exceeds the limit set by your Enchanting Level, that category becomes overloaded. Overloaded categories increase [Chaos](Enchanting-Mechanics#Chaos) by 10 and reduce [Synergy](Enchanting-Mechanics#Synergy) by 5. The exception to this rule is the [Bookshelf](#Bookshelf) category. Exceeding the bookshelf limit will not increase Chaos and reduce Synergy, instead only the top most powerful bookshelves in your setup are calculated.