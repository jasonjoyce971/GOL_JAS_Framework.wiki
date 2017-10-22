The framework includes a collection of spawning tools for AAC assets. This is designed to assist the editor in selecting relevant assets for the AAC.

Each AAC callsign has an "initialiser" object.

//INSERT IMAGE

This calls the relevant script at mission launch. If you don't want to use a certain callsign, simply delete the initialiser and the script won't run. The initialisation code for each initialiser is pre-configured so if you intend to use OPFOR, simply delete all the BLUFOR and INDEP versions, much like deleting the additional player units.

Each callsign also has a "spawner" object.

//INSERT IMAGE

This is where the asset will spawn. These objects can be copied and pasted as much as needed. The objects can then be positioned where you want the asset to spawn, and rotated to make the asset face the correct direction.