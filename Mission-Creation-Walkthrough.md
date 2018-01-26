# Mission Creation Walkthrough

This walkthrough is provided to help you understand the various systems of the framework by using practical examples. We will work from the base empty framework to a fully functioning mission.

The easiest way to go about creating a mission is to work through the process in a series of stages. The way you do that is down to your own preference but for the purposes of this tutorial we will use my own design process. The stages then are as follows:

* [Base Mission Concept](https://github.com/jasonjoyce971/GOL_JAS_Framework/wiki/Mission-Creation-Walkthrough#base-mission-concept)
* [Choose terrain to suite mission concept](https://github.com/jasonjoyce971/GOL_JAS_Framework/wiki/Mission-Creation-Walkthrough#terrain)
* [Initial File Setup](https://github.com/jasonjoyce971/GOL_JAS_Framework/wiki/Mission-Creation-Walkthrough#initial-file-setup)
* [Choose/Create Faction to suite mission concept and terrain](https://github.com/jasonjoyce971/GOL_JAS_Framework/wiki/Mission-Creation-Walkthrough#faction-creation)
* [Select AAC Assets to suite mission concept and terrain](https://github.com/jasonjoyce971/GOL_JAS_Framework/wiki/Mission-Creation-Walkthrough#select-aac-assets-to-suite-mission-concept-and-terrain)
* [Layout initial "HQ" starting/respawn area](https://github.com/jasonjoyce971/GOL_JAS_Framework/wiki/Mission-Creation-Walkthrough#layout-initial-hq-startingrespawn-area)
* Test loadout, AAC Assets and respawn system
* Construct and test objectives sequentially working through mission timeline
* Full play test
* Server upload and final play test

### Base Mission Concept

This is where the whole process starts. Any fool can throw a selection of enemy into a town and call it a mission but this would be a very poor game. The best missions have an overarching story behind them that drives the mission and makes the player feel like their actions and performance have some sort of impact. The term "immersion" is thrown around by a lot of players and this first stage is critical to building the immersion that will make players want to replay your mission over and over.

The problem here is that no-one can tell you what makes a good mission concept. This is something only you can decide upon based on your own experiences in game. When you're playing if you see a particularly nasty hill or a claustrophobic town filled with alleys and find yourself thinking "I'd hate to be attacking that", you've got the basis of a mission. If you're watching a movie and see a special forces air mobile strike on a building and think "that would be cool as fuck", you've got the basis of a mission.

The concept then is the base on which the entire mission is made. It should dictate your faction, your equipment, the terrain and even the flow of the mission in order to maintain immersion.

For the purposes of this tutorial we will have a fixed concept, SF targeting enemy 2nd line infrastructure ahead of the main friendly advance. We now know the mission we're going to build, next up we need a map to play on.

### Terrain

The terrain is a major decision that can make or break your mission. There is no point in using Sahrani for a CQB mission since you can't enter any of the buildings!

To that end then the terrain should be dictated by your mission concept. If you are building a mission that features mass armour formations, you need something open so the tanks can operate. If you're building a spec ops infiltration mission then you need cover and concealment so the team can infiltrate undetected. Think long and hard about your concept and choose a map and area that suite the concept as much as possible.

For the purposes of our mission then we need an area that will allow the players to get eyes on enemy targets while staying hidden so they can fulfil the mission concept objective of targeting infrastructure either with designated artillery, designated airstrikes or the squads own weaponry. We also need a major objective for the friendly operation we are supporting in our story. Stratis is a good choice for this. The valleys and forests give us ingress routes with concealment and we can use Mike 26, Camp Maxwell, Camp Rogain or the Airport as major objectives.

With that decision made then, we need to configure our mission file.

### Initial File Setup

This is covered in its own wiki page [here](https://github.com/jasonjoyce971/GOL_JAS_Framework/wiki/Initial-File-Setup)

Make sure you have downloaded the latest version of the framework and extract the zip file into your missions directory.

You must now rename the mission folder in accordance with the guidelines in the Initial File Setup page. Name your file CO@42_Framework_Tutorial.Stratis

This prepares the folder for use in the editor.

Companion Video:

[Framework Wiki Part 1](https://youtu.be/-zomKKJBcMs)

### Welcome to the Editor

The editor interface is pretty straight forward and has 4 main features:
* The Menu and Tool Bar at the top edge of the screen
* The Mission Assets bar on the left edge of the screen
* The Game Assets bar on the right edge of the screen
* The Game World main image that dominates the rest of the screen

We will deal with the various tools as and when we need them. For now, lets get the framework into the editor. Using either the menu or the tool bar, select open mission. This opens a browser a bit like a normal Windows explorer browser and lets us select any folder in the missions directory mentioned above. As you build more missions you may want to add sub-folders to organise your files better but for now just open the mission we added above.

The mission folder contains everything you need to start building a mission straight out of the box including default units that are pre-configured. Those units and triggers will be located in the bottom left corner of the map.

The next decision to make then is what faction we intend to play as. Since we are an invading force landing on an island, we will make a maritime faction. Furthermore to keep things relatively simple we will use as many vanilla assets as possible since this will reduce the chances of hitting problems with equipment. Finally since this is a tutorial we will create our own faction. We will base this faction on vanilla NATO since they have access to maritime aircraft and of course, the carrier.

Since we will play as a western faction, we can delete the OPFOR and INDEP assets that will not be required. You can drag a box around these and hit delete of delete them individually. Be careful not to delete anything connected to the BLUFOR faction since these are the assets we will need.

Companion Video:

[Framework Wiki Part 2](https://youtu.be/zvGGkv57_2k)

### Faction Creation

Rather than simply use a built in faction, we will go through the process of making a faction. This will help you in the future when you come to make more missions.

For now then, save the mission, exit the editor and go to the Virtual Arsenal. The process is described in its own wiki page [here](https://github.com/jasonjoyce971/GOL_JAS_Framework/wiki/Creating-a-Custom-Faction) so we won't go into specifics. Instead I'll describe my personal method for creating a faction.

To start then, we know we are looking at the NATO faction. Furthermore we know that Stratis is kind of semi-arid. This means that the best uniform choice will be the standard NATO MTP. This also means that our weapon choices should either be standard black or kind of desert coloured. Obviously the MX family would work but we are playing as Special Forces so we want some specialist gear in there to set us apart from the regular NATO grunts.

Before we start, lets think about the various roles available in our regular clan games:

* Platoon Leader
* FAC
* Squad Leader
* Squad Medic
* Fire Team Leader
* AT Rifleman
* Grenadier
* Assistant Gunner
* Automatic Rifleman
* MAT Rifleman
* Assistant MAT Rifleman
* Medium Machine Gunner
* Assistant Medium Machine Gunner
* Rotary/VTOL Pilot
* Jet Pilot
* Para-rescueman
* Anvil Crewman
* Dragon Mortarman
* Hunter Scout

Wow that's a lot of stuff to work through. Or is it? If you think about the roles, a lot of them share equipment albeit with slight variations. We can streamline the process then by only looking for the equipment rather than building each specific role. To that end then we will create loadouts for:

* Platoon Lead/FAC/Squad Lead/Fire Team Lead/Grenadier - all share UGL weapons
* AT Rifleman/Para-rescueman/Dragon Mortarman - all share basic rifles
* Assistant Gunner/Automatic Rifleman - unique backpack with SAW
* MAT Rifleman/Medium Machine Gunner - heavier launcher and machine gun
* Rotary/VTOL Pilot/Anvil Crewman - carbine weapons with custom headgear and PLCE
* Jet Pilot/Hunter Scout - Jet Pilot uniform and headgear but equipped with Hunters Marksman Rifle and ammo

That is way easier, 6 loadouts to create. Into the arsenal we go then.

The simplest way to do this is to start at the top of the lists and work our way down. So then we start with Primary Weapons and the UGL equipped roles. We will select the MX 3GL (Black). This gives us our UGL as required by our role but also makes it feel a little more special than the standard desert version. We will also add some ancillary equipment since as SF we would expect to have access to some hi-tec toys. To that end then we will add the Laser Pointer (red) and the Sound Suppressor (6.5mm). All looks good so we can push on to the next list item.

Next on the list then is secondary weapons or launchers. We don't actually want one so we can skip this and go onto pistols. We will use the FNX-45 Tactical since the heavier pistol is more likely to be used by spec ops units. We will also add some ancils again to help make it look more special. Select the MRD sight, pistol flashlight and sound suppressor (.45 ACP) to finish off the pistol.

Next up then we have our uniform. We can have lots of variations here but we will stick to our NATO concept and go with Combat Fatigues (MTP).

Next comes our vest or PLCE. We will again stick to our NATO concept but we can go one step further here and stick to our role also. To that end we will select the Carrier GL Rig (MTP) which gives us a heavy vest with UGL rounds on it.

Next comes our backpack. Since this role includes all our leaders we will select our ground role radio backpack here. We need a backpack that fits with our camo so we will take the RT-1523 (ASIP) Big RHS. While we work on the backpack, we will add our ammunition to the backpack so we can reference it later on. We need normal ball ammo, tracer ammo and pistol ammo so add 6.5mm 30rnd Mag, 6.5mm 30rnd Tracer Mag and .45 ACP 11rnd Mag to the backpack contents.

Next up we need a helmet. We will use the enhanced combat helmet since we're spec ops. To suite our uniform then select Enhanced Combat Helmet (Desert).

Finally we need some goggles. These are entirely optional and you could simply leave the option blank. There are also other items that come under goggles that can add unique touches to a unit. Lets stick to the whole futuristic vibe that the NATO faction gives us and select Tactical Glasses.

That's all we need so hit export and paste the data into a notepad or whatever text editor you prefer.

Companion Video:

[Framework Wiki Part 3](https://youtu.be/6sXTBGRZuHY)

We need to repeat the process for the other roles. We won't go through it all again, simply make up the loadouts with the following items:

AT Rifleman/Para-rescueman/Dragon Mortarman:
* Replace Rifle with MX (Black)
* Add NLAW (the vanilla one)
* Change uniform to Combat Fatigues (MTP)(Tee)
* Change vest to Carrier Rig (Green)
* Change backpack to Kitbag (MTP)
* Change helmet to Enhanced Combat Helmet (Grass)

Remember to export before continuing

Assistant Gunner/Automatic Rifleman:
* Replace Rifle with MX LSW (Black)
* Add Bipod (Black)[NATO] to the Rifle
* Change uniform to Recon Fatigues (MTP)
* Change vest to Carrier Lite (Green)
* Change backpack to Carryall Backpack (MTP)
* Add 6.5mm 100rnd Mag to backpack
* Add 6.5mm 100rnd Tracer Mag to backpack

Remember to export before continuing

MAT Rifleman/Medium Machine Gunner:
* Replace Rifle with LWMMG (Black)
* Add Sound Suppressor (.338,Black) to rifle
* Change launcher to Titan MPRL Compact (Olive)
* Change uniform to Worn Combat Fatigues (MTP)
* Change vest to Carrier Special Rig (Green)
* Change backpack to Bergen Backpack (MTP) - We won't use this but we need the space
* Add .338 NM 130rnd Belt to Backpack
* Add Titan AT Missile to Backpack
* Add Titan AP Missile to Backpack
* Change helmet to Enhanced Combat Helmet (Snakeskin)

Remember to export before continuing

Rotary/VTOL Pilot/Anvil Crewman:
* Replace Rifle with MXC (Black)
* Change uniform to Heli Pilot Coveralls [NATO]
* Change vest to Tactical Vest (Olive)
* Change helmet to Heli Pilot Helmet [NATO]

Remember to export before continuing

Jet Pilot/Hunter Scout:
* Replace Rifle with Noreen "Bad News" ULR (Black)
* Add AMS (Black), Sound Suppressor .338 (Black) and Bipod (Black)[NATO] to the Rifle
* Change Uniform to Pilot Coveralls [NATO]
* Add .338 10rnd Mag (API526) to uniform
* Change vest to Rangemaster Belt
* Add .338 10rnd Mag (300gr Sierra Matchking HPBT) to belt
* Change backpack to Steerable Parachute
* Change helmet to Pilot Helmet [NATO]

Remember to export before continuing

We now have all the data we need to create our loadout script. Navigate your way to the mission folder then access the gear scripts. We will edit the NATO Desert script to keep things simple. The address will be something like C:\Users\Jason\Documents\Arma 3\missions\CO@42_Framework_Tutorial.Stratis\Modules\Gear\Scripts\Classes\NATO-D.sqf

SQF files are ARMA script files. They can be opened with any text editor such as notepad but I recommend using [notepad++](https://notepad-plus-plus.org/download/v7.5.4.html). This can have language support for SQF scripts to help you with more in depth scripting later in your editing career. For now we can just use it as a basic text editor.

No matter your preference, you will have to associate SQF files with whatever program you intend to use. With that done, open the NATO-D.sqf file.

Don't worry if none of the script makes sense, it soon will. Like everything it is easier to tackle the script in stages and you will notice that there are "blocks" of code. We will tackle each in turn to help you understand what is going on. The first block then should look like this:

_goggles = "G_Combat";  
_helmet = ["H_HelmetB_light_desert","H_HelmetSpecB_paint2"] call BIS_fnc_selectRandom;  
_uniform = ["U_B_CombatUniform_mcam","U_B_CombatUniform_mcam_tshirt"] call BIS_fnc_selectRandom;  
_vest = "V_PlateCarrierSpec_mtp";  
_backpack = "B_Kitbag_mcamo";  
_backpackRadio = _backpack;  
if (GVARMAIN(mod_TFAR)) then {  
    _backpackRadio = "tf_rt1523g_big_bwmod";  
};  

What we have here is a collection of variables. Think of variables as containers that hold information. _goggles is the container that holds our goggles for example. The variables are named in such a way that you should be able to figure out what each one represents.

Line 1 then is _goggles = "G_Combat"; We need to change the data that is within the quote marks to match our selected goggles. Go back to where you exported the data from the arsenal and find the line that reads this addGoggles "G_Tactical_Clear"; This is the reference to the goggles we selected. Copy the text inside the quotes and paste it over the text in the loadout script. Line 1 of the loadout script should now read _goggles = "G_Tactical_Clear"; That is all there is to it.

Line 2 brings in a new scripting "function". This tells the script to do something. In this case we use BIS_fnc_selectRandom. This makes the script randomly select a value from inside the square brackets in the code line. Inside the square brackets then you will see more quote marks or "strings". Each string contains data for an item, in this case the item is _helmet or our helmet choices. The square bracket "array" stores these as a sort of list that the function reads through to randomise the selection. If you go back to the exported data you will see that we selected a few different helmet types in the lines that read this addHeadgear "H_HelmetSpecB_snakeskin";. This will add a certain level of randomness to our equipment making things slightly more realistic since soldiers IRL rarely look uniformal in battle. Copy each unique helmet from the export data into the array in the loadout script. You should end up with:    
_helmet = ["H_HelmetSpecB_paint2","H_HelmetSpecB_paint1","H_HelmetSpecB_snakeskin"] call BIS_fnc_selectRandom;  
Note that we do not copy in the pilot helmets, these are done later.

Line 3 is another random selection array. This time we are selecting _uniform or our uniform. Repeat the process above, this time looking for the line that reads this forceAddUniform "U_B_CombatUniform_mcam_worn"; in the export data. Remember we do not want the pilot gear at this stage so you should end up with:  
_uniform = ["U_B_CombatUniform_mcam","U_B_CombatUniform_mcam_tshirt","U_B_CombatUniform_mcam_vest","U_B_CombatUniform_mcam_worn"] call BIS_fnc_selectRandom;

Line 4 is our _vest AKA our PLCE/webbing/chest rig or whatever you call it. In this case however we only have 1 value. This will be our "basic" rifleman vest so select the vest from the line this addVest "V_PlateCarrier2_rgr"; in the rifleman/dragon/para-rescueman export data. It should end up as _vest = "V_PlateCarrier2_rgr";

Line 5 is our _backpack and again should be our basic backpack from the rifleman data. I'll leave it to you to figure it out (don't worry the video shows it).

The last section is a little strange and contains another new scripting function, the if statement. What we do here then is do something only IF the statement is true. Look at the code then:  
_backpackRadio = _backpack;  
if (GVARMAIN(mod_TFAR)) then {  
    _backpackRadio = "tf_rt1523g_big_bwmod";  
};  
Here then we set the _backpackRadio to be our backpack. Then IF GVARMAIN(mod_TFAR) is true, we overwrite it. OK, what the hell does this mean? In simple terms, if we are using the TFAR mod, we replace the backpack radio with the value inside the statement. Change the string to suite the radio backpack from the commanders export data and you should get:  
_backpackRadio = _backpack;  
if (GVARMAIN(mod_TFAR)) then {  
    _backpackRadio = "tf_rt1523g_big_rhs";  
};  

The finished product then should look like:  
_goggles = "G_Tactical_Clear";  
_helmet = ["H_HelmetSpecB_paint2","H_HelmetSpecB_paint1","H_HelmetSpecB_snakeskin"] call BIS_fnc_selectRandom;  
_uniform = ["U_B_CombatUniform_mcam","U_B_CombatUniform_mcam_tshirt","U_B_CombatUniform_mcam_vest","U_B_CombatUniform_mcam_worn"] call BIS_fnc_selectRandom;  
_vest = "V_PlateCarrier2_rgr";  
_backpack = "B_Kitbag_mcamo";  
_backpackRadio = _backpack;  
if (GVARMAIN(mod_TFAR)) then {  
    _backpackRadio = "tf_rt1523g_big_rhs";  
};

On to block 2 then. The original is:  
if (_role in ["fac","sl","ftl","g","jtac"]) then {  
    _vest = "V_PlateCarrierGL_mtp";  
};  
if (_role in ["ag","ammg"]) then {  
    _backpack = "B_Carryall_mcamo";  
};  
if (_role isEqualTo "crew") then {  
    _goggles = "G_Aviator";  
    _helmet = "H_PilotHelmetFighter_B";  
    _uniform = "U_B_PilotCoveralls";  
    _vest = "V_Rangemaster_belt";  
    _backpack = "B_Parachute";  
};  
if (_role isEqualTo "p") then {  
    _goggles = "G_Aviator";  
    _helmet = "H_PilotHelmetHeli_B";  
    _uniform = "U_B_HeliPilotCoveralls";  
    _vest = "V_PlateCarrier1_rgr";  
};  
if (_role isEqualTo "marksman") then {  
    _goggles = "G_Tactical_Clear";  
    _helmet = "H_Booniehat_mcamo";  
    _uniform = "U_B_CombatUniform_mcam_vest";  
    _vest = "V_PlateCarrier1_rgr";  
};  
What we have here then is a collection of if statements. Just like the radio one, these will only do something if the statement is true. In these cases we go through roles and add equipment as needed. Lets look at the first one:  
if (_role in ["fac","sl","ftl","g","jtac"]) then {
    _vest = "V_PlateCarrierGL_mtp";
};  
Here then we change the vest IF we are playing as the FAC, Squad Leader, Fire Team Leader, Grenadier or JTAC. Change the vest variable to suite the specialist vest we picked out for our commanders.

As with all variables the rest should make sense now. The roles are pretty self explanatory with p meaning Rotary Pilot and Crew filling the role of Jet Pilot. See if you can figure it out for yourself. If you get stuck, follow the companion video for this section.

Block 3 is smaller:  
_silencer = "";  
_pointer = "CUP_acc_ANPEQ_15";  
_sight = "optic_ACO_grn";  
_bipod = "";  
This block is used to create variables that we use later on in our weaponry. The variable names should make sense so copy in the data for our MX family suppressors and pointers. Leave bipod empty and make sight empty. Again if you get stuck, follow the video.

Block 4 is the first of our weapons:  
_rifle = ["arifle_MX_F", _silencer, _pointer, _sight, _bipod];
_rifle_mag = "30Rnd_65x39_caseless_mag";
_rifle_mag_tr = "30Rnd_65x39_caseless_mag_Tracer";  
Here we define the rifle, rifle ball ammo magazine and rifle tracer magazine. The weapon itself uses the variables we defined in block 3. This way we do not need to copy the strings since the variables already contain the strings. Go ahead and fill it out.

The remaining blocks are the other weapons available to our roles. RifleC for example is our carbine which is used by rotary pilots. If a piece of equipment needs something that isn't defined in block 3, simply add the data as a string. See if you can figure it out for yourself. As before, if you need help, follow the companion video.

Companion Video:

[Framework Wiki Part 4](https://youtu.be/U_D_nL4W1ns)

[Finished Product](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Examples/NATO-D.sqf) 

### Select AAC Assets to suite mission concept and terrain  

While our clan operates primarily as an infantry force, the AAC is a vital part of the mission plan providing logistic, medical and fire support to the infantry effort. Just as the infantry require the right tools for the job, so do the AAC. The AAC tools are obviously their aircraft and selecting the right aircraft for the job is critical to the success of the air effort.

The AAC operate a set of specific SOPs, each referring to an aircraft type and role. These "callsigns" are the building blocks of the air effort and should be dictated by the mission in the same way that the infantry weapons and terrain are. Each callsign then needs the tools to perform their individual role but you need not use all callsigns. You need to select those callsigns that will be able to be manned AND suite the mission.

The AAC air callsigns are as follows:
* Raven - Small to Medium sized Transport Helicopter providing medical and logistic support
* Giant - Medium to Large sized Transport Helicopter providing heavy logistic support
* Angel - Light Attack Helicopter providing recon and light Close Air Support
* Zeus - Helicopter Gunship providing recon and heavy Close Air Support
* Phantom - Ground Attack Fighter providing recon and heavy Close Air Support
* Banshee - Air Superiority Fighter providing recon, Suppression of Enemy Air Defence, Combat Air Patrol and Escort
* Condor - Fixed Wing or VTOL Transport Plane providing heavy logistic support
* Spooky - Fixed Wing or VTOL Gunship providing recon and heavy bombardment Close Air Support

The AAC also operate a selection of ground callsigns. These are designed to replace aircraft if your mission requires it. If, for example, you want to make a mission where we play as a guerrilla force, they would not normally be expected to have air support. They could however have other support assets and using the redundant pilots in these roles makes the most sense. The ground effect callsigns are as follows:
* Anvil - Infantry Fighting Vehicle or Main Battle Tank providing transport and Anti-Tank fire support replacing Raven, Giant, Zeus and Phantom
* Dragon - Mortar Team providing heavy bombardment fire support replacing Angel, Zeus, Phantom and Spooky
* Hunter - Sniper/Scout team providing close target recce replacing Angel, Zeus, Phantom, Banshee and Spooky

The final AAC callsign is Hammer. Hammer is the Forward Air Controller and acts as the link between the infantry and the AAC. This callsign can be filled by a dedicated AAC FAC or by a qualified infantry JTAC. This callsign is an infantry role and does not require a vehicle.

We need to select callsigns and aircraft that suite our mission concept. The concept remember is Special Forces targeting OPFOR infrastructure ahead of a friendly advance. Stratis as a terrain only has 1 airfield and to be honest it makes very little sense for us to be advancing from there. Instead it makes more sense for our advance to come in the form of a maritime attack. To that end we need a way to build an airfield on water. Luckily this is what Aircraft Carriers are for. We will use a combination of the Aircraft Carrier USS Freedom and the Landing Helicopter Dock USS Wasp to give us landing space for our aircraft.

This narrows down our selection of aircraft somewhat since we now know that we need carrier capable aircraft. While this doesn't really matter for helicopters, it does affect planes which must be able to land either vertically or using the arrestor wire system. We also need to bear in mind current AAC manning levels and the mission concept. SF would normally be able to call on very heavy support as part of their role and the AAC can usually count 2 pilots. Our aircraft needs then can be narrowed down to:
* Transport/Medical support - this gives us a way to transport infantry and deal with medical emergencies
* Heavy CAS - this is the asset that will destroy the target objectives but can also provide support if the infantry are compromised
* Air Superiority - essential for the operation of any aircraft over OPFOR territory

Ok, firstly we need to get rid of one of those assets since we won't have the pilots to man all the aircraft. We tie this into the mission story giving us the background story detail to help build immersion while solving the pilot issue. So far we know that our mission involves SF operating behind enemy lines and a friendly advance. We have no identified targets yet. Looking at our aircraft needs then, our air superiority fighter would only be needed while the airbase is active. The airbase features a beach and would be a major objective for any force assaulting Stratis. If we say that the friendly marines are assaulting the airbase first, this would eliminate the OPFOR air threat. This means that we won't need air superiority. By expanding the mission story then we have solved the aircraft manning problem without having to compromise on the operation of the clan.

We now need to think about the callsigns we do need. Heavy CAS is an easy choice. It must be carrier capable, must be from the NATO faction and must be able to deliver recon and some form of CAS. The F/A-181 ticks all of these boxes. This will operate from the USS Freedom. Secondly we need transport and medical support. This would be Raven but we might also need Giant at some stage. That is less of a problem since the Raven pilot can simply switch to Giant when needed. Since we only have 1 extra pilot, Raven will have to RTB or treat any wounded in the field. We can give Raven the most agile and capable NATO chopper without consideration of seating then and go for the MH-8. Giant is more tricky. While we could use the Huron, it doesn't suite our mission concept to have big slow choppers cruising around behind enemy lines. Since we're SF we can go for something a little cooler. If we switch Giant to Condor and use a VTOL, we can paradrop supplies and manpower into the area rather than landing. To that end then we will take the NATO V-44 Blackfish as Condor and scrap Giant. Both Raven and Condor will operate from the USS Wasp.

To recap then we will use:
* Phantom - F/A-181 Black Wasp operating from the USS Freedom
* Raven - MH-8 Hummingbird operating from the USS Wasp
* Condor - V-44 Blackfish operating from the USS Wasp

We know what we need, now we need to setup our "HQ".

### Layout initial "HQ" starting/respawn area

The details on setting up the HQ are listed in their own page [here](https://github.com/jasonjoyce971/GOL_JAS_Framework/wiki/HQ-Setup)  

While that gives us the basics we will go through it for the purposes of this tutorial. First up then we must delete the stuff we will not use. This includes the OPFOR player slots and crates, the INDEP player slots and crates and the SWAT ammo box. We also delete the entire AAC spawner for this operation. The reason we do this is because the AAC spawner will give us basic NATO aircraft but we want something different.

With that done, drag the BLUFOR items to the south west coast of the airfield. This is where we will place our ships.

We need to arrange our ships so that we can deploy from them safely and in a way that limits the time taken to get to the fighting. Placing them side by side is the easiest way of achieving this but which direction should we use? We need to consider the flight paths of the AAC to determine this. If this was a static airbase there wouldn't be any options but you cannot simply throw a plane at a ship in any direction. The pilot must make an approach meaning he needs a clear run at the flight deck. The flight path then becomes a sort of oval. You have an outbound route and an inbound route that form to long oval sides with the AO and the airbase forming the short sides. To make things run more smoothly and thus speed up turnaround times in mission, we should align the ships with the oval. The AO is roughly to the East of the ships so we know that our "long edges" will roughly run East-West. That makes our "short edges" North-South. If the pilot was landing toward the South he would be exposed to the enemy at the airbase while he makes his approach so we want him to land travelling North to minimise the danger. This means that we should make the USS Freedom face North. We then place the USS Wasp to the West of the Freedom. We do this since the Wasp is where our medical facility will be and we don't want to risk it to enemy fire.

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/shipposition.jpg)

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/shippositionmap.jpg)

Note that to make the USS Freedom face North you must set its Z Rotation to 180. Also note that we use the empty version of the USS Wasp so we do not have to worry about automatically spawned vehicles ruining our HQ Area.

Before we can use the ships then, we need to layout the deck spaces. The USS Freedom needs to have facilities to service our F/A-181s while the USS Wasp needs to have our medical and respawn facilities along with our transport aircraft. Furthermore each ship must be usable. There is no point in having a deck filled with planes if you can't taxi to take off! The decks are marked with "crows feet" to help you line up the aircraft in a safe way. These markings show pilots safe places to park their aircraft so it makes sense for us to use them to line things up to begin with. The details on crows feet are available [here](http://www.gol-clan.co.uk/forum/topic/2826-landing-helicopter-dock-operations/).

The USS Freedom is the easier of the two platforms to configure so we will start with her. To make her operational then we need:
* At least 2 F/A-181s (one to fly and a spare)
* Firewills rearm object to allow the pilots to rearm/refuel/repair as needed  

To keep the aircraft away from the working parts of the deck, we will use the lifts. They serve no purpose on this ship so make perfect parking spots. We will also place rearm objects close to each lift to allow the pilots to select their payload prior to take off. Finally we will add another rearm object between the front 2 catapults to make rolling resupply faster:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/FreedomAssets.jpg)

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/FreedomLayout.jpg)

The USS Wasp takes a bit more effort. As with the Freedom, there is a list of operational requirements:
* At least 2 MH-8s (one to fly and a spare)
* At least 2 V-44s (one to fly and a spare)
* Resupply crates (positioned in such a way that the AAC can load them)
* Medical facilities (a clear area with medical supplies where the AAC can treat T-2s)
* Role selection box
* Initial Player spawn points  

To begin with then we need to allocate deck space to the aircraft. They need to be able to lift and land safely so each chopper can use specific parking spots as laid out in the [AAC LHD SOP](http://www.gol-clan.co.uk/forum/topic/2826-landing-helicopter-dock-operations/). By carefully positioning the aircraft then, we populate the flight deck:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/WaspAssets.jpg)

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/WaspLayout.jpg)

Note that these aircraft do not need the rearm object since they are not armed. They do however, need a way to re-fuel and repair. We can achieve this by using the service station object. We need deck space for this that is big enough to hold both our Condors and our Ravens. Delete the rear most V-44 and position the service station object on the crows foot remembering to raise it to deck height!

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/ServiceStation.jpg)

We now have a clear space where the choppers can land to be serviced. We can also use this area for our supply crates and medical area giving us a "chopper admin area" at the rear of the LHD:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/SupplyCrates.jpg)

The last thing to position then is the role selection box and the player initial spawn points. We could put these on the hangar deck, on the well deck or even inside the superstructure but for the purposes of this tutorial we will just put them on the flight deck. Drag them over and position them in the chopper admin area, remembering to raise them to deck height. Note we position the role selection box off to the side of the deck so that when we move away from base, the deck is clear:

![](https://github.com/jasonjoyce971/GOL_JAS_Framework/blob/master/Images/PlayerPositions.jpg)