The GPhone library is primarily used to make it easier for developers when creating Apps and dependencies.
Listed below are some variables that you should NOT change, but you can return if you want to.
```lua
GPhone.Width                                       -- The width of the phone screen
GPhone.Height                                      -- The height of the phone screen
GPhone.Ratio                                       -- The screen width divided by height
GPhone.Resolution                                  -- The screen height divided by 830

GPhone.CursorPos                                   -- Returns the "real" x and y coordinates. Use GPhone.GetCursorPos() instead to support all resolutions.
GPhone.CursorEnabled                               -- Whether the cursor is enabled
```
Listed below are a few useful functions you can easily use inside or outside your App.
```lua
GPhone.SetAllAppData( table, app )                 -- Save data for a specific app (Leave empty for current app)
table = GPhone.GetAllAppData( app )                -- Retrieve all data from an app (Leave empty for current app)

GPhone.SetAppData( key, value, app )               -- Save data with the key tied to the app (Leave empty for current app)
var = GPhone.GetAppData( key, def, app )           -- Retrieve data with the key tied to the app (Leave empty for current app)

GPhone.ClearAllAppData( app )                      -- Clear all data from a specific app (Leave empty for current app)

GPhone.SetData( key, value )                       -- Save data with the specific key
var = GPhone.GetData( key, def )                   -- Retrieve the data with the specific key or 'def' if nothing was found

GPhone.HookSharedData( key, func )                 -- Create a hook that is called every time you retrieve data with the specific key (WIP)
GPhone.SendSharedData( ply, key, table )           -- Send a table of data to a specific player with a unique key (WIP)
table = GPhone.GetSharedData( key, def )           -- Retrieve shared data of the specific key or 'def' if nothing was found (WIP)

x,y = GPhone.GetCursorPos()                        -- Returns the x and y coordinates of the cursor.

GPhone.RunApp( name )                              -- Runs or focuses the app with the name. Returns the root-panel on success, otherwise returns false
GPhone.StopApp( name )                             -- Stop the app with the name. Returns true on success, otherwise returns false

GPhone.FocusApp( name )                            -- Focus a specific app. Returns the root-panel on success, otherwise returns false
GPhone.FocusHome()                                 -- Focus the home screen. Returns nil

GPhone.InstallApp( name )                          -- Install an app. Returns true on success, otherwise returns false
GPhone.UninstallApp( name )                        -- Uninstall an app. Removes the app-file if it is a clientside app. Returns true on success, otherwise returns false

GPhone.InputText( enter, change, cancel, text )    -- Start a text-input with enter, change and cancel functions
GPhone.CloseInput()                                -- Close the text-input (doesn't call the cancel function)
string = GPhone.GetInputText()                     -- Get the text from the text-input in real-time
GPhone.SetCaretPos( pos )                          -- Sets the position of the caret
pos = GPhone.GetCaretPos()                         -- Returns the position of the caret

GPhone.StartMusic( url )                           -- Start playing music from the URL/path provided
GPhone.StopMusic()                                 -- Stop any music currently playing
GPhone.ToggleMusic( play )                         -- Pause or play music
GPhone.ChangeVolume( vol )                         -- Change the music volume (0-1)
table = GPhone.GetMusic()                          -- Returns a table containing data for the music

GPhone.EnableSelfie( bool )                        -- Enable selfie-mode. Thirdperson arm stretches forward in a 'pistol' stance
bool = GPhone.SelfieEnabled()                      -- Whether selfie-mode is enabled or not.

GPhone.Vibrate()                                   -- Makes the phone vibrate for a short time (WIP)
mat = GPhone.RenderCamera( fov, front, pre, post ) -- Renders a view from the camera (front or back), returns the material of the rendertarget

GPhone.DownloadApp( url, post )                    -- Downloads an app from the provided URL. The 2nd argument can be a function which will be called after the app is installed
GPhone.DownloadImage( url, size, css )             -- Downloads an image from the provided URL with given size and stylesheet
GPhone.GetImage( url )                             -- Gets the downloaded image or a default texture if not found
```

The rest of the functions in the library, while useful in some cases, should not be accessed unless absolutely needed. They are mainly used for the core parts of the phone and are undocumented for a reason.

[Continue to Hooks](https://github.com/KredeGC/GPhone/wiki/Hooks)