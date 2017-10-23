Creating a Custom Faction is pretty easy once you know the steps required.

A blank template is included and fully commented to help you through the process. Before we can start scripting however, we need some information.

If you are looking at creating a custom faction you will probably have some idea as to the equipment you want to use. This is great but there are some clan rules you must stick to when it comes to your loadout:

* You must include a basic assault rifle for the infantry
* You must include a rifle with underslung grenade launcher or some other means of firing grenades and smoke
* You must include an LMG for the AR Gunner
* "Charlie" teams have the ability to carry alternate LMGs. If you wish you can add them
* AAC pilots carry a carbine. This can be the same rifle as the infantry but can also be something different
* These weapons are NOT allowed to have magnified scopes as sights
* You must include an AT weapon. This CAN have a scope if it makes the weapon more user friendly such as the SMAW
* "Charlie" teams have the ability to carry alternate AT weapons. Again these CAN have scopes if needed
* AAC "Hunter" carries a marksman rifle and is the only role allowed to carry a scope on their personal weapon. You will need one if you intend to use Hunter

This is all well and good but where do we get the data from? The answer is the Virtual Arsenal.

#### The Virtual Arsenal

The Virtual Arsenal allows us to pick and choose our loadouts and export the data to an external source. The UI is very easy to understand and use:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/custom_factions_1.jpg)

The UI is dominated by a ragdoll showing the current equipment selection. This camera can be panned, zoomed or moved to give you a different view point if needed.

To the left of the screen is the item selection toolbar. Each button relates to a different item type and some open up additional options. The buttons in order from top to bottom are:
* Main Weapon. These are mostly assault rifles and ARs but also includes sniper rifles and grenade launchers
* Launcher Weapon. These are mostly AT weapons but also includes MANPADs
* Secondary Weapon. These are mostly pistols but also includes some smaller SMGs
* Uniform. This is the uniform used which covers shirt, trousers, boots and in some cases facewear
* Vest. This is the PLCE vest to be worn over the uniform. Most offer some form of ballistic protection
* Backpack. This is obviously the backpack but the list also contains radios, parachutes and some special purpose packs
* Headgear. These are mostly helmets but also includes soft caps and berets
* Glasses. These are glasses worn on the face. Not to be confused with NVGs. Some items are more than simple goggles
* NVGs. These are NV equipment. Most are goggles but there are monocular systems available. Some are even TI capable
* Binoculars. These are vision aids and includes binoculars, laser designators and range finders
* Map. As the name suggests this is the map. At present it only has one option
* Terminal. This includes all electronic devices such as UAV terminals, GPS and cTab
* Communication. This includes all personal radios
* Navigation. This includes the compass. At present it has only one option
* Watch. This contains the watch but also some other gadgets such as the MicroDAGR
* Face. This dictates the face of the unit. This will not have any impact on our game
* Voice. This dictates the units voice. This will not have any impact on our game
* Insignia. This adds insignia patches to parts of the uniform. Some of these will be visible in our games, others will be replaced by our clan insignia

Lets take a look at the main weapon. By clicking on the button we get a menu of choices on the left of the screen. Simply find the weapon you want and click on it. This will change the weapon on the ragdoll so you can see what it looks like. More importantly it opens up the secondary options menu on the right of the screen. This menu is context sensitive and the options will change depending on whether you are editing a container such as a backpack or a weapon.

For weapons the selected item will be fitted to the weapon. Options from top to bottom are:
* Sight. This includes all the available sights for the weapon
* Rail Attachments. This includes all available attachments such as laser pointers or flashlights for the weapon
* Muzzle. This includes all available muzzle attachments from flash hiders to suppressors for the weapon
* Bipod. This includes all available bipods and downgrips for the weapon

If you are editing a container the selected items will be put inside the container. The options are:
* Ammunition for Current Weapons. This gives you the selection of available ammo for the weapons currently selected on the ragdoll
* All Ammunition. This lists ALL available ammunition so be careful not to select something you cannot use
* Grenades. This lists all available HAND grenades including smokes. UGL rounds are included in ammunition above
* Explosives. This lists all available explosives and mines
* Misc. Items. This lists everything else from medical supplies to tool kits

The image above shows a decent loadout for a CTRG Squad Leader. As you can see we have the HK416 with UGL fitted with laser pointer, CCO sight and silencer. The uniform is CTRG pattern DPM. The vest is CTRG "Heavy". We have a backpack radio and round the look out with the CTRG Stealth Combat Helmet with goggles. This is great but how do we get this information out of the game? Simple enough, click the the Export Button at the bottom of the screen. This data can then be pasted into your favourite text editor. The relevant parts are then ready to be put into the load out script.

#### Walkthrough

Lets go through the process step by step by making a load out. We'll make a modern British Rifleman kind of what you would expect to see in Afghanistan.

First step then, load up the game and enter the virtual arsenal. Ignore the ragdoll for now, it will have a randomly selected loadout.

We'll simply start at the top of the equipment toolbar and work our way down. This means we'll look for our rifle first. Since we're making a British Rifleman we want the L85A2 or SA-80. To make it look more modern we'll use the version with the operational enhancement pack which includes a down grip and picatinny rail:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/loadout1.jpg)

To add to the authenticity we will also add some attachments. First up, the ACOG sight (this is just an example, normally clan riflemen are not allowed scopes). Remember, attachments are found on the right menu and are context sensitive to the left menu selection. You will only see those attachments that can fit on the rifle:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/loadout2.jpg)

As a final piece of realism, we'll add the Surefire Vortex Flash Eliminator which was another operational upgrade:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/loadout3.jpg)

That finishes the rifle. The next option on the left menu is a launcher which we will skip since we don't want one for a basic rifleman. This brings us to the pistol which we do want. We'll take the Glock 17 which was the operational side arm for British soldiers in Afghanistan:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/loadout4.jpg)

We'll add the pistol flashlight since this is a standard attachment for most British units:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/loadout5.jpg)

Next up comes the uniform. Our theme is modern British so we want MTP camo which has been standard issue British uniform since around 2009:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/loadout6.jpg)

Body armour or PLCE comes next. British soldiers wear Osprey body armour which has integrated PLCE so we'll go for that. There are a couple of variants so we'll choose the Rifleman version since we're making a basic Rifleman:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/loadout7.jpg)

Now we come to our backpack. We'll use something smaller than the basic British issue bergen. This guy could be on a patrol or could be part of a mechanised unit so his bergen is in his vehicle while he carries a small amount of supplies in a patrol sack. The kitbag is a pretty good all round backpack and we can have it in MTP to suite our uniform so we'll choose that. We also fill the backpack with the ammunition we need for our weapons. We'll need these references later on:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/loadout8.jpg)

Finally we round the look off with a British Mk7 Helmet. Again there are a couple of versions, we'll take the Netting version since this was predominant at the time. With the selection finished, we click export:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/loadout9.jpg)

We now need to paste this data somewhere. I prefer to use notepad but everyone will have their own preference. Simply open the the text editor and paste the data in:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/exportImage.png)

There is a lot of data here but we don't need it all. Minimise the text editor but don't close it. Navigate to the mission folder then go through to Modules\Gear\Scripts\Classes and open the file called CAMPAIGN-W.sqf:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/exportImage2.png)

If you've not opened an SQF file before and your system needs an application to use, you can use notepad, notepad++ or any other basic text editor. I recommend notepad++ since it can have syntax highlighting for the SQF language.

This script file contains everything we need to create a custom faction but at present it won't work. This is because the data needed is missing:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/exportImage3.png)

We need to fill in the blanks with the data from the virtual arsenal. Lets start at the top of the script. We didn't add any goggles so we can skip those and go to helmet. Now then we need to find the helmet value in the exported data. The exported data types are easy enough to trace, just pause and think about the words for a minute. You can see there are a lot of script commands such as addUniform or addBackpack. The commands then give us a hint at what we're looking at. The one we're interested in is addHeadgear:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/exportImage4.png)

We need the "String" name of the headgear, this is the text inside the quote marks next to the addHeadgear command as shown in the image above. Copy this text and paste it between the quote marks next to the _helmet variable. That is our helmet defined. We now need to repeat the process for all of our equipment:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/exportImage5.png)

We can then export other roles by repeating the process of going through the Virtual Arsenal, exporting the role then finally copying the data into the relevant places in the script.