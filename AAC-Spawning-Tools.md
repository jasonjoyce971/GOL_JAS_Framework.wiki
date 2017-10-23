The framework includes a collection of spawning tools for AAC assets. This is designed to assist the editor in selecting relevant assets for the AAC.

Each AAC callsign has an "initialiser" object and a "spawner" object.

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/AACSpawner0.jpg)

The initialiser objects call the relevant script at mission launch to spawn a given asset. If you don't want an asset, simply delete the relevant initialiser. You should also delete the initialisers for the unused sides. So, for example, if we're playing as a BLUFOR faction, delete the OPFOR and INDEP initialisers.

The spawner objects mark where the asset will be spawned. These can be copied and pasted as many times as you need then repositioned to place the asset exactly where you want it. You can also rotate the spawner which will change the direction the asset is facing when it spawns.

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/AACSpawner1.jpg)