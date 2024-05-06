Welcome to the Vanilla Achievements Expanded wiki!

![](https://github.com/Vanilla-Expanded/VanillaAchievementsExpanded/blob/main/About/Preview.png)

# Modding with Vanilla Achievements Expanded  
If you are looking to add your own achievements for some mod you made, it's a pretty simple process. 

All you have to do is make the proper AchievementDefs. You don't need to patch them in either. Just put them in Defs and if AchievementsExpanded is loaded it will generate the cards for your achievements. 

## AchievementDef XML

The XML side of things is very straight forward, all you need is an AchievementDef. This will generate the appropriate Achievement card on start up.

```xml
<AchievementsExpanded.AchievementDef>
	<defName></defName>
	<label></label>
	<description></description>
		
	<tracker Class=""></tracker>
	
	<texPath></texPath>
	<points></points>
</AchievementsExpanded.AchievementDef>
```

This is what the general AchievementDef looks like. It has your generic def, label, and description that accompanies every RimWorld Def, as well as 3 additional fields that you must include.

### tracker
This one right here is by far the most important one. Without this, your save won't even load up. The game needs to know what Tracker you are using, and what that class is. For a list of Trackers you can use, either look at the source code under _Source/AchievementsExpanded/AchievementsExpanded/Tracker_, look at some examples in the various xml files of the AchievementDefs provided from this mod, [or read the list here](https://github.com/Vanilla-Expanded/VanillaAchievementsExpanded/wiki/Available-Trackers).

Each tracker will have its own fields to fill out. This is because each tracker is looking at different things to determine whether it will unlock, count up, or do nothing. For example on some trackers if you don't put in a def it will count up / unlock for _any_ def. 

### texPath
Texture path of icon that will be displayed on the Achievement card. Pretty straight forward.

### points
Total points awarded should the player unlock this card

There are 2 optional fields you can specify as well, if you choose to deviate away from the default.

### bgtexPath
Background texture path, defaults to the vanilla gizmo background (blue box with slight shine)

### tab
Achievement Tab your achievement will go under. More information about achievement tabs below.

**Your AchievementDef should look something like this:**
```xml
<AchievementsExpanded.AchievementDef>
	<defName>theArchitect</defName>
	<label>The Architect</label>
	<description>Build 1000 Walls</description>
	
	<tracker Class="AchievementsExpanded.BuildingTracker">
		<def>Wall</def>
		<count>1000</count>
	</tracker>
	
	<texPath>Achievements/TheArchitect</texPath>
	<points>10</points>
</AchievementsExpanded.AchievementDef>
```
The resulting Achievement card is this (locked and unlocked):

![](https://i.imgur.com/MnOi1Ed.png)

## AchievementTab XML
Sort of like a new ResearchTabDef, except this is much more straight forward. Just create an AchievementTabDef with a unique defName and a good label (will be displayed on the tab). That's it. It will look something like this:
```xml
<AchievementsExpanded.AchievementTabDef>
	<defName>Main</defName>
	<label>Main</label>
</AchievementsExpanded.AchievementTabDef>
```
An example of two Achievement tabs:

![](https://i.imgur.com/y6y7b1e.png)

I recommend creating your own AchievementTab if you plan to add a lot of achievements, or if you have multiple mods you want categorized under a specific tab.


