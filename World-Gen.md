> "Slimes are taking over the world"

                    -Quethed, in ingame world gen.
					
Slime Biome [WG](https://terraria.gamepedia.com/World) is a circular biome that consists of weak slime blocks, slime blocks, and minibiomes. It spawns the same size as the [desert](https://terraria.gamepedia.com/Desert) at 1/25 of the world length. Infact 1/2 of the reasons why Quethed is developing Slime Biome 2 is because of the world gen change from 1.0. In the center of the biome you will find a void known as the oasis. Slime Biome is always at 2/3 down the world. Slime Biome can never be in the forth of the world that the dungeon is on.

[Images require a url]

Steps:
1: Passes: Silt, Step: "Slimes are taking over the world", Function: Generates the skeleton for other things to override.
  1.1: Finds the ideal spot for slime biome and minibiomes.
  1.2: Generates a disc of weak sandgreen slime with no air.
  1.3: Generates air bubbles in slime biome.
  1.4: Carves out a circular oasis, but leaves a flat ground level for it.
  1.5: Generates the thick slime blocks with the ores inside.
  1.6: Converts blocks to minibiomes at the planned coords. it can only choose 1/2 types each minibiome per world.
2: Passes: Jungle Trees, Step: "Polishing Slimes", Function: Does an early cleanup to be ready for structures.
  2.1: Pokes holes in the oasis, then fills the oasis ground with water.
3: Passes: "Polishing Slimes", Step: "Colonizing Slimes", Function: Adds structures in slime biome.
  3.1: Randomly spawns "Slime Chest Shrine"s around. However these shrines have no loot in their chests.
  3.2: Creates the city in the oasis without furniture, but still doors.
4: Passes: "Colonizing Slimes", Step: "Slime Decorations", Function: Adds furniture to the oasis.
  4.1: Adds furniture including empty chests to the oasis.
5: Passes: Micro Biomes, Step: "Perfecting Slimes", Function: To clean up the messy slime biome until it is picture perfect.
  5.1: Thick slime blocks exposed to air get turned to weak ones.
  5.2: Destroys ALL cobwebs in the biome.
  5.3: Adds a layer of grass to the oasis.
  5.4: Sets the town slime home requirement to the center, but it will not move in.
6: Passes: Final Cleanup, Step: "Forcing More Slimes", Function: Forces anything required to spawn.
  6.1: Carves all slime shingles.
  6.2: Saves some info to the world.
Post:
  Post 1: Fills the chests.

Structures:

Slime Chest Shrine: basic shrine with a shingled roof and a chest. they have 2 unlit torches.

Slime Oasis Structure: house-like structure in the oasis, torches are lit and structure may spawn at random lengths

History:
[Sticky Repellant](https://github.com/Quethed/Slime_Biome/wiki/Sticky-Repellant)
1.0: Added slime biome to world gen as an ore. Back then it had hard slime blocks as 50% of the biome and crystalized slime could spawn anywhere in the biome. in addition it did not scale with non-medium world sizes.
2.0:
  1: Added minibiomes.
  2: Added oasis.
  3: Completely rewritten world gen to the modern template.
  4: Added slime chest shrines made out of slime wood.
2.1:
  1: Doubled the rate of dense slime blocks. It also made the ores more common too.
  2: Changed the max air bubble size to 10.
2.2:
  1: Added config options to change world gen yourself.
  2: Removed the X and Y dense slime block bias.
  3: Slime torches in slime chest shrines are now turned off.
  4: Bug Fix: Slime biome cannot spawn outside of the world causing crashes.
  5: Slime biome cannot spawn on the forth of the world that the dungeon has.
  6: Added slime oasis structures.
  7: Slime Chests can now contain Sticky Repellant.
2.3:
  1: Added a jungle variant to crystalized slime.
  2: Slime Biome can spawn 1 block closer to the edge of the world.
  3: Slime chest shrines are now made of polished slime instead of slime wood.
  4: A new bug has arisen: Slime oasis structures stopped spawning.
  5: A new bug has arisen: On occasion, the game will crash when it attepts to make slime oasis structures.
2.3.1:
  1: Fixed the spawn of slime oasis structures.
  2: Slime chest shrines and slime oasis structures now have sloped rooves.
Upcoming:
  1: Added slime islands. they spawn in the oasis above the houses.
  2: Walls spawn lots better, but not perfect.
  3: There is now a slime island in the center of the biome that is notably big.
  4: Slime trees now spawn on the grass. (they needed to be planted before)
  5: Slime oasis furniture are not only more common (base rate), but they can only spawn in unsafe slime wood walls.
  6: Slime oasis structures can now contain more floors.
  7: Weak slime blocks can rarely contain a slimeling.