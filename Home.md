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
  ErrorPrint("MODS_DIR is not what i expected; queued for deletion")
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