# Read first!
This wiki presumes you have some knowledge of [Crafttweaker](https://minecraft.curseforge.com/projects/crafttweaker), if you're not familiar with Crafttweaker [check out the Crafttweaker documentation!](https://crafttweaker.readthedocs.io/en/latest/)!

# Useful links

[Crafttweaker](https://minecraft.curseforge.com/projects/crafttweaker)  
[Crafttweaker Documentation](https://crafttweaker.readthedocs.io/en/latest/#)

# Basic Example

```
val iron_set = mods.SetEffect.newSet()
               .withHead(<minecraft:iron_helmet>)
               .withChest(<minecraft:iron_chestplate>)
               .withLegs(<minecraft:iron_leggings>)
               .withFeet(<minecraft:iron_boots>)
               .addEffect(<potion:minecraft:slowness>.makePotionEffect(100, 1));

mods.SetEffect.register(iron_set);
```

This will create an armor set containing a iron helmet, iron chestplate, iron leggings and iron boots. When wearing all pieces of armor, a slowness effect will be applied for 100 ticks, with an amplifier of 1.

# Armor Sets

## Items
Armor sets contain at least 1 item, you can omit any part of of an armor set that you don't want to include.
Valid slots are Head, Chest, Legs, Boots, Mainhand & Offhand

Set Effect supports item NBT.

See [the Crafttweaker itemstack documentation](https://crafttweaker.readthedocs.io/en/latest/#Vanilla/Items/IItemStack/) for more information.

Armor pieces can be added to the set with the relevant method

```
mods.SetEffect.newSet()
               .withHead(<minecraft:iron_helmet>)
               .withChest(<minecraft:iron_chestplate>)
               .withLegs(<minecraft:iron_leggings>)
               .withFeet(<minecraft:iron_boots>)
               .withMainhand(<minecraft:iron_sword>)
               .withOffhand(<minecraft:shield>)
```

## Effects

Armor sets may include potion effects that will be applied to the player when wearing the complete set.
There is no limit to how many potion effects can be added to a set.

See [the Crafttweaker PotionEffect documentation](https://crafttweaker.readthedocs.io/en/latest/#Vanilla/Potions/IPotionEffect/) for more information.

```
val effNightVision = <potion:minecraft:night_vision>.makePotionEffect(100, 0);

mods.SetEffect.newSet()
             .addEffect(effNightVision);
```

## Registering

Armor sets must be registered before they will have any effect ingame.
Armor sets are registered like so
```
val cool_armor = mods.SetEffect.newSet();

mods.SetEffect.register(cool_armor);
```

# Examples

## Heavy Boots
Boots with a display name and lore. When wearing iron boots with the same characteristics, the player will get the slowness effect!
```
val heavy_boots = <minecraft:iron_boots>.withDisplayName("Heavy Boots").withLore(["These boots are very heavy!"]);

val heavy_boots_set = mods.SetEffect.newSet()
                          .withFeet(heavy_boots)
                          .addEffect(<potion:minecraft:slowness>.makePotionEffect(100, 3));

mods.SetEffect.register(heavy_boots_set);
```

