The GPnl library contains the fundamental functions for creating interactable objects in an App.
Currently the library consists of 4 functions:
`GPnl.AddPanel(parent, type)`, `GPnl.DoAnimation(frame, time, anim, stop)`, `GPnl.AddType(name, func)` and `GPnl.GetTypes()`.

### GPnl.AddPanel
`GPnl.AddPanel(parent, type)` will create a panel with the specified type inside the `parent` panel and return the newly created panel. If `type` is not specified it will default to "panel".

### GPnl.AddType
If you want to add a custom panel-type you can use `GPnl.AddType(name, func)`. `name` is the name of the panel-type. `func` is the function that will be called every time a panel with that type is created and has `panel` as the first and only argument. These panel-types can then be used with `GPnl.AddPanel()` just like any other panel, though be warned that panel-types override eachother if they have the same name, so make it unique.

### GPnl.GetTypes
You can also get a table of all panel-types using `GPnl.GetTypes()`. The key identifier for each entry is the panel-type, the value is their function. This returns the real table, not a copy, which means you can accidentally change it if you're not careful.

### GPnl.DoAnimation
`GPnl.DoAnimation(panel, time, anim, post)` will perform an animation on the given panel.
The animation can be a string pointing to a predefined animation or a function.
`panel` is the panel to animate, `time` is the number of seconds the animation takes, `anim` is the animation and `post` is a callback function for when the animation has ended with `panel` as the only argument.

[Continue to Panel structure](https://github.com/KredeGC/GPhone/wiki/Panel-structure)