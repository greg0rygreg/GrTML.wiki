# As a mod user
1. Drag and drop mods to the game's mods folder (located inside the game's appdata folder by default)
2. done

# As a modder
1. Make a folder in the game's mods folder (located inside the game's appdata folder by default)
2. Create a `manifest.json` and a `main.gd` file
3. Inside `manifest.json`, you can use this template:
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
and edit to your liking

>[!NOTE]
> It doesn't really matter what you shove in the keys as values, just go crazy all you want

4. Be original! Here's a short mod that can guide you through the coding process:
```gdscript
extends GrTM

var asset: ImageTexture
var someoneelseslib: GrTM

func _ready() -> void:
	# loading an asset from within the mod's folder
	asset = load(mod_folder.path_join("asset.png"))

	# setting something from the current scene to that asset
	get_tree().current_scene.get_node("Sprite2D").texture = asset

	# loading someone else's library until per-mod dependecies are added to GrTML
	await GrTML.all_done
	for mod: Mod in GrTML.loadedmods:
		if mod.manifest.codename == "SomeoneElse-SuperCoolLib":
			someoneelseslib = mod
			break
	# OPTIONAl: if you can't find the lib, don't load further
	if someoneelseslib == null:
		Logging.write("SomeoneElse-SuperCoolLib not found; queued for deletion", manifest, Logging.Levels.ERROR)
		queue_free()
		return

	# using that library
	someoneelseslib.cool_function(123, "abc", Vector2.ZERO)

	# connecting to scene changes
	get_tree().scene_changed.connect(Logging.write.bind("Scene changed to %s" % Root.current_scene.name, manifest, Logging.Levels.DEBUG))

# remember, a GrTM class is ALWAYS a Node, so anything you can do with a Node, you can do with a GrTM class : )
```
and edit to your liking

>[!NOTE]
> It might **VERY** much matter what you shove in there, don't go too crazy

5. done

# As a gamedev
## Github
1. Clone this repo
2. Drag and drop `addons` into your project (reload if necessary)
3. Enable the addon
4. done

## Godot Asset Store
1. Search for GTML in the Godot Asset Store
2. Install the addon
3. Enable the addon
4. done

# Not actually using it, just disabling mods without making a seperate folder
1. Run the game with these parameters: `-- --no-mods`
2. done
