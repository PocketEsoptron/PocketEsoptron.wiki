Here is a comprehensive list of all the functions that certain permissions granted your extension.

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
