**PH3 Versions:**
The latest Stable and Development versions can be found via the [release tab](https://github.com/Phantomsmedia/Phramework/releases) and the [direct download](https://github.com/Phantomsmedia/Phramework/archive/master.zip). 

It is advised that you always use the Development version of PH3, as this is the absolute latest iteration. The Stable version is simply the most recent version that is bug-free. The problem with this, however, is that it may not be using mods that have been added since it's release.

**Installation:**

Now that you have downloaded the ZIP achive, extract to the desktop and open the folder inside named "Phramework-master". Within the folder is the mission template for PH3; this is identified as F3.Altis. Simply place this folder in....

_Documents/Arma 3 - Other Profiles/*playername*/missions_

**Changing Maps & Renaming Missions:**

By default, PH3 is set on the Altis map. This is shown by the folder's extension. To change the map, simply change the extension. To change the mission's name, change "F3" to whatever you desire it to be.

_Keep in mind however, all missions you wish to submit to the community must be named in the following format:_

PMT_(CO/TVT)(Player Count)_(Mission Name)

_Example:_

PMT_CO48_ISIS_Occupation


***


**In-Game Editor:**

Once in-game, open up the editor and load up the F3.Altis template.

When it opens, you will see units from several different armies. Enable markers to better identify which armies are which. Once you choose an army or armies you want the players to be, delete the rest.

_Be sure to keep the modules and units next to the "Required Modules" marker. Under no circumstances do you delete these._

![](http://i.imgur.com/jAwcqOv.jpg)

![](http://i.imgur.com/TRT1ObG.jpg)

================================================================================================================================
***


**Editing the Briefing:**

To edit your mission's briefing, open your mission folder, open the f folder, and open the briefing folder. Once inside, open the file of the player's army with notepad.

_It is highly recommended that you download and use [Notepad++](http://notepad-plus-plus.org/) for this. It makes editing way easier._

The following sections should be edited....

**Credits: **Who/what helped you during mission development.

[b]Administration:[/b] Any important information you want the admins to know, like when the mission is supposed to end.

[b]Execution:[/b]
[b]- Commander's Intent:[/b] Summary of the Commander's Plan.
[b]- Movement Plan:[/b] Orders for how units will travel.
[b]- Fire Support Plan:[/b] Orders for fire support units (air, armor, mortars, etc.).
[b]- Special Tasks:[/b] Orders for specific units.

[b]Mission:[/b] Description of the overall mission.

[b]Situation:[/b] Summary of the current situation as of the missions start.
[b]- Enemy Forces:[/b] [color=white]Present enemies.[/color]
[b]- Friendly Forces:[/b] [color=white]Present friendlies[/color]

To change the mission name and author, open the description file with notepad.

The following sections should be edited....

[b]onLoadName:[/b] Mission name.
[b]
author:[/b] Mission author.
[/color]
[color=orange]================================================================================================================================[/color]

[color=orange][b]Editing Gear Loadouts:[/b][/color]

[color=white]To change the gear loudouts of units, go to your mission folder, the f folder, and open the assignGear folder. Inside are the gear loadouts of different armies. In this case, we'll use f_assignGear_nato.
[/color]

[center][IMG]http://i.imgur.com/T1OslOq.png[/img][/center]

[color=white]This picture shows the loadout for the standard rifleman, aswell as other classes that use the same loadout.

You can change the primary weapon, it's ammo, and it's attachment.

[color=orange][b]Specific Unit Gear:[/b][/color]

Further down are the loadouts for specific units. The NATO Team Leader, for example, is armed with an MXGL with 7 magazines and 5 Gl shells and other equipment like a backpack radio and pair of binoculars. If you wanted to adjust the number of magazines this unit has, simply change the [i]7[/i]. This is also true for GL Shells, grenades, and even items like bandages.

[center][IMG]http://i.imgur.com/06jSM87.png[/img][/center]