A panel, just like the APP-table, consists of variables and functions.
This means that you can store your own functions and variables if needed.
There are a few default functions that a panel has once created, these should not be overriden:
```lua
Panel:SetVisible( bool )      -- Whether the panel should be visible or not (affects child panels)
bool = Panel:GetVisible()     -- Whether the panel is currently visible or not

Panel:SetPos( x, y )          -- Sets the x and y coordinates of the panel
x,y = Panel:GetPos()          -- Returns the x and y coordinates of the panel

Panel:SetWidth( w )           -- Sets the width of the panel
w = Panel:GetWidth()          -- Returns the width of the panel

Panel:SetHeight( h )          -- Sets the height of the panel
h = Panel:GetHeight()         -- Returns the height of the panel

Panel:SetSize( w, h )         -- Sets the width and height of the panel
w,h = Panel:GetSize()         -- Returns the width and height of the panel

Panel:Clear()                 -- Removes all children from the panel. Calls `OnRemove` on every child
Panel:Remove()                -- Removes this panel from it's parent. Calls `OnRemove` on this panel

Panel:SetParent( parent )     -- Sets the panel's parent
parent = Panel:Getparent()    -- Returns the parent of the panel
child = Panel:GetChildren()   -- Returns all the children of the panel
```
Likewise there are also a few callback functions that you are encouraged to override:
```lua
Panel:Paint( x, y, w, h )     -- Function to draw on the panel (x and y are not needed unless you change the viewport)
Panel:OnClick( bool )         -- Called when the user clicks or long-clicks on this panel. 'bool' is true if the click was a long-click
Panel:OnScroll( num )         -- Called when the user scrolls with his mouse. The number is -1 for up and 1 for down
Panel:OnRemove()              -- Called before this panel is removed (no panels are removed at this point)

Panel:Hover()                 -- Called when the cursor moves over this panel (doesn't work for the moment)
Panel:StopHover()             -- Called when the cursor moves out of this panel (doesn't work for the moment)
```

[Continue to Panel types](https://github.com/KredeGC/GPhone/wiki/Default-panel-types)