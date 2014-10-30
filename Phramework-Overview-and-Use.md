**PH3 Versions:**
The latest Stable and Development versions can be found via the [release tab](https://github.com/Phantomsmedia/Phramework/releases) and the [direct download](https://github.com/Phantomsmedia/Phramework/archive/master.zip). 

It is advised that you always use the Development version of Ph3, as this is the absolute latest iteration. The Stable version is simply the most recent version that is bug-free. The problem with this, however, is that it may not be using mods that have been added since it's release.

**Installation:**

Now that you have downloaded the ZIP achive, extract to the desktop and open the folder inside named "Phramework-master". Within the folder is the mission template for Ph3; this is identified as Ph3.VR. Simply place this folder in....

_Documents/Arma 3 - Other Profiles/*playername*/missions_

**Changing Maps & Renaming Missions:**

By default, the template is set on the Virtual Reality map. This is shown by the folder's extension. To change the map, simply change the extension. To change the mission's name, change "Ph3" to whatever you desire it to be.

_Keep in mind however, all missions you wish to submit to the community must be named in the following format:_

PMT_(CO/TVT)(Player Count)_(Mission Name)

_Example:_

PMT_CO48_ISIS_Occupation


***


**In-Game Editor:**

Once in-game, open up the editor and load up the Ph3.VR template.

When it opens, you will see three factions. One for BLUFOR, INDFOR, and OPFOR. Pick the sides you're going to use, and delete the ones you won't.

*Be sure to keep the modules and units next to the "Required Modules" marker. Under no circumstances do you delete these.

To choose your faction, open up your mission's folder, and go to the "f" folder, and then the "assignGear" folder. Delete the the assignGear of the base faction you're going to use.

BLUFOR = f_assignGear_nato
INDFOR = f_assignGear_aaf
OPFOR = f_assignGear_csat

Now, open up the "Custom Factions" folder. Inside are all the factions we have in the Phramework. Simply open the folder of the faction of your choice, and paste it back in the "assignGear" folder.


![](http://i.imgur.com/XhK5l7X.jpg)


***


**Editing the Briefing:**

To edit your mission's briefing, open your mission folder, open the f folder, and open the briefing folder. Once inside, open the file of the player's army with notepad.

_It is highly recommended that you download and use [Notepad++](http://notepad-plus-plus.org/) for this. It makes editing way easier._

The following sections should be edited....

**Credits:** Who/what helped you during mission development.

**Administration:** Any important information you want the admins to know, like when the mission is supposed to end.

**Execution:**

**- Commander's Intent:** Summary of the Commander's Plan.

**- Movement Plan:** Orders for how units will travel.

**- Fire Support Plan:** Orders for fire support units (air, armor, mortars, etc.).

**- Special Tasks:** Orders for specific units.


**Mission:** Description of the overall mission.


**Situation:** Summary of the current situation as of the missions start.

**- Enemy Forces:** Present enemies.

**- Friendly Forces:** Present friendlies

To change the mission name and author, open the description file with notepad.

The following sections should be edited....

**onLoadName:** Mission name.

**author:** Mission author.

***

**Editing Gear Loadouts:**

To change the gear loadouts of units, go to your mission folder, the f folder, and open the assignGear folder. Inside are the gear loadouts of different armies. In this case, we'll use f_assignGear_nato.

**Weapons:**

You can change what weapons a unit uses according to their class, which is shown above the actual weapon value. The "Standard Rifleman" section, for example, dispenses the weapon of your choice to MMG Assistant Gunners, Assistant Automatic Rifleman, MAT Assistant Gunners, MTR Assistant Gunners, and Riflemen.

From here on, it's self-apparent.

![](http://i.imgur.com/lmfwQOp.jpg)

**Uniforms:**

Within the same document, you can change the unit's uniforms.

Ph3 randomly selects a uniform, vest, and helmet based on what you put under the "Basic clothing" and "Armored vests" lines.

![](http://i.imgur.com/3xZCCc9.jpg)


***


**Miscellaneous:**

The following topics are miscellaneous features that Ph includes.

**Force AI To Use Flashlights:**

If you want the AI in your mission to use flashlights instead of NVGs, you must delete the /*  */ and the four // below the "// Remove NVGs" line in the init.SQF file. The section is located at the bottom.

![](http://i.imgur.com/D1J8u50.jpg)