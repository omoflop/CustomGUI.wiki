# GUI Animation
- You can animate any texture located in `textures/gui`
- The type is `"animation"`
  - Optionally, you can add a `rate` member, which slows down the animation the higher the value is.
- To define what frames the animation will use, add a `frames` member, which is an array of strings referring to each frame's texture
  - These textures should be in the same directory as the `json` file

### Example
```
{
    "cgui": {
        "type": "animation",
        "rate": 10,
        "frames": [
            "widgets_0.png",
            "widgets_1.png",
            "widgets_2.png",
            "widgets_3.png",
            "widgets_4.png",
            "widgets_5.png"        
        ]
    }
}
```