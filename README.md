![Chest Locator](https://raw.githubusercontent.com/HexoMod/Chest-Locator/master/img/mod.png)

**Chest Locator** highlights the chests, barrels and shulker boxes around you, even through walls, with a color that depends on how far away they are. Handy when you clear a mineshaft, a stronghold or an ancient city and don't want to leave any loot behind.

![Chest Locator](https://raw.githubusercontent.com/HexoMod/Chest-Locator/master/img/screenshot01.png)

## Features

- Works with every vanilla container: chest, trapped chest, ender chest, minecart with chest, shulker box and barrel
- Containers stay visible through blocks
- 3 distance tiers (short, close, far), each with its own colors
- Edge, outline and fill colors (with transparency) and line width can be changed for each container type
- Each container type can be turned on or off
- A small notification tells you when a new version is available

![Chest Locator](https://raw.githubusercontent.com/HexoMod/Chest-Locator/master/img/screenshot02.png)

## How to use

Nothing to set up: open a world and the containers are highlighted.

| Key / command | Action |
|---|---|
| **L** | Open the options screen |
| *(no default key)* | Show / hide the overlay, bind it in *Options > Controls* |
| `/chestlocator toggle` | Show / hide the overlay |
| `/chestlocator enable <type>` / `disable <type>` | Turn one container type on or off |
| `/chestlocator color <type> <tier> <edge/outline/fill> <#RRGGBBAA>` | Change a color |
| `/chestlocator color reset` | Restore the default colors |

## Installation

| | |
|---|---|
| **Minecraft** | 1.21.1 to 26.3 (except 1.21.9) |
| **Loaders** | Fabric, Quilt, NeoForge, Forge |
| **Dependencies** | [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api) on Fabric / Quilt, none on NeoForge / Forge |
| **Side** | Client only |

Put the jar for your Minecraft version and loader in your `mods` folder.

## Single player only

Chest Locator is not meant for cheating: it only works in single player and stays disabled on servers.

## Other mods by HexoMod

- [Spawner Locator](https://www.curseforge.com/minecraft/mc-mods/spawner-locator): highlights spawners and trial spawners
- [Mob Locator](https://www.curseforge.com/minecraft/mc-mods/mobs-locator): highlights mobs through walls
- [WorldEditCUI Forge Edition 3](https://www.curseforge.com/minecraft/mc-mods/worldeditcui-forge-edition-3): shows your WorldEdit selections in-game
