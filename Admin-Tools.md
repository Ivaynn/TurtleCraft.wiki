The admin tools are a set of commands that can be used to manage the data pack. These use `/function` and `/scoreboard` commands, meaning only players with access to these can use them (server operators or worlds with cheats enabled).




# Get Turtle Egg

To give yourself a turtle egg without having to craft it, use this command:

```
/function tc:admin/get_egg
```




# List of Turtles

To see a list of every loaded turtle, use this command:

```
/function tc:admin/turtle_list
```

This list includes information about each turtle, such as its name, status, owner, fuel, id, position and dimension.

Displays some general statistics, such as the total amount of turtles that have been created, how many of those are in loaded and unloaded chunks, and how many have been removed for being invalid.




# Data Pack Options

To view a list of options for the data pack, you can use this command:

```
/function tc:admin/options
```

The performance options are the most important when trying to reduce lag caused by the data pack:

| Option | Value | Default | Description |
|--|--|--|--|
| max_turtle_count | ≥1 | 100 | Stops turtle spawns after reaching this threshold |
| max_actions_tick | ≥1 | 20 | Global action limit per tick - all turtles contribute to the action count |
| max_length | ≥1 | 999 | Maximum program length, checked only when editing the program |
| skip_purple_delay | 0/1 | 1 | Ignore action delay for `if`, `unless`, `line`, `counter`, `empty`|
| global_update | 0/1 | 1 | Update loaded turtles every 5 seconds and remove invalid entities |


These options can be used to toggle some functionalities of the data pack:

| Option | Value | Default | Description |
|--|--|--|--|
| ride_turtles | 0/1 | 0 | Allow/disallow players to ride moving turtles |
| use_tools | 0/1 | 1 | Enable/disable equipping turtles with tools |
| use_discs | 0/1 | 1 | Enable/disable saving and loading instructions using music discs |
| use_fuel | 0/1 | 1 | Enable/disable fuel-related features |
| change_appearance | 0/1 | 1 | Enable/disable using certain blocks to change a turtle's appearance |
| locked_turtles | 0/1 | 1 | Enable/disable locking turtles to only allow their owners to edit them |


These options can have a significant impact on game balance and may also affect performance:
| Option | Value | Default | Description |
|--|--|--|--|
| delay_normal | ≥1 | 40 | Delay in ticks for turtle actions without fuel (20 ticks = 1 second) |
| delay_fueled | ≥1 | 15 | Delay in ticks for turtle actions with fuel (20 ticks = 1 second) |
| fuel_multiplier | ≥0 | 100 | Conversion rate from items to fuel points (percentage) |
| limit_directions | 0/1 | 1 | If false (0), all 6 directions can be used in every instruction |
| limit_counter_display | 0/1 | 1 | Counter list in the turtle menu is limited to fit the window |
| launch_strength | ≥0 | 150 | Projectile launch speed, affects trajectory and arrow damage |
| auto_refresh | 0/1 | 0 | Refresh the open page of the turtle menu when the player is nearby |
| paused | 0/1 | 0 | If set to 1, turtles won't execute instructions |

To edit these options, click them in chat and type your value:

```
/scoreboard players set limit_directions tc.options 0
```

You can quickly toggle `paused` using `/function tc:admin/toggle`




# Update Loaded Turtles

To force an update of every loaded turtle, use this command:

```
/function tc:admin/global_update
```

Turtles update automatically every time they move, run an instruction, or are interacted with. However, idle turtles don't update automatically in order to improve performance.

This can be useful when the entities that make up a turtle become de-synchronized, which may occur if they move in unexpected ways (such as a player using the `/tp` command on them). This also detects invalid turtles (missing entities, invalid ID, etc.) and removes them.





# Uninstall

To uninstall the data pack, use this command:

```
/function tc:admin/uninstall
```

This removes everything related to the data pack, including turtles in loaded chunks (dropping all the items).

Turtles in unloaded chunks can't be removed, but you can use `/kill @e[tag=tc.turtle]` to remove them once they are loaded again. This will drop their items, but the equipped tool will have a hidden tag that will make the item invalid if the data pack is installed again.

If the data pack isn't removed from the world files, reloading the world will reinstall it.
