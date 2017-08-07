## Starting it all off
### File Structure
Just like anything in computers, the ARMA mission is simply a folder full of files that are then interpreted by the game to give us our mission. Just like any game then, ARMA has set directories where it saves data from the game including mission editor files. These files by default are saved in:  
C:\Users\Username\Documents\Arma 3\Missions or your operating system equivalent.  
If you use a different profile from the default this becomes:  
C:\Users\Username\Documents\Arma 3 - Other Profiles\Profilename\Missions.

With the directory located then, we need the base folder for the mission. For this we simply copy the framework folder named CO@126_JAS_Framework.VR This is a pretty cryptic name for a folder but it does actually have some meaning. Lets look at the parts of the name:  
* CO@126 - This dictates the game mode and the number of players separated by the @ sign. Game mode will nearly always be CO for GOL missions but there are others listed at [GOL Mission Requirements](http://www.gol-clan.co.uk/forum/topic/1338-mission-requirements/)
* _JAS_Framework - This is the name of the mission. It can be anything you like but common sense dictates that you should use the same name here as you will ultimately use in your OPORD and throughout the mission simply to avoid confusion.
* .VR - The text after the dot dictates the map that the mission takes place on. The currently available maps in the GOL mod pack are:
    * Altis - Altis
    * Stratis - Stratis
    * VR - Virtual Reality
    * Takistan - Takistan
    * Zargabad - Zargabad
    * Malden - Malden

As you can see then the map name is usually common sense but there can be obscure references. There is a simple trick to discovering the name of any map. Open the editor on the chosen map and simply save an empty mission. Your missions directory will now contain a mission folder with the correct suffix.

That's all there is to the initial file structure setup. The mission will now be available in the editor so we can start work.

### Welcome to the Editor
Open the game and open the mission editor. The interface is pretty straight forward and has 4 main features:
* The Menu and Tool Bar at the top edge of the screen
* The Mission Assets bar on the left edge of the screen
* The Game Assets bar on the right edge of the screen
* The Game World main image that dominates the rest of the screen

We will deal with the various tools in later pages as and when we need them. For now, lets get the framework into the editor. Using either the menu or the tool bar, select open mission. This opens a browser a bit like a normal Windows explorer browser and lets us select any folder in the missions directory mentioned above. As you build more missions you may want to add sub-folders to organise your files better but for now just open the framework mission you added above.

The mission folder contains everything you need to start building a mission straight out of the box including default units that are pre-configured. Those units and triggers will be located in the bottom left corner of the map.

The first decision to make then is what faction you intend to play as. Each faction has a given side either west, east or independent:
* Western Factions:
    * NATO
    * BAF (British Armed Forces)
    * USMC
    * CTRG
    * 22nd Special Air Service Regiment
    * MARSOC
    * Army of the Czech Republic
    * 601st Special Forces Group
    * Chernarus Defence Force
    * Tanoa Gendermarie SWAT
    * US Army
    * 75th Ranger Regiment
* Eastern Factions:
    * 