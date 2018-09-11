The GPhone features the ability to publish Apps for other people to use (At least for now, we'll see how it goes).
To publish an App you need to visit the [GPhone website](http://gphone.icu).
![Uploader](https://raw.githubusercontent.com/KredeGC/GPhone/master/tutorial/home.png)

Once on the page click "App Uploader" in the bottom-right corner and login using Steam.
Once logged in you can paste your APP-table into the appropriate text-field and click "Upload".
![Uploader](https://raw.githubusercontent.com/KredeGC/GPhone/master/tutorial/publish.png)

Your App should now be available in the in-game AppStore and should be visible to everyone. If not, continue to the section below for debugging.

### Errors and structure
The App Uploader automatically reads the APP-table and looks for a few required keys. If it doesn't find these keys it will burst out an error and won't publish the App. `APP.Name` and `APP.Icon` are the 2 required fields in the process while `APP.Author` is optional. Any deviation from this will also result in an error.

**This** will work:
```lua
APP.Name = "MyTestApp"
APP.Author = "TesterChester"
APP.Icon = "http://example.com/icon.png"
```

**This** will **NOT** work:
```lua
local appdeviation = APP -- Creating a local version of the APP-table and populating it is a deviation
appdeviation.Name = "My".."TestApp" -- Concatting will also result in a failure
appdeviation.Author = "TesterChester" -- This will not result in an error but will instead be ignored during publishing
APP.Icon = "http://example.com/icon.png" -- This line is the only correct one
```

### Rating
Users can freely rate any apps that are published on the in-game AppStore. Currently no way of removing published Apps from the AppStore exist, so you'll have to deal with the criticism for now.