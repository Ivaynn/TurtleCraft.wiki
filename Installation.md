# How to Install

1. Download the data pack [here](https://github.com/Ivaynn/TurtleCraft/releases)
2. Find the "datapacks" folder of your world:
    - Singleplayer (new world): Create New World > More > Data Packs > Open Pack Folder
    - Singleplayer (existing world): Select World > Edit > Open World Folder > "datapacks"
    - Multiplayer: find the world folder in the server files > "datapacks"
3. Move the downloaded zip file to this folder
4. Go back to the game
5. If you're creating a new world, move the data pack from "Available" to "Selected"
6. Enter the world or use `/reload`
7. If installed correctly, you will be able to use `/trigger TurtleCraft`

Using `/gamerule sendCommandFeedback false` makes the chat menu smoother, but may hide important information from other data packs.


<br>

# How to Uninstall

1. Use `/function turtlecraft:admin/uninstall` and click "Yes"
2. Remove the data pack from the "datapacks" folder of your world
3. If you reload before removing this file, you will reinstall the data pack

This removes everything related to the data pack except for entities in unloaded chunks. To remove any remaining turtle entities, use `/kill @e[tag=turtlecraft.turtle]` once their chunks are loaded.