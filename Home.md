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
  Logging.write("MODS_DIR is not what was expected; queued for deletion", Manifest, Logging.Levels.ERROR)
  queue_free()
  return

# code
```

### `Modloader.Manifest.semver`
If you ever need to know if your mod is compatible with the game's GTML implementation

Also read: [`Mod.Manifest`](#modmanifest)

Example:
```gdscript
# code

if Modloader.Manifest.semver < [0,4,0]:
  Logging.write("Modloader version is lower than expected! Expected version: 0.4.0", Manifest, Logging.Levels.ERROR)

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

Modloader.all_done.connect(Logging.write.bind("All mods are done loading", Manifest, Logging.Levels.DEBUG))

# code
```

### `Modloader.mod_loaded(mod: Mod)`
Emitted when a mod in `Modloader.MODS_DIR` is done loading

>[!WARNING]
> You can only connect to this signal if your mod has loaded before any other, so it's good practice to use `Modloader.all_done` instead

Example:
```gdscript
# code

Modloader.mod_loaded.connect(func(mod: Mod): Logging.write.bind("%s has loaded" % mod.Manifest.codename, Manifest, Logging.Levels.DEBUG))

# code
```

### `Modloader.Logging`
Used for logging stuff to the console and `godot.log`

Example:
```gdscript
# code

Modloader.Logging.write("Information", Manifest) # Modloader.Logging.Level.INFO
Modloader.Logging.write("Debug info", Manifest, Modloader.Logging.Levels.DEBUG)
Modloader.Logging.write("Warning", Manifest, Modloader.Logging.Levels.WARNING)
Modloader.Logging.write("Error", Manifest, Modloader.Logging.Levels.ERROR)

# code
```

## `Mod` API
### `Mod.Manifest`
The necessary information about your mod that GTML (and other mods) reads

> [!IMPORTANT]
> You should ONLY make your manifest in `manifest.json` as sibling file of `main.gd`

Format (as of GTML 0.4.0):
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
It's the same as `get_tree().root`

Example:
```gdscript
# code

print(Root.get_children())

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

### `Mod.Logging`
Same as [`Modloader.Logging`](#modloaderlogging)

Example (adapted):
```gdscript
# code

Logging.write("Information", Manifest) # Logging.Level.INFO
Logging.write("Debug info", Manifest, Logging.Levels.DEBUG)
Logging.write("Warning", Manifest, Logging.Levels.WARNING)
Logging.write("Error", Manifest, Logging.Levels.ERROR)

# code
```

## The Caveats™
GTML isn't as intricate as Godot Mod Loader

If you want something more powerful for your use cases, use Godot Mod Loader

If you want something simple to use, use G.T. Greg Modloader