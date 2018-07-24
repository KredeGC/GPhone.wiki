To start creating apps for the phone, you need a file to place your code in. You have a couple of options.

* You can place code in `lua/gpapps/` to have the apploader load and distribute them automatically
* You can place code in any clientside lua directory and use `GPhone.AddApp(name, table)` to add it manually
* You can place code in `data/gphone/apps/` as .txt files, though this only works if `gphone_csapp` is enabled and they will only be available to you

If you choose to place code in `lua/gpapps/` or `data/gphone/apps/`, the APP-table will be made automatically and the apploader will load it accordingly. This makes it easier if your addon adds a lot of apps to the phone or you're just quickly testing an app.
This is how an app-file could look if it was placed in one of the above directories.
```lua
APP.Name     = "TestApp"
APP.Negative = true
APP.Icon     = "vgui/icons/testicon"
APP.Run      = function(frame, w, h, ratio)
    print("it works")
end
```

On the other hand if you're looking to add a single app it might be easier to use the `GPhone.AddApp` function.
This can be done from any clientside lua file.
The above app-file could thus be written as follows, if it was placed in a clientside environment.
```lua
local APP    = {} -- Note that the APP-table needs to be defined beforehand
APP.Name     = "TestApp"
APP.Negative = true
APP.Icon     = "vgui/icons/testicon"
APP.Run      = function(frame, w, h, ratio)
    print("it works")
end
GPhone.AddApp( "testapp", APP ) -- We manually add it here
```
An important thing to remember is that apps are not automatically updated if the code has changed. You'll have to do that manually using the `gphone_reloadapps` command or pressing the 'Reload Apps' button in the sandbox Admin Settings.

When encountering errors in your code the bugreporter may appear on screen. Do **NOT** send a bugreport with your error unless it's something that's clearly wrong with the addon itself and not your doing. After attempting to fix the error you should always use `gphone_log_wipe` and run your code again. If the log still has the old error and encounters it again, it will NOT write it in the log, and thus won't show any errors, even though your code still doesn't work as intended.

[Continue to APP Structure](https://github.com/KredeGC/GPhone/wiki/APP-Structure)