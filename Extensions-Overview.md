# General Information

Extensions are how developers will be interfacing with Genshin, for privacy and security reasons.  The goal the project is to allow people to easily develop Genshin applications without having to start from scratch, and be able to share them with each other easily and safely.

Extensions should be, when possible:
- Lightweight
- Not malware obviously (Though this should never happen in an ideal world)
- Solve an issue 

If you find a bug or security vulnerablity, please do not make an extension to fix it, just make a PR or report it to us if you don't feel confident enough to solve it yourself.  

An important note with extensions: **There is currently no way to interface between extensions**.  We may change this in the future, but realistically there should never be a need to.  

Now, on to how to actually make them.


# Creating an extension
Extensions consist of lua files.  Extensions will always be loaded from the `main.lua` file.  There are only a few requirements for a `main.lua` file to be considered as an extension and loaded.

Firstly, at the top of each file, you should define a structure like the one below, which contains the metadata for the extension.  **It must be named _metadata_**

```lua
metadata = {
    name = "Extension Name",
    description = "Extension Description",
    author = "You!",
    version = "1.0.0",
}
```

Finally (yes we are jumping straight to finally), you need to define a few functions (you don't **have** to, but you basically do). 
This functions are:
```
function RegisterSettings()

function Update()

function Init()

function Menu()
```

## Function Definitions
The functions above serve many different purposes.  
* `Init()`: Code in here will execute once the extension is fully loaded.
* `Update()`: Code in here will be executed on a cycle, normally constant but can be variable based on framerate.
* `Menu()`: Code in here will be executed as UI code, put the ImGUI functions in there to build a custom, dynamic menu for your extension
* `RegisterSettings()`: Put the setting initialization functions in here, allows your setting to have easy persistent storage. 




That's it! Now the only limits are your imagination!  Go out and solve a problem you've always had!