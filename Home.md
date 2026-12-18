# Welcome to GrTML
Here you'll learn to use and install Gregory Theodore's Mod Loader in your game or someone else's game

# The APIs™
so you want to learn the GrTML huh....

## `GrTML` API
### `GrTML.MODS_DIR`
If you ever want to know where mods are located (and if it's compatible with your mod)

Example:
```gdscript
# code

if GrTML.MODS_DIR != "user://mods":
  Logging.write("MODS_DIR is not what was expected; queued for deletion", manifest, Logging.Levels.ERROR)
  queue_free()
  return

# code
```

### `GrTML.manifest.semver`
If you ever need to know if your mod is compatible with the game's GrTML implementation

Also read: [`GrTM.manifest`](#grtmmanifest)

Example:
```gdscript
# code

if GrTML.manifest.semver < [0,4,0]:
  Logging.write("Modloader version is lower than expected! Expected version: 0.4.0", manifest, Logging.Levels.ERROR)

# code
```

### `GrTML.loadedmods`
If your mod ever needs another mod when your mod is ready

Example:
```gdscript
# code

for mod: GrTM in GrTML.loadedmods:
  if mod.manifest.codename == "someoneelse-SuperCoolMod":
    mod_variable = mod
    break

# code
```

### `GrTML.all_done`
Emitted when all mods in `GrTML.MODS_DIR` are done loading

Example:
```gdscript
# code

GrTML.all_done.connect(Logging.write.bind("All mods are done loading", manifest, Logging.Levels.DEBUG))

# code
```

### `GrTML.mod_loaded(mod: GrTM)`
Emitted when a mod in `GrTML.MODS_DIR` is done loading

>[!WARNING]
> You can only connect to this signal if your mod has loaded before any other, so it's good practice to use `GrTML.all_done` instead

Example:
```gdscript
# code

GrTML.mod_loaded.connect(func(mod: GrTM): Logging.write.bind("%s has loaded after I did" % mod.manifest.codename, manifest, Logging.Levels.DEBUG))

# code
```

### `GrTML.mod_unloaded(mod: GrTM)`
Emitted when a mod in `GrTML.loadedmods` has been unloaded by the modloader

>[!WARNING]
> This is only used when the modloader detects conflicts, rendering it useless as `GrTML.loadedmods` becomes readonly once it's done loading every mod

Example:
```gdscript
# code

GrTML.mod_unloaded.connect(func(mod: GrTM): Logging.write.bind("%s has unloaded, possible conflict detected beforehand?" % mod.manifest.codename, manifest, Logging.Levels.DEBUG))

# code
```

### `GrTML.Logging`
Used for logging stuff to the console and `godot.log`

Example:
```gdscript
# code

GrTML.Logging.write("Information", manifest) # GrTML.Logging.Level.INFO
GrTML.Logging.write("Debug info", manifest, GrTML.Logging.Levels.DEBUG)
GrTML.Logging.write("Warning", manifest, GrTML.Logging.Levels.WARNING)
GrTML.Logging.write("Error", manifest, GrTML.Logging.Levels.ERROR)

# code
```

## `GrTM` API
### `GrTM.manifest`
The necessary information about your mod that GrTML (and other mods) reads

> [!IMPORTANT]
> You should ONLY make your manifest in `manifest.json` as sibling file of `main.gd`

Format (as of GrTML 0.6.0):
```json
{
  "name": "Mod Name Here",
  "author": "Team or Author Name Here",
  "codename": "TeamOrAuthorNameHere-ModNameHere",
  "semver": [0,0,0],
  "description": "Mod Description Here. List what you can do with it",
  "conflicts": [
    "AnotherAuthor-AnotherMod",
    "AnotherAuthor-AnotherMod2"
  ]
}
```

### `GrTM.troot`
It's the same as `get_tree().root`

Example:
```gdscript
# code

print(troot.get_children())

# code
```

### `GrTM.mod_folder`
Used for getting assets from your mod's folder

Example:
```gdscript
# code

var SuperCoolImage := load(mod_folder.path_join("assets/img.png"))

# code
```

### `GrTM.Logging`
Same as [`GrTML.Logging`](#grtmllogging)

Example (adapted):
```gdscript
# code

Logging.write("Information", manifest) # Logging.Level.INFO
Logging.write("Debug info", manifest, Logging.Levels.DEBUG)
Logging.write("Warning", manifest, Logging.Levels.WARNING)
Logging.write("Error", manifest, Logging.Levels.ERROR)

# code
```

## The Caveats™
GrTML isn't as intricate as Godot Mod Loader

If you want something more powerful for your use cases, use Godot Mod Loader

If you want something simple to use, use Gregory Theodore's Mod Loader