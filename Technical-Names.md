Core Names:
 1:SlimeBiome:Mod
  1.1:ModConfig Config
  1.2:ModConfig ConfigNPC
  1.3:int ReadConf0(int conf,string line)
  1.4:bool ReadConf1(int conf,string line)
 2:ModConfig (Someone gave me the config code)
 3:ModOption (Someone gave me the config code)
 4:ModOption<T> (?I have no idea what this is? (Someone gave me the config code))
 5:SlimeBiomeCoreWorld:ModWorld (Handles things other than WG)
 6:SlimeBiomeGlobalNPC:GlobalNPC
 7:SlimeBiomeMainWorld:ModWorld (Handles WG)
   7.1.1:Slime Biome (World gen steps start here)
   7.1.2:First Slime Biome Cleanup
   7.1.3:Slime Structures
   7.1.4:Slime Furniture
   7.1.5:Last Slime Biome Cleanup
   7.1.6:Slime Biome Importants (World gen steps end here)
  7.2:LocateBiome(int OneForthX,int size)
  7.3:GenerateShape(int i,int j,int size)
  7.4:GenerateCaves(int amount,int i,int j,int sizeDouble,int size,int sizeMinCave,int sizeMaxCave)
  7.5:CarveOasis(int i,int j,int size,int groundLVL) (groundLVL refers to the bottom of the oasis)
  7.6:GenerateOre(int Amount,int minSize,int maxSize,int TakeOverBlock,int Ore,int i,int j,int size)
  7.7:GenerateMini(int StartX,int StartY,int Biome,int size) (The int Biome refers to the MiniBiomeEquivalanceTable)
  7.8:OasisWater(int i,int j,int size,int chance) (adds water to the oasis)
  7.9:SlimeChestShrine(int amount)
  7.10:SlimeOasisStructure(int i,int j,int sizeEye,int EyeGroundLevel,int chance,int lengthMin,int lengthMax,int distanceMin)
  7.11:AddSlimeOasisFurniture(int i,int j,int sizeEye,int EyeGroundLevel,int commonRate,int uncommonRate,int chairRate,int[] FurnitureCommon,int[] FurnitureUncommon)
  7.12:SlimestoneEdge(int Biome,int i,int j) (The int Biome refers to the MiniBiomeEquivalanceTable)
  7.13:OasisGrass(int i,int j,int sizeEye,int EyeGroundLevel)
  7.14:SaveInfo(int startPositionX,int startPositionY,int TownSlimeX,int TownSlimeY,int sizeEye,int EyeGroundLevel) (sves a few things)
  7.15:SlimeMerchant(int startPositionX,int startPositionY,int size,int distance,ref int TownSlimeX,ref int TownSlimeY)
  7.16:structureSpawnPoint(int i,int j) (checks some conditions)
 8:SlimeBiomePlayer:ModPlayer
Content Names:
 1:ArmorSeal:SlimeBiomeAccessory
 2:Sticky:ModBuff
 3:SlimeTorch:ModTile
 4:Gel:ModProjectile (Hostile)
 5:SlimeTorchItem:SlimeBiomeTileItem
 6:SlimeCrate:SlimeBiomeTileItem
  6.1:tryLoot(int chance1,int chance2,int item,int amount,Player player) (chance1 and chance2 have to be the SAME for this to work)
 7:SlimeChest:ModTile
  7.1:getItem(int i,int j) (gets the item from the frame)
 8:SlimeCrate:ModTile
 9:FlutterSlime:FlutterSlimeNPC
 10:ArmoredFlutterSlime:FlutterSlimeNPC
 11:GuardingSlime:SlimeBiomeSlime
 12:ProtectingSlime:SlimeBiomeSlime
 13:RogueSlime:SlimeBiomeSlime
 14:BloodthirstySlime:SlimeBiomeSlime
 15:VacationSlime:SlimeBiomeSlime
 16:RoyalGuardSlime:SlimeBiomeSlime
 17:RoyalProtectorSlime:SlimeBiomeSlime
 18:SlimeTree:SlimeBiomeTree
 19:SlimeTreeFX:SlimeBiomeTreeFX
 20:SlimeSapling:SlimeBiomeSapling
 21:SolidifierTop:ModTile
 22:SolidifierPanel:ModTile
 23:SolidifierTop:ModItem
 24:SolidifierPanel
 25:DebugItem:SlimeBiomeTileItem
 26:SlimeChestItem:SlimeChests
 27:SlimeChestBlueItem:SlimeChests
 28:SlimeChestPurpleItem:SlimeChests
 29:SlimeChestSnowItem:SlimeChests
 30:SlimeChestDesertItem:SlimeChests
 31:SlimeChestGlowItem:SlimeChests
 32:SlimeChestJungleItem:SlimeChests
 33:SlimeWoodItem:SlimeBiomeTileItem
 34:SlimedirtBlockItem:SlimeBiomeTileItem
 35:SlimestoneBlockItem:SlimeBiomeTileItem
 36:SlimedirtBlueItem:SlimeBiomeTileItem
 37:SlimedirtSnowItem:SlimeBiomeTileItem
 38:SlimestoneBlueItem:SlimeBiomeTileItem
 39:SlimestoneSnowItem:SlimeBiomeTileItem
 40:SlimedirtPurpleItem:SlimeBiomeTileItem
 41:SlimestonePurpleItem:SlimeBiomeTileItem
 42:SlimedirtDesertItem:SlimeBiomeTileItem
 43:SlimestoneDesertItem:SlimeBiomeTileItem
Abstract Names:
 1:SlimeBiomeTile:ModTile
  1.1:TextureName() (Calculates the predicted texture based on logic)
 2:CrystalizedSlimeTile:SlimeBiomeTile
 3:Slimedirt:SlimeBiomeTile
 4:SlimeGrass:SlimeBiomeTile
 5:SlimeBricks:SlimeBiomeTile
 6:SlimeBiomeNPC:ModNPC
 7:FlutterSlimeNPC:SlimeBiomeNPC
 8:SlimeBiomeSlime:SlimeBiomeNPC
 9:SlimeBiomeItem:ModItem
 10:SlimeBiomeTileItem:SlimeBiomeItem
 11:SlimeBiomeWallItem:SlimeBiomeTileItem
 12:SlimeBiomeWeapon:SlimeBiomeItem
 13:GelShotItem:SlimeBiomeWeapon
 14:SlimeBiomeAccessory:SlimeBiomeItem
 15:CrystalizedSlimeItems:SlimeBiomeTileItem
 16:SlimeChests:SlimeBiomeTileItem
 17:SlimeBiomeWall:ModWall (Shared)
 18:SlimeBiomeWall0:SlimeBiomeWall (Unsafe)
 19:SlimeBiomeWall1:SlimeBiomeWall (Safe)
 20:SlimeBiomeProjectile:ModProjectile
 21:GelShotProjectileBase:SlimeBiomeProjectile
 22:SlimeBiomeTree:ModTree
 23:SlimeBiomeTreeFX:ModGore
 24:SlimeBiomeSapling:ModTile
Random Names:
 1:MiniBiomeEquivalanceTable
  1.1:string FindEqual(int int1,int int2) (int1 is the biome, int2 is the place in the array)