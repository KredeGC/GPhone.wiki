The APP structure is a table containing essential information about a given App.
Apps can either be added using the `GP.AddApp( name, APP )` function or by placing the app in the `/gpapps/` folder.
Below are some values which need to be filled in before the app is added

```lua
APP.Name                                          -- The name of the App which will be displayed in the AppStore
APP.Icon                                          -- The icon. Can point to a local file or an online file
```

Below are the non-essential keys, that you are still encouraged to add, but aren't necessary.
```lua
APP.Author                                        -- The name of the author
APP.Negative                                      -- Whether the App should use negative top-colors or not
```

An app wouldn't really be worth it without some functions to be run, right?
Down below are some functions that you are encouraged to override.
```lua
function APP.Run( frame, w, h )                   -- Called when the App is first opened (root-panel, width, height)
function APP.Think( frame, w, h )                 -- Called every time the SWEP.Think function is called (Prediction is removed)
function APP.Stop( frame )                        -- Called when the App is closed entirely
```

[Continue to GPnl Library](https://github.com/KredeGC/GPhone/wiki/GPnl-Library)