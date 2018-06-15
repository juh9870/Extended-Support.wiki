Parameters marked *like so* are optional and can be left out.

```//InputStack1, InputStack2, OutputStack, energyRequirement(RF), time(in ticks)
mods.mo.Inscriber.addRecipe(<minecraft:golden_apple>,<minecraft:potion:8225>,<minecraft:golden_apple:1>,1000,20);

//InputStack1, InputStack2
mods.mo.Inscriber.removeRecipe(<mo:isolinear_circuit>,<minecraft:gold_ingot>);

//No arguments
mods.mo.Inscriber.removeAll();```