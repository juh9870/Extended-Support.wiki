Parameters marked `*like so*` are optional and can be left out 

***
```
//Atomic Reconstructor 
//OutputStack, InputStack/OreDict, Energy 
mods.actuallyadditions.AtomicReconstructor.addRecipe(<minecraft:fire_charge>, <minecraft:coal:1>, 1000); 
//OutputStack 
mods.actuallyadditions.AtomicReconstructor.removeRecipe(<minecraft:fire_charge>); 
//OutputStack, InputStack 
mods.actuallyadditions.AtomicReconstructor.removeRecipe(<minecraft:fire_charge>,<minecraft:coal:1>); 
//None 
mods.actuallyadditions.AtomicReconstructor.removeAll() 

//Ball of Fur 
//OutputStack, Chance 
mods.actuallyadditions.BallOfFur.addReturn(<minecraft:string>, <minecraft:coal:1>, 5); 
//OutputStack 
mods.actuallyadditions.BallOfFur.removeReturn(<minecraft:coal>); 
//No arguments
mods.actuallyadditions.BallOfFur.removeAll() 

//Crusher 
//OutputStack, InputStack, ***Output2Stack,  Output2Chance*** 
mods.actuallyadditions.Crusher.addRecipe(<minecraft:iron_ingot>, <minecraft:iron_ore>, <minecraft:stone>, 50); 
//InputStack/OreDict 
mods.actuallyadditions.Crusher.removeRecipe(<minecraft:gold_ore>); 
//No arguments
mods.actuallyadditions.Crusher.removeAll() 

//Treasure Chest 
//LootStack, Chance, MinAmount, MaxAmount 
mods.actuallyadditions.TreasureChest.addLoot(<minecraft:dirt>, 50, 1, 64); 
//LootStack 
mods.actuallyadditions.TreasureChest.removeLoot(<minecraft:gold>); 
//No arguments
mods.actuallyadditions.TreasureChest.removeAll()
```