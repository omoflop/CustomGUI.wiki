# Resource pack format
- Customizations are declared by creating a `json` in the same directory and name as their texture counterpart.
   - For example, located in `textures/gui`, you would put `icons.json` if you wanted to animate the `icons.png` texture. 
- These `json` files always contain a `cgui` object, with a `type` member.
   - Template: 
```
{
    cgui: {
        type: ""
    }
}
```
