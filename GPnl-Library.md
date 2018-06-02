The GPnl library contains the fundamental functions for creating panels for an App.
Currently the library consists of 4 functions:
`GPnl.AddPanel(parent, type)`, `GPnl.DoAnimation(frame, time, anim, stop)`, `GPnl.AddType(name, func)` and `GPnl.GetTypes()`.

`GPnl.AddPanel(parent, type)` will create a panel with the specified type inside the parent panel. A short summary of each panel-type is written here
* `panel` is the most basic panel with nothing changed. This is the best panel to use if you want to customize it fully.
* `frame` has a few functions that make it easy to switch windows. `AddTab(name, type)` and `OpenTab(name, time, newanim, oldanim)`.
* `toggle` has a default Paint function and calls `OnChange()` when clicked.
* `scroll` is used when creating scrollable objects and has a default `OnScroll()` function.
* `textentry` is a preset for an editable text-field. Has a few callback functions like `OnEnter(value)`, `OnChange(value)` and `OnCancel()`.
* `html` has an HTML-panel when initialized, also has a default scroll function. `Init()` needs to be called after setting the size of the panel.

If you want to add a custom panel-type you can use `GPnl.AddType(name, func)`. `name` is the name of the panel-type. `func` is the function that will be called every time a panel with that type is created and has `panel` as the first and only argument. This function can only be called once per name/session and cannot override other panel-types. Once it's initialized you'll need to restart the map for any changes to take effect.

You can also get all panel-types using `GPnl.GetTypes()`.

`GPnl.DoAnimation(frame, time, anim, stop)` will perform an animation on the given panel.
The animation can be a string pointing to a predefined animation or a function.
`frame` is the frame, `time` is the number of seconds the animations runs, `anim` is the animation and `stop` is a callback function for when the animation has ended.

[Continue to Panel structure](https://github.com/KredeGC/GPhone/wiki/Panel-structure)