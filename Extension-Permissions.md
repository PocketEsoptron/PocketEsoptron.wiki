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
* [ImGUI_Text](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#imgui_text)
* [ImGUI_Button](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#imgui_button)
* [ImGUI_Image](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#imgui_image)
* [ImGUI_Checkbox](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#imgui_checkbox)
* [ImGUI_SliderFloat](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#imgui_sliderfloat)
* [ImGUI_SliderInt](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#imgui_sliderint)
* [ImGUI_InputText](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#imgui_inputtext)
* [ImGUI_SameLine](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#imgui_sameline)
* [ImGUI_Tooltip](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#imgui_tooltip)
* [ImGUI_Separator](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#imgui_separator)
* [IsProgramHidden](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#isprogramhidden)
* [DefineExtensionSetting](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#defineextensionsetting)
* [GetSetting](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#getsetting)
* [GetItemIcon](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#getitemicon)
* [GetItemIconById](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#getitemiconbyid)
* [CompareImages](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#compareimages)
* [GetMapView](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#getmapview)
* [FollowMapWhileMoving](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#followmapwhilemoving)
* [GetPlayerPosition](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#getplayerposition)
* [GetMapGrid](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#getmapgrid)
* [GetMapTile](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#getmaptile)
* [GetMapFloor](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#getmapfloor)
* [PushClipRect](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#pushcliprect) (Effectively useless without DisplayOverlay permission)
* [PopClipRect](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#popcliprect) (Effectively useless without DisplayOverlay permission)
* [JSON_Encode](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#json_encode)
* [JSON_Decode](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#json_decode)
* [SetInterval](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#setinterval)
* [ClearInterval](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#clearinterval)
* [GetOSTimeMS](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#getostimems)
* [GetMousePosition](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#getmouseposition)



***


## DisplayOverlay
* [DrawImage](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#drawimage)
* [DrawText](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#drawtext)

## NetworkAccess
* [NetGet](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#net_get)
* [NetPost](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#net_post)
* [WebSocketConnect](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#websocketconnect)
* [WebSocketSend](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#websocketsend)
* [WebSocketPoll](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#websocketpoll)
* [WebSocketPollAll](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#websocketpollall)
* [WebSocketIsConnected](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#websocketisconnected)
* [WebSocketClose](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#websocketclose)

## Keybinds
* [RegisterKeybind](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#registerkeybind)
* [DeleteKeybind](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#deletekeybind)

## InternalReadfile/ExternalReadfile
For files within the extension's folder, only InternalReadfile is required, but for anything outside the extension's folder, ExternalReadfile is required.

* [ListDirectory](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#listdirectory)
* [FileExists](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#fileexists)
* [ReadFile](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#readfile)
* [WriteFile](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#writefile)
* [AppendFile](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#appendfile)
* [LoadTexture](https://github.com/Jude-Chaer/genshin-overlay/wiki/Extension-Functions#loadtexture)