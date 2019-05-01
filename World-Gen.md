  > "Slimes are taking over the world"

                        -Quethed, in ingame world gen.

Slime Biome [WG](https://terraria.gamepedia.com/World) is a circular biome that consists of weak slime blocks, slime 
blocks, and minibiomes. It spawns the same size as [desert](https://terraria.gamepedia.com/Desert) at 1/25 of the world
 length. Infact 1/2 of the reasons why Quethed is developing Slime Biome 2 is because of the world gen change from 1.0. In 
the center of the biome you will find a void known as the oasis. Slime Biome is always at 2/3 down the world. Slime Biome 
can never be in the forth of the world that the dungeon is on.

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
    4: Passes: "Colonizing Slimes", Step: "Slime Decorations", Function: Adds furniture to the oasis.
      4.1: Adds furniture including empty chests to the oasis.
    5: Passes: Micro Biomes, Step: "Perfecting Slimes", Function: To clean up the messy slime biome until it is picture perfect.
      5.1: Thick slime blocks exposed to air get turned to weak ones.
      5.2: Destroys ALL cobwebs in the biome.
      5.3: Adds a layer of grass to the oasis.
    6: Passes: Final Cleanup, Step: "Forcing More Slimes", Function: Forces anything required to spawn.
      6.1: Saves some info to the world.
    Post:
      Post 1: Fills the chests.

Structures:

Slime Chest Shrine: basic shrine with a shingled roof and a chest. they have 2 unlit torches.