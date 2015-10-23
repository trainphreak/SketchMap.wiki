<h3>/sketchmap create</h3>
Usage: ``/sketchmap create <MAP-ID> <URL> [XFRAMES:YFRAMES] [public/private]``<br>
Creates a new SketchMap using the image at the given URL. The image must be a JPEG or a PNG. If size is not specified, each dimension will be rounded up to the next multiple of 128 and the image will be stretched to match that size. If no privacy modifier is given, the new SketchMap will have the default modifier set in the config.yml file. You must have ``sketchmap.privacy`` to specify a privacy modifier.

<h3>/sketchmap delete</h3>
Usage: ``/sketchmap delete <MAP-ID>``<br>
Permanently deletes a SketchMap. You must be the owner of the SketchMap or have delete admin permissions to use this.

<h3>/sketchmap get</h3>
Usage: ``/sketchmap get <MAP-ID>``<br>
Opens a fake chest containing all the map items that make up a SketchMap. You must be allowed to access the SketchMap you want to get (see /sketchmap privacy and /sketchmap permit) or have privacy admin permissions.

<h3>/sketchmap help</h3>
Usage: ``/sketchmap help``<br>
Displays plugin and author information and lists all available subcommands.

<h3>/sketchmap import</h3>
Usage: ``/sketchmap import <MAP-ID> <FILENAME> [XFRAMES:YFRAMES] [public/private]``<br>
Creates a new SketchMap using the file specified in the ``<server path>/plugins/SketchMap`` folder. This command otherwise works the same as /sketchmap create.

<h3>/sketchmap info</h3>
Usage: ``/sketchmap info <MAP-ID>``<br>
Lists the owner's name and the size of a SketchMap. If the map is a private map and you are the owner or have privacy admin permissions, you will also see a list of the players allowed to access the SketchMap.

<h3>/sketchmap list</h3>
Usage: ``/sketchmap list [PAGE] or /sketchmap list <PLAYER-NAME> [PAGE]``<br>
Lists all available SketchMaps that you have access to (all maps you own/are allowed to access, or all maps if you have privacy admin permissions). Specifying a player's name will only list SketchMaps they own.

<h3>/sketchmap permit<br>
/sketchmap unpermit</h3>
Usage: ``/sketchmap permit/unpermit <MAP-ID> <PLAYER-NAME>``<br>
Adds a player to (or removes a player from) a SketchMap's list of players allowed to access it. You must be the owner of the SketchMap or have privacy admin permissions to use this.

<h3>/sketchmap place</h3>
Usage: ``/sketchmap place <MAP-ID>``<br>
Places a SketchMap on a wall, with the upper-left corner of the image on the block face you are looking at. You must be allowed to access the SketchMap you want to get (see /sketchmap privacy and /sketchmap permit) or have privacy admin permissions.

<h3>/sketchmap privacy</h3>
Usage: ``/sketchmap privacy <MAP-ID> <public/private>``<br>
Sets the privacy modifier of a SketchMap. You must be the owner of the SketchMap or have privacy admin permissions to use this.

<h3>/sketchmap reload</h3>
Usage: ``/sketchmap reload``<br>
Reloads config.yml and all sketchmaps from disk

<h3>/sketchmap setowner</h3>
Usage: ``/sektchmap setowner <MAP-ID> <PLAYER-NAME>``<br>
Sets the owner of a SketchMap. You must be the owner of the SketchMap or have privacy admin permissions to use this. The previous owner will be added to the list of allowed players, as though /sketchmap permit had been used.

<br>NOTE: The console cannot use /sketchmap create or /sketchmap import. It can use any of the other commands on any SketchMap.