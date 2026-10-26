This is a list of all the functions that Genshin Overlayer exposes to extensions to use, and the descriptions of what each does!  Hopefully this should streamline extension making!!!


## `ImGUI_Text`
Displays text.  Just a simple text element, not too much to note here.

**Parameters**:
* `text` - The text to display within the element

**Returns**:
* Nothing.

**Usage**:
```lua
ImGUI_Text("Welcome to my extension!")
```


## `ImGUI_Button`

Displays a button that calls a function when clicked.

**Parameters**:
* `label` - The text displayed on the button
* `callback` - The function to call when the button is clicked

**Returns**:
* Nothing.

**Usage**:
```lua
ImGUI_Button("Click Me", function()
    ImGUI_Text("Button clicked!")
end)
```

## `ImGUI_Image`

Displays an image in the interface.

**Parameters**:
* `textureID` - The texture ID of the image to display
* `width` - The width of the image
* `height` - The height of the image

**Returns**:
* Nothing.

**Usage**:
```lua
local textureID, width, height = LoadTexture("icon.png")
ImGUI_Image(textureID, width, height)
```

## `ImGUI_Checkbox`

Displays a checkbox that can be checked or unchecked.

**Parameters**:
* `label` - The text displayed next to the checkbox
* `value` - The current boolean value of the checkbox

**Returns**:
* The updated boolean value.

**Usage**:
```lua
enabled = ImGUI_Checkbox("Enable feature", enabled)
```

## `ImGUI_SliderFloat`

Displays a slider for selecting a floating-point number.

**Parameters**:
* `label` - The text displayed next to the slider
* `value` - The current value
* `min` - The minimum allowed value
* `max` - The maximum allowed value

**Returns**:
* The updated value.

**Usage**:
```lua
volume = ImGUI_SliderFloat("Volume", volume, 0.0, 1.0)
```


## `ImGUI_SliderInt`

Displays a slider for selecting an integer.

**Parameters**:
* `label` - The text displayed next to the slider
* `value` - The current value
* `min` - The minimum allowed value
* `max` - The maximum allowed value

**Returns**:
* The updated integer.

**Usage**:
```lua
count = ImGUI_SliderInt("Count", count, 1, 100)
```


## `ImGUI_InputText`

Displays a text input field.

**Parameters**:
* `label` - The text displayed next to the input field
* `value` - The current text

**Returns**:
* The updated string.

**Usage**:
```lua
username = ImGUI_InputText("Username", username)
```

## `ImGUI_SameLine`

Places the next interface element on the same line as the previous element.

**Parameters**:
* None.

**Returns**:
* Nothing.

**Usage**:
```lua
ImGUI_Button("One", function() end)
ImGUI_SameLine()
ImGUI_Button("Two", function() end)
```


## `ImGUI_Tooltip`

Displays a tooltip when the mouse hovers over the previous interface element.

**Parameters**:
* `text` - The text to display in the tooltip

**Returns**:
* Nothing.

**Usage**:
```lua
ImGUI_Button("Hover over me", function() end)
ImGUI_Tooltip("This is a tooltip!")
```

## `ImGUI_Separator`

Displays a horizontal separator.

**Parameters**:
* None.

**Returns**:
* Nothing.

**Usage**:
```lua
ImGUI_Text("Section One")
ImGUI_Separator()
ImGUI_Text("Section Two")
```


## `IsProgramHidden`

Checks whether the overlay interface is currently hidden.

**Parameters**:
* None.

**Returns**:
* `true` if the overlay is hidden, otherwise `false`.

**Usage**:
```lua
if IsProgramHidden() then
    return
end
```


## `RegisterKeybind`

Registers a keyboard shortcut that calls a function when pressed.

**Parameters**:
* `key` - The key to bind, using a value from `Keys`
* `callback` - The function to call when the key is pressed
* `flags` - Optional keybind flags, such as `KeybindFlags.ProcessWhileHidden`
* `modifiers` - Optional modifier keys, such as `KeybindModifiers.Alt` or `KeybindModifiers.Ctrl`

**Returns**:
* Nothing.

**Usage**:
```lua
RegisterKeybind(Keys.F1, function()
    ImGUI_Text("F1 was pressed!")
end)
```


## `DeleteKeybind`

Deletes a registered keyboard shortcut.

**Parameters**:
* `key` - The key associated with the keybind to delete

**Returns**:
* Nothing.

**Usage**:
```lua
DeleteKeybind(Keys.F1)
```


## `DefineExtensionSetting`

Creates a setting that users can configure for your extension.  These persist between program executions, and also a very simple way to store **VERY small** amounts of data, if you can't create a file internally (for some reason???), but you very likely won't need to (and shouldn't) store data in them, it's still a option (if you insist??????? idk bro 😭 ). 

**Parameters**:
* `id` - A unique identifier for the setting within the extension
* `label` - The text displayed for the setting
* `type` - The setting type: `"bool"`, `"int"`, `"float"`, or `"string"`
* `defaultValue` - The initial value of the setting
* `min` - Optional minimum value for numeric settings
* `max` - Optional maximum value for numeric settings

**Returns**:
* Nothing.

**Usage**:
```lua
DefineExtensionSetting("enabled", "Enable feature", "bool", true)
DefineExtensionSetting("opacity", "Opacity", "float", 1.0, 0.0, 1.0)
```


## `GetSetting`

Gets the current value of an extension setting.

**Parameters**:
* `id` - The ID of the setting

**Returns**:
* The current setting value, or `nil` if the setting does not exist.

**Usage**:
```lua
local enabled = GetSetting("enabled")
```


## `LoadTexture`

Loads an image file as a texture.

**Parameters**:
* `path` - The path to the image file. Relative paths are resolved from the extension's folder.

**Returns**:
* `textureID` - The texture ID
* `width` - The image width in pixels
* `height` - The image height in pixels

**Usage**:
```lua
local textureID, width, height = LoadTexture("icon.png")
ImGUI_Image(textureID, width, height)
```


## `GetItemIcon`

Gets the icon texture for a Genshin Impact item.

**Parameters**:
* `itemId` - The ID of the item

**Returns**:
* The texture ID of the item's icon.

**Usage**:
```lua
local icon = GetItemIcon(1001)
```

## `GetItemIconById`

Gets item position data by ID in the current implementation. Despite the function's name, this function is registered to `GetItemPositions`, not an icon lookup.

**Parameters**:
* `itemId` - The ID used to find the item's position data
* `state` - The state argument passed to the underlying function

**Returns**:
* The parsed position data as a Lua value, or `nil` if the data cannot be loaded.

**Usage**:
```lua
local positions = GetItemIconById(3)
```


## `CompareImages`

Compares two texture images and returns a similarity score.

**Parameters**:
* `textureID1` - The texture ID of the first image
* `textureID2` - The texture ID of the second image
* `accuracy` - The comparison accuracy setting.  It is a number between 0 & 5, with 0 being the most accurate and 5 being the least accurate.  It is very highly recommend to test and figure out which one you need, as this is a very expensive operation. 

**Returns**:
* A similarity score between `0` and `1`, where higher values indicate more similar images.

**Usage**:
```lua
local similarity = CompareImages(texture1, texture2, 0)
```


## `GetMapView`

Gets information about the currently visible map view.

**Parameters**:
* None.

**Returns**:
* `nil` if the map is not visible. Otherwise, a table containing:
  * `mapId` - The map ID
  * `groupId` - The map group ID
  * `floorId` - The current floor ID
  * `lat`, `lng` - The map coordinates at the view's center
  * `unitsPerPixel` - The map scale
  * `centerX`, `centerY` - The view center in overlay pixels
  * `left`, `top`, `right`, `bottom` - The view bounds in overlay pixels
  * `moving` - Whether the map is moving

**Usage**:
```lua
local map = GetMapView()

if map then
    ImGUI_Text("Current map: " .. tostring(map.mapId))
end
```

## `FollowMapWhileMoving`

Enables map-following behavior while the map is moving. This function must be called repeatedly from the extension's update function to maintain the behavior.

**Parameters**:
* None.

**Returns**:
* Nothing.

**Usage**:
```lua
function Update()
    FollowMapWhileMoving()
end
```

## `GetPlayerPosition`

Gets the player's current position on the map, detected from the game's minimap. The minimap is only monitored while this function is being called, so initial calls may return `found = false` while detection starts. If `found` is `false`, the coordinates represent the player's last known position, and `age` indicates how many seconds ago they were detected.

**Parameters**:
* None.

**Returns**:
* A table containing the following fields:
  * `found` - Whether the player is currently detected at the reported position.
  * `state` - The detection state. Can be `"none"`, `"near"`, `"searching"`, `"nowhere"`, or `"domain"`, indicating why the player is not currently detected.
  * `age` - How many seconds ago the player was last detected.
  * `mapId` - The map ID, or `0` if the player has never been detected.
  * `groupId` - The map group ID.
  * `floorId` - The floor ID.
  * `lat` - The player's latitude on the map.
  * `lng` - The player's longitude on the map.
  * `unitsPerPixel` - The number of map units represented by one pixel at the current minimap zoom level.
  * `left` - The left edge of the minimap's bounding square, relative to the overlay window.
  * `top` - The top edge of the minimap's bounding square, relative to the overlay window.
  * `right` - The right edge of the minimap's bounding square, relative to the overlay window.
  * `bottom` - The bottom edge of the minimap's bounding square, relative to the overlay window.
  * `centerX` - The horizontal center of the minimap's bounding square, relative to the overlay window.
  * `centerY` - The vertical center of the minimap's bounding square, relative to the overlay window.
  * `radius` - The radius of the minimap's bounding circle, in pixels.

**Usage**:
```lua
local position = GetPlayerPosition()

if position.found then
    ImGUI_Text("Player position: " .. position.lat .. ", " .. position.lng)
else
    ImGUI_Text("Player not currently detected: " .. position.state)
end

ImGUI_Text("Map ID: " .. position.mapId)
ImGUI_Text("Last seen: " .. position.age .. " seconds ago")
```
