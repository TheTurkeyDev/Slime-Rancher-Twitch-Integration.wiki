# Actions
Below are all of the actions that you can add to your Events.txt file. All of the code examples are excerpts from inside the actions list. Any time you see parentheses, they contain a comment/ description of what you should replace them with.

## Table Of Contents
* [Spawn Objects](#spawn-objects)
* [Downgrade Plot](#downgrade-plot)
* [Inventory Bomb](#inventory-bomb)
* [Adjust Money](#adjust-money)
* [Push](#push)
* [Shoot Gun](#shoot-gun)
* [Day Night Toggle](#day-night-toggle)
* [Stat Edit](#stat-edit)

## Spawn Objects
Spawns the given object in the world at the players location. [List of ID's](https://github.com/Turkey2349/Slime-Rancher-Twitch-Integration/blob/master/Game%20Dumps/objects.txt)

* **type**: spawn_object
* **objectId**: (ID of the object spawn; Integer; Default:0)
* **count**: (number of objects to spawn; Integer; Default:1)

Example:
```
{
    "type": "spawn_object",
    "objectId": 13001,
    "count":3
}
```

## Downgrade Plot
Removes High Walls upgrade, Air Net upgrade, and Solar Shield upgrade from a random set amount of plots.

* **type**: downgrade_plot
* **duration**: (length in seconds until the plot is reset to it's initial state from before the action; Integer; Default:10)
* **numberOfPlots**: (number of plots that will be randomly chosen to be affected; Integer; Default:1)
* **removeAllWalls**: (Set to true if you would like the action to remove all walls. false if you would like for the default single high walls to remain; Boolean; Default:true)

Example:
```
{
    "type": "downgrade_plot",
    "duration": 30,
    "numberOfPlots":1,
    "removeAllWalls":false
}
```

## Inventory Bomb
Drops all items out of the players inventory and puts it in the world.

Example:
```
{
    "type": "inventory_bomb"
}
```

## Adjust Money
Gives or takes some amount of money from the player.

* **type**: adjust_money
* **amount**: (The amount of money to give or take. Less than 0 = take, Grater than 0 = Give; Integer; Default:0)

Example:
```
{
    "type": "adjust_money",
    "amount": 100
}
```

## Push
Pushes the player around.

* **type**: push
* **forceMin**: (The minimum amount of force to push the player with. Start with around 0.1; Float; Default:0)
* **forceMax**: (The maximum amount of force to push the player with. Start with around 0.3; Float; Default:0)

Example:
```
{
    "type": "push",
    "forceMin": 0.1,
    "forceMax": 0.3
}
```

## Shoot Gun
Shoots the players gun.

Example:
```
{
    "type": "shoot"
}
```

## Day Night Toggle
Toggles the day night cycle. Day becomes night, night becomes day.

Example:
```
{
    "type": "day_night_toggle"
}
```

## Stat Edit
Edits various play stats about the player.

* **type**: stat_edit
* **stat**: (The player stat to edit; string; Default:health; Valid Options: "helath", "energy", "rads")
* **action**: (The action to preform to edit the stat; string; Default:"set"; Valid Options: "add", "sub", "set", "max"; Note max does not work for Rads)
* **amount**: (The amount of change to apply. I.e an action of add with stat of health and amount of 5 will add 5 health to the player; int; Default:1)

Example:
```
{
    "type": "stat_edit",
    "stat": "health",
    "action": "add",
    "amount": 5
}
```