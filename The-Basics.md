To start creating apps for the addon, you need a directory to place your code in. You have a couple of options.

* You can place code in `lua/gpapps/` to have the apploader load and distribute them automatically
* You can place code in any clientside lua directory and use `GPhone.AddApp(name, table)` to add it manually
* You can place code in `data/gphone/apps/` as .txt files, though this only works if `gphone_csapp` is enabled and they will only be available to you

If you choose to place code in `lua/gpapps/` or `data/gphone/apps/`, the APP-table will be made automatically and the apploader will load it accordingly. This makes it easier if your addon adds a lot of apps to the phone or you're just quickly testing an app.

On the other hand if you're looking to add a single app it might be easier to use the `GPhone.AddApp` function.
