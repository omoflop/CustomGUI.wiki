# Container Type
- Swaps GUI textures based on what container the player is using.
    - Allows for custom textures based on shulker box colors, furnace variants, etc.
- The type is `"container"`

- Container type files don't need to be named the same as their original texture, and instead are named the same as the new texture they should inherit.
    - For example, if you had a custom texture called `some_cool_thing.png`, you'd name the file `some_cool_thing.json`.
    - Container type files must be located in `textures/gui/container`


- To determine which block the custom texture should be for, add a `block` member, which contains a block identifier.
    - Optionally you can add a `state` member, which allows for filtering which states the block needs to have it's custom GUI.

### Examples
```
{    
    "cgui": {
        "type": "container",
        "block": "minecraft:blast_furnace"
    }
}
```

```
{
    "cgui": {
        "type": "container",
        "block": "minecraft:chest",
        "state": {
            "type": "single"
        }
    }
}
```