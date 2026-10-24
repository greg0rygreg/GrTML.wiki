# Welcome to GTML
Here you'll learn to use and install G.T. Greg Modloader in your game or someone else's game

# The APIs™
so you want to learn the GTML huh....

## `Modloader` API
### `Modloader.MODS_DIR`
If you ever want to know where mods are located (and if it's compatible with your mod)

Example:
```gdscript
# code

if Modloader.MODS_DIR != "user://mods":
  ErrorPrint("MODS_DIR is not what was expected; queued for deletion")
  queue_free()
  return

# code
```

### `Modloader.VERSION`
If you ever need to know if your mod is compatible with the game's GTML implementation

Example:
```gdscript
# code

if Modloader.VERSION < [0,3,1]:
  WarnPrint("Modloader version is lower than expected; brace yourself for incompatibility")

# code
```

### `Modloader.loadedmods`
If your mod ever needs another mod when your mod is ready

Example:
```gdscript
# code

for mod: Mod in Modloader.loadedmods:
  if mod.Manifest.codename == "someoneelse-SuperCoolMod":
    mod_variable = mod
    break

# code
```

### `Modloader.all_done`
Emitted when all mods in `Modloader.MODS_DIR` are done loading

Example:
```gdscript
# code

Modloader.all_done.connect(DebugPrint.bind("All mods are done loading"))

# code
```

### `Modloader.mod_loaded(mod: Mod)`
Emitted when a mod in `Modloader.MODS_DIR` is done loading

>[!WARNING]
> You can only connect to this signal if your mod has loaded before any other, so it's good practice to use `Modloader.all_done` instead

Example:
```gdscript
# code

Modloader.mod_loaded.connect(func(mod: Mod): DebugPrint.bind("%s has loaded" % mod.Manifest.codename))

# code
```

## `Mod` API
### `Mod.Manifest`
As you saw before, it's the metadata of your mod

> [!IMPORTANT]
> You should ONLY make your manifest in `manifest.json`, sibling file of `main.gd`

Format (as of GTML 0.3.1):
```json
{
  "name": "Mod Name Here",
  "author": "Author Name(s) Here",
  "codename": "ModNameHere-AuthorNamesHere",
  "semver": [0,0,0],
  "description": "Mod Description Here. List what you can do with it"
}
```

### `Mod.Root`
Initialized on `_ready` using `@onready`, it's the same as `get_tree().root`

Example:
```gdscript
# code

Root.current_scene.get_node("Sprite2D").texture = MyTextureAsset

# code
```

### `Mod.MyFolder`
Used for getting assets from your mod's folder

Example:
```gdscript
# code

var SuperCoolImage := load(MyFolder.path_join("assets/img.png"))

# code
```

### `Mod. ...Print(what: String)`
Used for informing the user if he has console on (or if he checks the godot logs in the game's appdata folder)

Example:
```gdscript
# code

InfoPrint("Information")
ErrorPrint("Error")
WarnPrint("Warning")
DebugPrint("Debug info (nothing stops you from using it)")

# code
```

## The Caveats™
GTML isn't as intricate as Godot Mod Loader

If you want something more powerful for your use cases, use Godot Mod Loader

If you want something simple to use, use G.T. Greg Modloader