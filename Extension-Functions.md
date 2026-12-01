This is a list of all the functions that Genshin Overlayer exposes to extensions to use, and the descriptions of what each does!  Hopefully this should streamline extension making!!!


## `ImGUI_Text`
Displays text.  Just a simple text element. 

**Parameters**:
* `text` - The text to display within the element
* `style` - (Optional) The look of the text.  Comprehensive information here: [GUI styling](https://github.com/PocketEsoptron/PocketEsoptron/wiki/Extension-Formatting-and-Design#the-style-parameter)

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
* `style` - (Optional) The look of the text.  Comprehensive information here: [GUI styling](https://github.com/PocketEsoptron/PocketEsoptron/wiki/Extension-Formatting-and-Design#the-style-parameter)

**Returns**:
* Nothing.

**Usage**:
```lua
ImGUI_Button("Click Me", function()
    ImGUI_Text("Button clicked!")
end)

ImGUI_Button("Sync", function() startSync() end, { look = "main", busy = syncing and "Syncing..." })
```

## `ImGUI_Image`

Displays an image in the interface.

**Parameters**:
* `textureID` or `url` - The texture ID of the image to display, OR a URL string.  URLs will fail unless the extension has been granted Network Access.
* `width` - The width of the image
* `height` - The height of the image
* `style` - (Optional) This one is different from most, instead of styling the only options are `onClick`.  Example: `{onClick=function()end}`  Comprehensive information here: [GUI styling](https://github.com/PocketEsoptron/PocketEsoptron/wiki/Extension-Formatting-and-Design#the-style-parameter)

**Returns**:
* Nothing.

**Usage**:
```lua
local textureID, width, height = LoadTexture("icon.png")
ImGUI_Image(textureID, width, height)

ImGUI_Image("https://example.com/pic.png", 128, 128, { onClick = function() print("clicked") end })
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
* `style` - (Optional) The look of the element.  This one currently does not have information on it. Comprehensive information here: [GUI styling](https://github.com/PocketEsoptron/PocketEsoptron/wiki/Extension-Formatting-and-Design#the-style-parameter)

**Returns**:
* The updated string.

**Usage**:
```lua
username = ImGUI_InputText("Username", username)

local text, how = ImGUI_InputText("Name", name, { hint = "Type here", confirm = true })
name = text
if how == "enter" then save(name) end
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

## `GetMapGrid`

Gets grid information for a map.

**Parameters**:
* `mapId` - The ID of the map

**Returns**:
* `nil` if the map grid is unavailable. Otherwise, a table containing:
  * `cols` - Number of columns
  * `rows` - Number of rows
  * `tileSize` - Size of each tile
  * `originX`, `originY` - Grid origin coordinates

**Usage**:
```lua
local grid = GetMapGrid(2)

if grid then
    ImGUI_Text("Columns: " .. tostring(grid.cols))
end
```

## `GetMapTile`

Gets the texture for a specific map tile.

**Parameters**:
* `mapId` - The ID of the map
* `x` - The tile's X coordinate
* `y` - The tile's Y coordinate
* `size` - The requested tile size

**Returns**:
* The tile texture ID.

**Usage**:
```lua
local tile = GetMapTile(2, 0, 0, 256)
```




## `GetMapFloor`

Gets floor information and its texture for a map group and floor.

**Parameters**:
* `groupId` - The map group ID
* `floorId` - The floor ID

**Returns**:
* `nil` if the floor is unavailable. Otherwise, a table containing:
  * `texture` - The floor texture ID
  * `left`, `top`, `right`, `bottom` - The floor bounds

**Usage**:
```lua
local floor = GetMapFloor(1, 0)

if floor then
    ImGUI_Text("Floor texture: " .. tostring(floor.texture))
end
```


## `DrawImage`

Draws a texture on the overlay's background draw list.

**Parameters**:
* `textureID` - The texture ID to draw
* `x0`, `y0` - The top-left coordinates
* `x1`, `y1` - The bottom-right coordinates
* `alpha` - Optional opacity from `0.0` to `1.0`. Defaults to `1.0`.

**Returns**:
* Nothing.

**Usage**:
```lua
DrawImage(textureID, 100, 100, 200, 200, 1.0)
```

## `DrawText`

Draws text directly on the overlay's background draw list.

**Parameters**:
* `text` - The text to draw
* `x`, `y` - The screen coordinates
* `size` - Optional font size
* `color` - Optional color in `0xRRGGBBAA` format. Defaults to white.

**Returns**:
* Nothing.

**Usage**:
```lua
DrawText("Hello, world!", 100, 100, 24, 0xFFFFFFFF)
```

## `PushClipRect`

Restricts subsequent background drawing to a rectangular region.

**Parameters**:
* `x0`, `y0` - The top-left coordinates
* `x1`, `y1` - The bottom-right coordinates

**Returns**:
* Nothing.

**Usage**:
```lua
PushClipRect(100, 100, 300, 300)
DrawImage(textureID, 50, 50, 350, 350)
PopClipRect()
```


## `PopClipRect`

Removes the most recently pushed clipping rectangle.

**Parameters**:
* None.

**Returns**:
* Nothing.

**Usage**:
```lua
PopClipRect()
```


## `Net_Get`

Sends an HTTP GET request. 

**Parameters**:
* `url` - The URL to request
* `hoyolab` - Optional boolean indicating whether to use the HoYoLAB request settings

**Returns**:
* A table containing `status` and `body` if the request succeeds, or `nil` if it fails.

**Usage**:
```lua
local response = Net_Get("https://example.com")

if response then
    ImGUI_Text(tostring(response.status))
    ImGUI_Text(response.body)
end
```


## `Net_Post`

Sends an HTTP POST request.

**Parameters**:
* `url` - The URL to request
* `body` - The request body
* `hoyolab` - Optional boolean indicating whether to use the HoYoLAB request settings

**Returns**:
* A table containing `status` and `body` if the request succeeds, or `nil` if it fails.

**Usage**:
```lua
local response = Net_Post("https://example.com", '{"hello":"world"}')
```


## `JSON_Encode`

Converts a Lua value into a JSON string.

**Parameters**:
* `value` - The Lua value to encode

**Returns**:
* A JSON string, or `nil` if encoding fails.

**Usage**:
```lua
local json = JSON_Encode({name = "Traveler", companion = "Paimon", AR = 67})
```


## `JSON_Decode`

Parses a JSON string into a Lua value.

**Parameters**:
* `json` - The JSON string to parse

**Returns**:
* The decoded Lua value, or `nil` if parsing fails.

**Usage**:
```lua
local data = JSON_Decode('{name = "Traveler", companion = "Paimon", AR = 67}')

if data then
    ImGUI_Text(data.name)
end
```


## `ReadFile`

Reads the contents of a file.

**Parameters**:
* `path` - The file path. Relative paths are resolved from the extension's folder.

**Returns**:
* The file contents as a string
* Throws an error if the file cannot be opened or access is denied.

**Usage**:
```lua
local contents = ReadFile("data.txt")
```

## `WriteFile`

Writes text to a file, replacing its existing contents.  By default, writes to the extension directory.

**Parameters**:
* `path` - The file path
* `contents` - The text to write

**Returns**:
* `true` on success
* Throws an error if writing fails or permission is denied.

**Usage**:
```lua
WriteFile("data.txt", "Hello!")
```



## `AppendFile`

Adds text to the end of a file.

**Parameters**:
* `path` - The file path
* `contents` - The text to append

**Returns**:
* `true` on success
* Throws an error if writing fails or permission is denied.

**Usage**:
```lua
AppendFile("log.txt", "New log entry: Mitya had an idea\n")
```


## `FileExists`

Checks whether a file exists.

**Parameters**:
* `path` - The file path

**Returns**:
* `true` if the path exists and is a regular file, otherwise `false`.

**Usage**:
```lua
if FileExists("data.txt") then
    ImGUI_Text("shucks!")
end
```


## `ListDirectory`

Gets the names of entries in a directory.

**Parameters**:
* `path` - The directory path

**Returns**:
* A Lua array containing the entry names. Returns an empty array if the directory does not exist or is not a directory.

**Usage**:
```lua
local files = ListDirectory("data")
for _, name in ipairs(files) do
-- lmao most useless application of ListDirectory but serves as an example
    ImGUI_Text(name)
end
```


## `SetInterval`

Schedules a function to run repeatedly at a specified interval.  Only runs under the Lua instance for the extension, don't get any funny ideas!

**Parameters**:
* `callback` - The function to call
* `milliseconds` - The interval between calls, in milliseconds. Must be positive.

**Returns**:
* A timer ID, or `0` if the interval could not be created.

**Usage**:
```lua
local timer = SetInterval(function()
    ImGUI_Text("Timer tick!")
end, 1000)
```


## `ClearInterval`

Stops a previously scheduled interval owned by the current extension.

**Parameters**:
* `timerId` - The ID returned by `SetInterval`

**Returns**:
* Nothing.

**Usage**:
```lua
ClearInterval(timer)
```



## `GetOSTimeMS`

Gets the current system time in milliseconds since the Unix epoch.  Don't use this for executing things on cycle, SetInterval is **literally right here**

**Parameters**:
* None.

**Returns**:
* The current timestamp in milliseconds.

**Usage**:
```lua
local timestamp = GetOSTimeMS()
```



## `GetMousePosition`

Gets the current mouse cursor position on the screen.

**Parameters**:
* None.

**Returns**:
* `x` - The horizontal screen coordinate
* `y` - The vertical screen coordinate

**Usage**:
```lua
local x, y = GetMousePosition()
ImGUI_Text("Mouse: " .. x .. ", " .. y)
```

