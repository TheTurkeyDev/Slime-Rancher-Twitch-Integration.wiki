# Actions
Below are all of the actions that you can add to your Events.txt file. All of the code examples are excerpts 
### Spawn Objects from inside the actions list. Any time you see parentheses, they contain a comment/ description of what you should replace them with.
```
{
    "type": "spawn_object",
    "objectId": (# ID of the object spawm. [List of ID's](https://github.com/Turkey2349/Slime-Rancher-Twitch-Integration/blob/master/SlimeRancherTwitchIntegration/Game%20Dumps/objects.txt); Integer; Default:0),
    "count": (number of objects to spawn; Integer; Default:1)
}
```
Example:
```
{
    "type": "spawn_object",
    "objectId": 13001,
    "count":3
}
```