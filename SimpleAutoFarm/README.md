# Planter/Harvester Simple Auto Farm

A lightweight Fabric mod that adds two redstone-controlled farming machines to Minecraft Java Edition. Automate crop planting and harvesting using vanilla redstone, hoppers, and Minecraft's existing crop-growth mechanics.

## Features

This mod introduces the following 2 new blocks:
- Planter: Automatically plants wheat, carrots, potatoes, and beetroot using the corresponding seeds stored in its inventory. Only plants if the tile in front of it is valid (i.e. it is empty dirt) and on riding edge redstone activation (i.e. pressing a button or placing a redstone torch; leaving a redstone torch adjacent to the planter will not continuously perform a plant operation). This block looks and sounds like a vanilla dispenser.
- Harvester: Automatically harvests wheat, carrots, potatoes, and beetroot then immediately picks up and stores all yields of the harvest including the crop itself and any seeds it drops. Only harvests if the tile in front of it is valid (i.e. it is a fully grown wheat, carrot, potato, or beetroot crop) and on riding edge redstone activation (i.e. pressing a button or placing a redstone torch; leaving a redstone torch adjacent to the harvester will not continuously perform a harvest operation). This block looks and sounds like a vanilla piston.

## Supported Minecraft Version

Minecraft Java Edition 26.4

Mod Loader: Fabric 0.20.1

## Installation

1. Install Minecraft Java Edition
2. Install the Fabric Loader for the supported Minecraft version
3. Install the Fabric API
4. Download the Simple Auto Farm JAR
5. Place both the Fabric API JAR and the Simple Auto Farm JAR in your Minecraft mods/ folder
6. Launch Minecraft using your Fabric installation

For direct download links for both JAR files, feel free to use my public Google Drive folder [Simple Auto Farm Builds](https://drive.google.com/drive/folders/14Ixd6FywGZqPmS786JoRhZGo7dGhyl8L?usp=drive_link).

## Tutorial

- Place a planter or harvester facing the farmland and crop you want it to interact with.
- Supply the planter with the appropriate seeds using its inventory or a hopper.
- Connect each machine to a redstone circuit. Every new off-to-on redstone transition triggers one operation.
- The harvester collects mature crops into its inventory, where hoppers can extract the resulting yields.

## License

This project is available under the CC0 license. Feel free to learn from it and incorporate it in your own projects.

## Credits

Created by Alex Kastanek (Coma Toast, hondro147, alexkastanek0)

Source code available on [GitHub](https://github.com/alexkastanek0/MinecraftMods/tree/master/SimpleAutoFarm)