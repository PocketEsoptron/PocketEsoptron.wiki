Here is a comprehensive list of all the functions that certain permissions granted your extension.


## Base functions
These functions are always available for extensions to use, and do not require any permissions.  Do note, that extensions have access to all the functions included in: 
* [Lua Basic Functions](https://www.lua.org/manual/5.4/manual.html#6.1)
* [Lua Package Functions](https://www.lua.org/manual/5.4/manual.html#6.3)
* [Lua String Functions](https://www.lua.org/manual/5.4/manual.html#6.4)
* [Lua Table Functions](https://www.lua.org/manual/5.4/manual.html#6.6)
* [Lua Mathematical Functions](https://www.lua.org/manual/5.4/manual.html#6.7)

**with the exception** of a few functions for security reasons, though alternative ones are provided through Genshin Overlay itself.  These are:
* `dofile`
* `load`
* `loadfile`
* `loadstring`
* `package.path`
* `package.cpath`
* `package.loadlib`

Now, here is the list of all the functions provided by Genshin Overlayer that do not require permissions to use:
* ImGUI_Text
* ImGUI_Button
* ImGUI_Image
* ImGUI_Checkbox
* ImGUI_SliderFloat
* ImGUI_SliderInt
* ImGUI_InputText
* ImGUI_SameLine
* ImGUI_Tooltip
* ImGUI_Separator
* IsProgramHidden
* DefineExtensionSetting
* GetSetting
* GetItemIcon
* GetItemIconById
* CompareImages
* GetMapView
* FollowMapWhileMoving
* GetPlayerPosition
* GetMapGrid
* GetMapTile
* GetMapFloor
* PushClipRect  (Effectively useless without DisplayOverlay permission)
* PopClipRect  (Effectively useless without DisplayOverlay permission)
* JSON_Encode
* JSON_Decode
* SetInterval
* ClearInterval
* GetOSTimeMS
* GetMousePosition



***


## DisplayOverlay
* DrawImage
* DrawText

## NetworkAccess
* NetGet
* NetPost
* WebSocketConnect
* WebSocketSend
* WebSocketPoll
* WebSocketPollAll
* WebSocketIsConnected
* WebSocketClose

## Keybinds
* RegisterKeybind
* DeleteKeybind

## InternalReadfile/ExternalReadfile
For files within the extension's folder, only InternalReadfile is required, but for anything outside the extension's folder, ExternalReadfile is required
* ListDirectory
* FileExists
* ReadFile
* WriteFile
* AppendFile
* LoadTexture
