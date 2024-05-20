These are the trackers that can be added to the AchievementDef. As their name suggest, trackers keep track of different things in the game, such as number of items created, number of pawns recruited, enemies killed, etc.

Here is a summary of all trackers:

* [AbilityCountTracker](#AbilityCountTracker): Counts the amount of abilities colonists have.
* [AbilityUseTracker](#AbilityUseTracker): Tracks every time an ability is used.
* [AnimalBondedTracker](#AnimalBondedTracker): Counts the number of animals of a given kindDef that have bonded with a colonist. It doesn't count the amount of animals currently bonded.  
* [BirthsTracker](#BirthsTracker): Counts the amount of naturally born children in the colony.
* [BuildingTracker](#BuildingTracker): Counts the amount of built buildings of a given def. It doesn't check if the buildings are still existing, only that their construction was finalized. 
* [MultipleBuildingTracker](#MultipleBuildingTracker): Counts the amount of built buildings of a given list of defs. It doesn't check if the buildings are still existing, only that their construction was finalized. 
* [ShipBuildingTracker](#ShipBuildingTracker): This tracker is solely made to track the completion of building an end game Ship so there is probably no reason to use this as it is already included in an achievement provided by this mod.  
* [EntitiesInHoldTracker](#EntitiesInHoldTracker): Tracks the amount of Anomaly entities held in containment.
* [GeneAddedTracker](#GeneAddedTracker): Tracks the amount of given genes present in colonists.
* [HediffDeathTracker](#HediffDeathTracker): Tracks when a pawn dies, and the health condition that caused its death.
* [HediffTracker](#HediffTracker): Tracks pawns having a hediff.
* [MultiHediffTracker](#MultiHediffTracker): Tracks pawns having a list of hediffs.
* [IdeosTracker](#IdeosTracker): Counts the amount of different ideoligions present in the colony.
* [IncidentTracker](#IncidentTracker): Tracks an incident being triggered.
* [IncidentSeasonalTracker](#IncidentSeasonalTracker): Tracks an incident being triggered in a given season.
* [IngestionTracker](#IngestionTracker): Tracks pawns eating a thing.
* [ItemTracker](#ItemTracker): Tracks the amount of items possessed by the colony.
* [ItemCraftTracker](#ItemCraftTracker): Tracks the amount of items crafted by a colonist. 
* [KillTracker](#KillTracker): Tracks the amount of pawns killed.
* [KillTrackerWithOr](#KillTrackerWithOr): Tracks the amount of pawns killed, checking against a list.
* [BondedAnimalOnFireTracker](#BondedAnimalOnFireTracker): Same functionality as KillTracker except the pawn being killed must have a bond and also be on fire.
* [MechClusterDefeatTracker](#MechClusterDefeatTracker): Tracks amount of mech clusters defeated by the player.
* [MentalBreakTracker](#MentalBreakTracker): Tracks mental breaks being triggered in a colonist.
* [ModAmountTracker](#ModAmountTracker): Tracks number of mods active on the modlist.
* [MoodTracker](#MoodTracker): Tracks the average colony mood.
* [NociosphereTracker](#NociosphereTracker): Tracks activations of a Nociosphere.
* [PlantTracker](#PlantTracker): Tracks amount of plants harvested by colonists.
* [PrisonerJoinedTracker](#PrisonerJoinedTracker): Tracks amount of prisoners on the colony.
* [QuestTracker](#QuestTracker): Tracks quests completion and their outcome.
* [RaceDefTracker and KindDefTracker](#RaceDefTracker-and-KindDefTracker):
* [RecordEventTracker](#RecordEventTracker): Tracks records made by the game. These are the ones that appear on the History -> Statistics screen.
* [RecordTimeTracker](#RecordTimeTracker): Tracks records made by the game. These are the ones that appear on the History -> Statistics screen.
* [ResearchTracker](#ResearchTracker): Tracks research projects.
* [RoyalTitleTracker](#RoyalTitleTracker): Tracks amount of royal titles among colonists.
* [SettlementDefeatTracker](#SettlementDefeatTracker): Tracks a settlement being defeated by the player.
* [SkillTracker](#SkillTracker): Tracks skills of the colonists.
* [SlaveJoinedTracker](#SlaveJoinedTracker): Tracks amount of slaves on the colony.
* [TimeTracker](#TimeTracker): Tracks game time passed.
* [TraderTracker](#TraderTracker): Tracks trades being completed.
* [WealthTracker](#WealthTracker): Tracks colony wealth.
* [XenotypeDefTracker](#XenotypeDefTracker): Tracks amount of colonists belonging to a particular xenotype.

**If a tracker has "Inherits from..." in the title, it means you can use whatever fields are provided in the "Parent" tracker.**

## AbilityCountTracker
**Description**
Counts the amount of abilities colonists have.

**Fields**  
* `count` the amount of abilities possessed by a pawn or all pawns in order to unlock the achievement.  
* `abilityDef` the defName of the ability being tracked.
* `abilityDefs` or alternatively, a list of defNames to track different abilities.
* `onlyPsycast` is false by default. If true, it will only track psycasts, and not other abilities.
* `total` is false by default. If true, it will count the total amount of abilities across all colonists.
* `countTemporary` is false by default. If true, temporary pawns such as those granted by a royal permit will count towards `total` too.

## AbilityUseTracker
**Description**
Tracks every time an ability is used. 

**Fields**  

* `count` the amount of times the ability or abilities needs to be cast.
* `abilityDef` the defName of the ability being tracked.
* `abilityDefs` or alternatively, a list of defNames to track different abilities.
* `casterThingDef` the ThingDef of the caster.
* `targetThingDef` the ThingDef of the target.
* `targetThingDefs` or alternatively, a list of defNames to track different targets.
* `checkTargetOnlyOfPlayerFaction` false by default, if true, it will only track casts on pawns belonging to player faction.
* `targetFactionTechLevel` the tech level of the faction the target belongs to.
* `onlyPsycast` false by default. If true, it will only track psycasts, and not other abilities.
* `onlyPlayerFaction` true by default. If false, it will also track casts by other faction's pawns.
* `targetBelowHealthPercentage` a float from 0 to 1 defining the health percentage of the target.
* `targetOnFire` false by default. If true, it will only track uses of the ability or targets on fire.
* `targetManhunter` false by default. If true, it will only track uses of the ability or targets on an aggro mental state (Berserk and such probably counts too!).

## AnimalBondedTracker  
**Description**
Counts the number of animals of a given kindDef that have bonded with a colonist. It doesn't count the amount of animals currently bonded.  

**Fields**  
* `kindDef` the PawnKindDef of the animal being bonded.  
* `count` the number of animals that need to bond in order to unlock the achievement.  

**Additional Notes**  
If no `kindDef` is specified, any animal being bonded will count  

## BirthsTracker
**Description**
Counts the amount of naturally born children in the colony.

**Fields**  
`count` the number of naturally born children. Vat babies are not tallied.

## BuildingTracker
**Description**
Counts the amount of built buildings of a given def. It doesn't check if the buildings are still existing, only that their construction was finalized. 

**Fields**  
* `def` the ThingDef building being built.  
* `madeFrom` the stuff ThingDef it is being made from.  
* `count` the number of times it needs to be built in order to unlock this achievement.  

**Additional Notes**  
If no `def` is specified, any building will count.  
If no `madeFrom` is specified, any stuff will count (including buildings with no stuff)

## MultipleBuildingTracker
**Inherits from BuildingTracker**

**Description**
Counts the amount of built buildings of a given list of defs. It doesn't check if the buildings are still existing, only that their construction was finalized. 

**Fields**  
`buildingsList` a list of ThingDefs being built. Any of the buildings in the list will count towards the achievement.

## ShipBuildingTracker
**Inherits from BuildingTracker**

**Description**
This tracker is solely made to track the completion of building an end game Ship so there is probably no reason to use this as it is already included in an achievement provided by this mod.  
_No fields required for this tracker, and no fields from BuildingTracker will be used or checked._

## EntitiesInHoldTracker
**Anomaly DLC**

**Description**
Tracks the amount of Anomaly entities held in containment.

**Fields**  
`totalEntities` if set to a number larger than 0, the tracker will just count the total number of entities held, regardless of type. If 0 or not specified, it will instead use entitiesList.

`entitiesList` a Dictionary of ThingDef and int to specify entity defs and count for each of them.
Dictionary example for `entitiesList`:
```xml
<entitiesList>
    <li>
        <key>Revenant</key>
        <value>2</value>
    </li>
    <li>
        <key>Nociosphere</key>
        <value>3</value>
    </lie>
</entitiesList>
```

## GeneAddedTracker
**Biotech DLC**

**Description**
Tracks the amount of given genes present in colonists.

**Fields**  
`genesList` a Dictionary of Genedef and int specifying the genes that will be counted and their amounts

Dictionary example for `genesList`:
```xml
<genesList>
    <li>
        <key>Hemogenic</key>
        <value>2</value>
    </li>
    <li>
        <key>Hair_SnowWhite</key>
        <value>3</value>
    </lie>
</genesList>
```

## HediffDeathTracker
**Description**
Tracks when a pawn dies, and the health condition that caused its death.

**Fields**  
* `def` the HediffDef that caused the pawn's death.  
* `count` the number of times a pawn needs to die under this specific hediff in order for it to unlock this achievement.
* `onlyCountPlayerPawns` is true by default. If false, it will also count deaths of non-player pawns.

**Additional Notes**  
If no `def` is specified, it will count for all HediffDefs.

## HediffTracker
**Description**
Tracks pawns having a hediff.

**Fields**  
* `def` the HediffDef applied to a pawn.  
* `count` the number of times the HediffDef will need to be applied for this achievement to be unlocked.
* `onlyCountSlaves` false by default, if true, only slaves of the colony will be considered to unlock the achievement
* `onlyCountGhouls` false by default, if true, only ghouls of the colony will be considered to unlock the achievement
* `countAllMapPawns` false by default, if true, all pawns will be considered to unlock the achievement, instead of only colony pawns

**Additional Notes**  
If no `def` is specified, any HediffDef will be counted.  

## MultiHediffTracker
**Inherits from HediffTracker**

**Description**
Tracks pawns having a list of hediffs.

**Fields**  
* `defs` the HediffDefs being tracked.  
* count -> There is no count field, however `defs` is a dictionary meaning it takes in 2 inputs. The second input is the count.

eg.
```xml
<defs>
    <li>
        <key>WoundInfection</key>
        <value>3</value>
    </li>
</defs>
```
This would translate to "Have a pawn gain WoundInfection 3 times"

**Additional Notes**  
HediffTracker fields are there, but are not applicable for this tracker. It won't throw an error if you include them but they won't be checked / counted.

## IdeosTracker
**Description**
Counts the amount of different ideoligions present in the colony.

**Fields**  
`count` the desired amount of different ideoligions.  

## IncidentTracker
**Description**
Tracks an incident being triggered.

**Fields**  
* `def` the IncidentDef being tracked.  
* `count` the number of times this Incident must trigger in order for this achievement to be unlocked.  

**Additional Notes**  
If no `def` is specified, any Incident will count

## IncidentSeasonalTracker
**Inherits from IncidentTracker**

**Description**
Tracks an incident being triggered in a given season.

**Fields**  
`allowedSeasons` the Seasons this incident must occur in for it to be counted.

## IngestionTracker
**Description**
Tracks pawns eating a thing.

**Fields**  

* `count` the amount of ingestions
* `ingestorThingDef` the ThingDef of the pawn doing the eating
* `ingestorsThingDefs` same as ingestorThingDef, but on a list, to specify different ThingDefs of pawns doing the eating
* `foodDef` the ThingDef of the thing being eaten
* `checkIfCorpse` false by default. If true it will check if the item is a Corpse
* `checkIfTree` false by default. If true it will check if the item is a Tree
* `onlyCountAnimals` false by default. If true it will only check animals and not Humanlikes. This variable is the first thing checked
* `onlyPlayerFaction` true by default. If false it will check for pawns eating that are not part of the player faction
* `quality` checks for a given quality of the item being eaten (useless in vanilla as food never has quality)  
* `includeIngredientDef` checks for a given ThingDef as an ingredient of the thing being eaten

## ItemTracker
**Description**
Tracks the amount of items possessed by the colony.

**Fields**  
* `def` the ThingDef of the item being tracked. 
* `count` the number of this item you need in your colony for this achievement to be unlocked.
* `thingList` a list of ThingDefs to track. If this is used, then def is ignored.
* `mustHaveAll` if true, it checks that the player has all the items in thingList. If false or not specified, just one item being present will do.
* `considerQuality` if true, quality of items will be considered too.
* `quality`, by default is Normal, but you can specify it.

**Additional Notes**  
This tracker is checked every 2000 ticks to track item counts in the colony.

## ItemCraftTracker
**Description**
Tracks the amount of items crafted by a colonist.

**Fields**  
* `def` the ThingDef of the item being crafted.  
* `madeFrom` the ThingDef of the Stuff of the `def`.  
* `quality` the minimum Quality of the item being crafted.  
* `count` the number of times this item needs to be crafted in order for this achievement to be unlocked.  
* `includeingredient` if specified, it will check for this ThingDef as an ingredient for the item being crafted

**Additional Notes**  
If no `def` is specified, any item will count.  
If no `madeFrom` is specified, any (or if none present) stuff will count.  
If no `Quality` is specified, any will count. Qualities that are higher than what you put will also count.

## KillTracker
**Description**
Tracks the amount of pawns killed.

**Fields**  
* `kindDef` the PawnKindDef of the pawn being killed.  
* `raceDef` the ThingDef (race) of the pawn being killed.  
* `factionDefs` the factions the pawn being killed must belong to in order to count.  
* `instigatorFactionDefs` the factions the instigator (pawn / object doing the killing) must belong to in order to count.  
* `count` the number of kills given the other checks are true in order for this achievement to count.  
* `xenotypeDef` the XenotypeDef of the pawn being killed. 
* `instigatorThingDef` the ThingDef of the instigator doing the killing. 
* `weaponDef` the ThingDef of the weapon used by the instigator of the killing.

**Additional Notes**  
`kindDef` and `raceDef` are interchangeable. Use whichever one is more appropriate.  
If no `kindDef` is specified, it will then check `raceDef`.  
If no `raceDef` is specified and no `kindDef` was specified either, all kills will count given faction fields match.  
If no `factionDefs` are specified, all factions will count.  
If no `instigatorFactionDefs` are specified, kills from any faction will count. (Not recommended, raiders will bloat the count).  

## KillTrackerWithOr
**Inherits from KillTracker**

**Description**
Tracks the amount of pawns killed, checking against a list.

**Fields**  
`kindDefList` a Dictionary of PawnKindDef and int specifying the PawnKindDefs that will be counted and their amounts

**Additional Notes**  
`kindDef` and `raceDef` are ignored if present  

## BondedAnimalOnFireTracker
**Inherits from KillTracker **

**Description**
Same functionality as KillTracker except the pawn being killed must have a bond and also be on fire.  
No additional fields included.  

## MechClusterDefeatTracker
**Description**
Tracks amount of mech clusters defeated by the player.

**Fields**  
`count` the amount of mech clusters defeated.

## MentalBreakTracker
**Description**
Tracks mental breaks being triggered in a colonist.

**Fields**  
* `def` the MentalBreakDef being triggered by a pawn.   
* `count` the number of times a Mental Break must occur in order for this achievement to unlock.  
* `consecutive` the number of pawns that need to be under this Mental Break in order for this achievement to unlock.  

**Additional Notes**  
If no `def` is included, it will count all Mental Breaks.  
`count` and `consecutive` are not mutually exclusive. You can have a card like: "Have 3 pawns HidingInRoom 5 times total."   

## ModAmountTracker
**Description**
Tracks number of mods active on the modlist.

**Fields**  
`amountOfMods` the amount of mods that will unlock the achievement.

**Additional Notes**  
This tracker doesn't hook to any base game method, so it just runs once when loading a save or making a new game.

## MoodTracker
**Description**
Tracks the average colony mood.

**Fields**  
* `mood` the MoodRating being compared.  Options: Below, Equal, Above.  
* `average` the average of the colony being tracked.  

**Additional Notes**  
Use `mood` to determine whether you want to track having _less than, equal to, or greater than_ the `average`.   
`mood` is not optional and must be included in order for this Tracker to work properly.  

## NociosphereTracker
**Anomaly DLC**

**Description**
Tracks activations of a Nociosphere.

**Fields**  
`nociosphereActivations` the number of times a Nociosphere needs to be activated to trigger the achievement. This will count both player activations and accidental ones.  

## PlantTracker
**Description**
Tracks amount of plants harvested by colonists.

**Fields**  
* `def` the ThingDef of the plant to check.
* `count` the amount of plants to harvest.  

## PrisonerJoinedTracker
**Description**
Tracks amount of prisoners on the colony.

**Fields**  
`numberOfPrisoners` the amount of prisoners that will trigger the achievement.  

## QuestTracker
**Description**
Tracks quests completion and their outcome.

**Fields**  
* `def` the QuestScriptDef being tracked.  
* `outcome` the Quest outcome required in order for this to be counted. Options: Unknown, Success, Fail, InvalidPreAcceptance.  
* `count` the number of times the quest will need to occur in order for this achievement to unlock.  

**Additional Notes**  
If `def` is null, any QuestScriptDef will be counted.  
`outcome` is not optional and must be included. It must also match directly to the quest's outcome in order to be counted.  

## RaceDefTracker and KindDefTracker
**Description**
Tracks amount of pawns in the colony.

**Fields**  
* `raceDefs` the ThingDefs (race of the Pawn) being tracked. (Exclusive to RaceDefTracker)
* `kindDefs` the PawnKindDefs being tracked.  (Exclusive to KindDefTracker)
* `requireAll` (true / false) whether all PawnKindDefs in `kindDefs` are required or if only one in the Dictionary must be satisfied for this achievement to be unlocked.  

**Additional Notes**  
`raceDefs` is not optional and must be included if using RaceDefTracker. `raceDefs` is a Dictionary and has 2 entries.
`kindDefs` is not optional and must be included if using KindDeftracker. `kindDefs` is a Dictionary and has 2 entries.
`countTemporary` is true by default. Temporary pawns, such as royal permit labourers will count.

These trackers are similar in nature and just track a Pawn joining the colony in 2 different ways. Some pawns have multiple PawnKinds
and thus it is easier to track the race (like humans).

Dictionary example for `kindDefs`, same logic applies to `raceDefs`.
```xml
<kindDefs>
    <li>
        <key>Pig</key>
        <value>5</value>
    </li>
    <li>
        <key>Goose</key>
        <value>5</value>
    </lie>
</kindDefs>
```
If `requireAll` is set to true, all PawnKindDefs specified must reach their count in order for this achievement to be unlocked. 
>"Have 5 Pigs and 5 Geese"  

If `requireAll` is set to false, any PawnKindDef reaching their count will unlock this achievement.   
>"Have 5 Pigs or 5 Geese."  

## RecordEventTracker
**Description**
Tracks records made by the game. These are the ones that appear on the History -> Statistics screen.

**Fields**  
* `def` the RecordDef being tracked.  
* `count` the count the RecordDef value must be equal or greater than.  
* `total` (true / false) counts RecordDef values across the entire colony and not just a single pawn.  

**Additional Notes**  
`def` is not optional and must be included.  
This tracker is for tracking RecordDefs that are event based. These are records that increment and count the number of times something has happened.

## RecordTimeTracker  
**Description**
Tracks records made by the game. These are the ones that appear on the History -> Statistics screen.

**Fields**  
* `def` the RecordDef being tracked.  
* `count` the count the RecordDef value must be equal or greater than.  
* `total` (true / false) counts RecordDef values across the entire colony and not just a single pawn.  

**Additional Notes**  
`def` is not optional and must be included.  
This tracker is for tracking RecordDefs that are time based. These are records that increment over the duration of the game such as time spent playing on your colony or the amount of time a pawn has spent in bed.  

## ResearchTracker  
**Description**
Tracks research projects.

**Fields**  
* `def` the ResearchProjectDef being tracked upon the finishing of a project.  
* `tech` the TechLevel of all projects that must be finished in order for this achievement to unlock.  
* `coreModsOnly` (true / false) whether ResearchProjectDefs being checked for total TechLevel unlocked need to be Vanilla or require ResearchProjectDefs from mods.  

**Additional Notes**  
If `def` is not included, any ResearchProjectDef will count.  
If `tech` is included, it will only unlock when all ResearchProjectDefs of that TechLevel have been unlocked.  
If `coreModsOnly` is set to true, it will only care if **Vanilla** (base game and Royalty DLC) ResearchProjectDefs are completely unlocked. This only applies to complete TechLevel unlocking.  

I do not recommend including both `def` and `tech` as the achievement can become unobtainable if a player unlocks all ResearchProjectDefs of that TechLevel but didn't unlock the ResearchProjectDef specified by `def` last. You should only use one or the other.  

## RoyalTitleTracker
**Royalty DLC**

**Description**
Tracks amount of royal titles among colonists.

**Fields**  
* `title` the RoyalTitleDef being tracked.  
* `count` the amount of colonists of this title **OR ABOVE** that will be tracked.  
* `countTemporary` is false by default. If set to true, it will also count temporary pawns such as royal permit labourers.

**Additional Notes**  
Note the "or above". A Knight will count for an achievement saying "Get 1 Acolyte"

## SettlementDefeatTracker
**Description**
Tracks a settlement being defeated by the player.

**Fields**  
* `def` the FactionDef the Settlement being destroyed needs to be in order to be counted.  
* `count` the total number of settlements defeated in order for this achievement to be unlocked.  

**Additional Notes**  
If `def` is not included it will count any settlement being destroyed.  

## SkillTracker
**Description**
Tracks skills of the colonists.

**Fields**  
* `def` the SkillDef being tracked.  
* `level` the level the SkillDef needs to be in order to be counted.  
* `count` the number of times the SkillDef needs to reach `level` in order for this achievement to be unlocked. (Defaults to 1)  

**Additional Notes**  
If `def` is not included any SkillDef will count.  

## SlaveJoinedTracker
**Description**
Tracks amount of slaves on the colony.

**Fields**  
`numberOfSlaves` the amount of slaves that will trigger the achievement.  

## TimeTracker
**Description**
Tracks game time passed.

**Fields**  
* `ticksPassed` the number of ticks that need to pass in order for this achievement to be unlocked.  
* `gameTime` (true / false) whether to count ticks while the game is paused (gameTime = false) or only count ticks while playing and game state is unpaused (gameTime = true).  

**Additional Notes**  
`gameTime` defaults to true.  
This tracker is solely for tracking time played. How you want to track that time is up to you.  

## TraderTracker  
**Description**
Tracks trades being completed.

**Fields**  
* `def` the ThingDef needed to be traded in order to count.  
* `count` the amount of ThingDefs needed to be traded in order for this achievement to unlock.  
* `worth` the total networth of the items being traded during this transation for this achievement to unlock.  
* `singleTransaction` (true / false) require `count` and `worth` to be satisfied in a single transaction.  

**Additional Notes**  
If no `def` is included, everything traded will count.  
`count` default is 1.  
`worth` is optional.  

## WealthTracker
**Description**
Tracks colony wealth.

**Fields**  
`count` total wealth accumulated by the Colony in order for this achievement to unlock.  

**Additional Notes**  
This tracker counts wealth across the entire colony, meaning it will unlock if one Map of the player satisfies the condition.  

## XenotypeDefTracker
**Biotech DLC**

**Description**
Tracks amount of colonists belonging to a particular xenotype.

**Fields**  
* `xenotypeDefs` a Dictionary of XenotypeDef and int specifying the xenotypes that will be counted and their amounts.
* `countTemporary` is false by default. If set to true, it will also count temporary pawns such as royal permit labourers.

Dictionary example for `xenotypeDefs`:
```xml
<xenotypeDefs>
    <li>
        <key>Sanguophage</key>
        <value>2</value>
    </li>
    <li>
        <key>Highmate</key>
        <value>2</value>
    </lie>
</xenotypeDefs>
```