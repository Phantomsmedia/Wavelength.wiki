Before creating a new faction, it's suggested that you have a decent grasp of the .sqm structure and have [Notepad++](http://notepad-plus-plus.org/) installed. Note that you _do not_ need an understanding of .sqf scripting.

DO NOT create a custom group in Ph3 for a mission!! So many things could go wrong. It needs to be OK'd and added to the main Ph3 first.

To do this, you need a grasp of the .sqm structure, or at least willing to drown yourself in it. You do NOT need an understanding in .sqf scripting, as I have zero. 

You don't need to ask the devs. Do it yourself, make a difference and be such a big help. Factions are REALLY hard for one person to do, when he's doing 20 factions. Doing 1 is rather easy though.

This is something we've done for every faction, bar the initial 4, you see in Ph today. F2 had nearly the same steps. It is hell, but in the end, it is so worth it.

Before we embark, these are the steps:
mission.sqm
folk_setGroupIDs.sqf
fn_folk_assignGear.sqf
folk_setLocalGroupMarkers.sqf
briefing.sqf
create folk_assignGear_(faction)
create f_briefing_(faction)

Ask yourself this: 

Am I adding a faction that isn't in Ph already?

Am I adding a faction that IS in Ph, but I'm adding a subcategory? Such as CSAT Guard Infantry, as we already have CSAT.


Creating a Pull Request

First, you need to create a pull request. This lets the Devs know you're working on something, and track your progress and then easily merge your edit with the main branch.

Download GitHub Client: https://windows.github.com/

Submit Pull Request: https://github.com/Phantomsmedia/Phramework/pulls

How to use Pull: https://help.github.com/articles/using-pull-requests


Now, lets go back to those original questions.



Adding a Faction that ISN'T in Ph already?

Start at the .sqm level. You will need Notepad++.

1.Open the Ph file within ArmA 3. 
2.Copy one of the default factions over to another editor file (assuming CSAT for this demonstration). Save this as 00x, for easy finding.
3.Go to 00x in your missions folder and open .sqm with notepad++.
4.Find the first occurrence of a CSAT soldier. 
5.Go in-game, and find the faction you want to add, select a role that is similar to the first CSAT soldier's role. 
6.Cntrl + F. 
7.Find and replace.
8.In the SQM, where it says "Vehicle", copy that class name into find. 
9.Go back in-game, go to the role you found, at the top right of the editor window, you'll see a classname. Copy that.
10.Paste that into replace.
11.Replace in entire file.
~~~
12.Do this for every role you find within the .sqm, make sure you set AT soldiers from CSAT are AT soldiers in the new faction.
~~~
13.Stay in the .sqm. 
14.Cntrl + F
15.Find: CSAT_
16.Replace: MyFaction_ (or if your faction has multiple factions: MyFaction_Camo_)
17.Cntrl + F
18.Find: CSAT
19.Replace: My Faction (Space if necessary)

.sqm is done for now.

20.Go in-game again, hit load, and load the mission again. Your edits should be there. Copy these units, paste into Ph3.

21.Go into Ph3 .sqm. Filter for MyFaction_ (this will find first soldier in your faction. We have over 1million characters in the .sqm, don't find it manually.
22.Highlight the entire faction.
23.Cntrl+F
24.Find: init=
25.Replace: player="PLAY CDG"; init= 
That sets the faction as playable. DO NOT SET ANY UNIT IN THE FACTION AS PLAYABLE BEFOREHAND.

26..sqm is done. Save via notepad++.
27.Go to f/assigngear
28.copy and paste gear from vanilla faction, and the _b gear.
29.Rename to your faction.
30.Go to fn_assigngear.sqf
31.Edit the block that calls for the faction name and then reports the .sqf
32.Find the faction name by google, or go in-game and place this in the init of a unit in your faction: hint format["%1", faction player];
33.the .sqf reported should be the f_assignGearMyFaction.sqf
34.Open the assignGearMyFaction
35.Edit gear values.

Gear is done.
~~~
36.Go to f/briefing
37.Copy briefing from your vanilla faction
38.rename to your faction
39.edit value in the file that states what faction it is for

40.Open briefing.sqf
41.Edit this block: 
Code: [Select]
// ====================================================================================

// BRIEFING: BLUFOR > NATO
// The following block of code executes only if the player is in a NATO slot; it
// automatically includes a file which contains the appropriate briefing data.

if (_unitfaction == "BLU_F") exitwith {

#include "f\briefing\f_briefing_nato.sqf"

// DEBUG
	if (f_var_debugMode == 1) then
	{
	player sideChat format ["DEBUG (briefing.sqf): Briefing for %1 slot selected.",_unitfaction];
	};
};

// ====================================================================================


42.Replace faction BLU_F with your faction.

43.Replace .sqf with your faction's SQF you have created.

Briefing done.
~~~
44. open f/groupmarkers
45.open f_setlocalgroupmarkers
46.copy the entire first block for NATO.
47.rename BLUFOR and NATO to your side and faction.
48."case 'blu_f'" should be "case 'myfaction'"

49.Highlight your block
50.Cntrl+F
51.Find: NATO_
52.replace: myfaction_

53.Save.

~~~
54.Open f/setgroupid
55.open f_setgroupids.sqf
56.Copy first NATO block
57.Rename BLUFOR and NATO to fit your side and faction
58.Highlight your block
59.Cntrl + F 
60.Find: NATO_
61.Replace: MyFaction_
62.Cntrl+F
63.Find: NATO
64.Replace: My Faction (Spaces if necessary)

~~~

65.Merge request with PH3 main: https://help.github.com/articles/using-pull-requests

66.Await contact by Ph3 dev or immediate merge.

Congrats.

Adding a Faction that IS in Ph already?

Follow steps until you reach step 19. The follow are step 20, 21, but you need to go back and start at step 20 from above, once done with below.

20. Cntrl+F
Find: f_fnc_assignGear
Replace: f_fnc_assignGearAlternateMyFaction

21. Save .sqm
22. check unit in-editor, their init should have that code in it now.
23. Open description.ext.
24. Go to line 342. 
25. Copy from the top "class assignGear..." to "};"
26. Paste below that block.
27. Rename top "class assignGear" to "class assignGearAlternateMyFaction"
28. Rename bottom "class assignGear" to "class assignGearAlternateMyFaction"
29. Go to f/assignGear
30. Copy AssignGearFaction from the faction already existing that you're building your group into.
31. Rename "f_assignGearFaction.sqf" to "fn_assignGearAlternateMyFaction"
32. Pray.
33. Edit contents of new gear script.
34. Test
35. Follow other steps.