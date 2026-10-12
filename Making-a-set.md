Making a set is quite trivial, I have tried my best to make this as user friendly as possible. When reading through this remember I have examples in this [very repo](https://github.com/cheech108/MineCards/tree/master/src/example%20packs). 

# anatomy of a card/pack
Cards and Pack in the game are just pieces of paper. They have custom data attached to them. Cards have custom-model-data attached to them for resource packs and packs have nbt attached so that the plugin can "open" them.

# making your own
As I said before making a pack has three components.
## 1. json file
You need to make a json file in the plugins config, this is the only thing the actually plugin needs to function. at the bottom of this page there is a parameters section. Look at that for all the parameters needed to make the file, **IF YOU ARE CONFUSED [EXAMPLES HERE](https://github.com/cheech108/MineCards/tree/master/src/example%20packs).** For the rest of this guide whenever {yourpackname} shows up put the name of this file in place of it (all lowercase no spaces).
## 2. resource pack
If you want the cards and packs to not just be paper you can make a resource pack. Making a resource pack is quite simple. You need a folder with an mcmeta file (for the resource pack), in the same folder have an assets folder. in the assets folder make a folder with the name of your pack (the same name as the json file not "DisplayName". Then make two subdirectories /textures/items. So your structure should be parentfolder/assets/{yourpackname}/textures/items. Then put all of the card pngs in, name them the same as the cards **but all in lower case and no spaces**. Finally make an icon for the pack and name it pack.png. You can add as my packs following these steps. Then when you are done run the generate.py script. This should generate all the other required files for the pack to work. The example pack I listed already has all of the generate.py stuff in it.
## 3. data pack (Or other thing)
Finally you need to actually get the packs to the players. In order to do this you need to give the player a paper item with the tag {"PublicBukkitValues": {"minecards:pack_name": "{yourpackname}"}} and "minecraft:custom_model_data": {"strings": ["{yourpackname}:pack"]}. [The example](https://github.com/cheech108/MineCards/tree/master/src/example%20packs/datapack) data pack show how to add them as extra block drops.

# Parameters
This file contains all the parameters that a pack could have, if it has a star in front of it, it's required. This is case-sensitive (I think at least).

## Main Pack
- *DisplayName: How the pack is displayed.
- CardsGiven: How many cards the pack gives, defaults to 3.
- *rarities: A sub dictionary written as with as many rarities as needed below.

## Rarities
This is where the cards go, a pack can hold infinitely many of these. It's really hard to make this make sense so check out some of the example packs. The name of the json file is the internal name of the pack so make it good.
- *color: The color this will show up in game as.
- *weight: The weight of the rarity, think of the weight as tickets to a raffle, all the tickets get added together and one is pulled. (EX common: 3, rare: 1, there is a 3/4 chance common is picked and a 1/4 chance rare is picked.).
- *drops: A string list of every card in this rarity. When this rarity gets selected one of these will be picked at random.

# If you make a pack
If you actually got this far thank you! I am hopeful this was helpful and you can use this plugin. If you have any questions or made a pack send it to me on Discord (cheech108). I would love to see people using this plugin :)