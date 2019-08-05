The GPhone features the ability to publish Apps for other people to use (At least for now, we'll see how it goes).
To publish an App you need to visit the [GPhone website](http://gphone.icu).
![Uploader](https://raw.githubusercontent.com/KredeGC/GPhone/master/tutorial/home.png)

Once on the page click "App Uploader" in the bottom-right corner and login using Steam.
Once logged in you can paste your APP-table into the appropriate text-field and click "Upload App".
![Uploader](https://raw.githubusercontent.com/KredeGC/GPhone/master/tutorial/publish.png)

All of this can also be done via the in-game 'AppBuilder' which you can download. The AppBuilder will ask you to log in and then proceed to publish the App.

After this your App should be available in the in-game AppStore after a quick refresh. If not, continue to the section below for debugging.

### Restrictions and requirements
The App Uploader reads the APP-table and looks for a few required keys. If it doesn't find these keys it will burst out an error and won't publish the App. `APP.Name` and `APP.Icon` are the 2 required fields in the process while `APP.Author` is optional. Any deviation from this will also result in an error. The App uploader has a limit of 50 kilobytes, exceeding this will also prompt an error.

**This** will work:
```lua
APP.Name = "MyTestApp" -- You can still place comments after the declaration
APP.Author = "TesterChester" -- Optional. Will be your Steam alias if not defined
APP.Icon = "http://example.com/icon.png"
```

**This** will **NOT** work:
```lua
local appdeviation = APP -- Creating a local version of the APP-table and populating it is a deviation
appdeviation.Name = "My".."TestApp" -- Concatting will also result in a failure
appdeviation.Author --[[Won't work]] = "TesterChester" -- Comments before the declaration fails as well
appdeviation.Icon = 'http://example.com/icon.png' -- Using single-quotes instead of double quotes won't work
```

### List of error messages
* `The APP-table cannot be left empty` - Appears when no code was provided to upload.
* `The APP-table cannot exceed 50 kilobytes` - Appears when the upload-limit has been exceeded.
* `APP.Name cannot be left empty` - Appears when no name was found. (See Errors and structure above)
* `APP.Name cannot be more than 14 characters` - Appears when name exceeds 14 characters length.
* `APP.Name must contain at least one valid ASCII character` - Appears when the name consists entirely of non-ASCII characters
* `APP.Icon cannot be left empty` - Appears when no icon was found.
* `APP.Icon leads to an invalid address` - Appears when the icon could not be reached at the address.

### Custom files
The App uploader is **NOT** able to upload custom files like textures, sounds or models. It doesn't even upload the actual file, it just uploads the code you paste into it. What you *can* do is make the App itself download the required files in some way, like using [`steamworks.Download`](https://wiki.garrysmod.com/page/steamworks/Download) and then mounting it using [`game.MountGMA`](https://wiki.garrysmod.com/page/game/MountGMA), though I'm not going into detail on that.

### Naming
If the name of the App contains special characters they will be stripped from the actual appname (except space which will be replaced with `_`). This means that overriding one of your previous Apps can easily happen if you're not careful with your naming, especially if you're using non-ASCII characters. The name also has a character limit of 14.
```lua
APP.Name = "UniqueApp"         -- Will become "uniqueapp"
APP.Name = "Unique-App"        -- Will become "uniqueapp" and thus override the one above
APP.Name = "Unique App"        -- Will become "unique_app" and thus won't override the existing App
APP.Name = "MySuperAwesomeApp" -- Will error due to the character limit being exceeded
```

### Downloading
Any user will have full access to the source-code of all Apps in order for them to form a better decision on whether to download the App or not. This is due to the nature of the addon allowing App-developers full control of client-side scripts, hence a lot of malicious Apps can appear.

### Spam-upload and multiple copies
The first person to upload an App will have the right to keep that App open and public, granted it isn't malicious, phishy or otherwise harmful. Any attempts at spam-uploading the same source-code will be deleted and the users blocked if necessary.

### Updating
Updating an App is the same procedure as uploading it. All you have to do is make sure the name of the App is persistent and that you are logged into the same account as the first time you uploaded it. Otherwise it will upload it as a new App with a different appname and ID under the account that uploaded it.

### Rating
Users can freely rate any apps that are published on the in-game AppStore. The system is IP-based so users won't have to login every time they want to rate an App, which also incidentally restricts multiple people from the same network from voting :(. App developers are in no way able to restrict this, so either take the criticism or don't upload it.

### Deletion
Developers are able to delete any and all of their Apps from the store via the [My Apps](http://gphone.icu/myapps) page, but any Apps already downloaded by users will not be deleted. I will also personally delete any Apps which I find harmful or annoying to the users and block those creators from uploading again if I deem it necessary. If you see malicious, spammy or otherwise annoying Apps, report them to me.