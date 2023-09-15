# Importing Instructions

If you want to import pre-made programs, use `/trigger tc.trigger set 1`, replacing `1` with numbers up to `5` will import some examples included with the data pack:

| ID | Description |
|--|--|
| 1 | Dig an 8x8 hole down |
| 2 | Place an oak sapling. Once it grows, collect the logs and restart. Requires oak saplings |
| 3 | Build and maintain a carrot farm. Requires dirt, carrots and an equipped hoe |
| 4 | Move in random directions |
| 5 | Go to specific coordinates: "target_x", "target_y", "target_z" |

If you want to import a different program, follow [this section](#editing-pre-made-programs).




# Exporting Instructions

To export a program from a turtle, you can use the **F3 + I** key combination while facing the turtle to copy its data to your clipboard. From there, you can paste it into a text editor and find the `Instructions` list, which should be inside `ArmorItems`.

Alternatively, you can save a turtle's program to a music disc by sneaking and hitting the turtle with the disc. You can then see the instructions stored in the disc by using `/data get entity @s SelectedItem.tag.Instructions` and then copy it from your chat log. If you don't see the chat message, make sure the gamerule `sendCommandFeedback` is set to `true`.

You should end up with something like this:

```
[{PauseOnError: 1b, AutoFuel: 1b, SafeMine: 1b, Locked: 1b, ShowText: 0b, AutoMine: 1b, DamagePlayers: 0b}, {A: {direction: "forward"}, C: 1}, {A: {item: "minecraft:stone", direction: "down"}, C: 5}, {A: {operation: "set", line: 1}, C: 95}]
```

You can share this list with someone and they will be able to import the program into their world.




# Editing Pre-made Programs

For this section you'll need to edit your copy of the data pack. Inside the data pack files, go to the `data/tc/functions` folder and open `import.mcfunction`. Add a new line at the end with the command below, where `[...]` is a list of instructions like the one in the example above and `<your chosen ID>` is a unique numeric ID (a positive integer).

```
execute if score @s tc.trigger matches <your chosen ID> run data modify storage tc:tmp item.tag.Instructions set value [...]
```

Save your changes, go back to the game and use `/reload`. Now anyone in your world (or server) can import the instructions you just saved. To do that, hold a music disc and use the following command, where `<your chosen ID>` is the numeric id you defined above.

```
/trigger tc.trigger set <your chosen ID>
```

