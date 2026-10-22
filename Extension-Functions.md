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


