For SQL fixes:
- search for existing issues, if a bug report exist for the issue you are trying to fix and it's opened post there.
- don't modify WDB fields without supply one sniff of those fields (censure guids, character names, anything blizzard can use to identify source)
- don't use pull requests for sql only fixes, unless it's to fix one existing unable to apply file.
- start fix by -- in case some previous sql misses proper ending.
- don't hardcode guids.

In 3.3.5 creature guid range is between 1 and 250000, gameobject guid range is between 1 and 200000
```sql
-- Wrong:
DELETE FROM `creature` WHERE `guid` = 50000000 AND `id` = 19307;
INSERT INTO `creature` (`guid`, `id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `currentwaypoint`, `curhealth`, `curmana`, `MovementType`, `npcflag`, `unit_flags`, `dynamicflags`, `ScriptName`, `VerifiedBuild`) VALUES
(50000000,19307,557,0,0,3,1,0,0,-372.748,-147.504,-0.979576,1.17386,7200,5,0,30004,0,1,0,0,0,'',0);

-- Correct:
DELETE FROM `creature` WHERE `guid` = 91235 AND `id` = 19307;
INSERT INTO `creature` (`guid`, `id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `currentwaypoint`, `curhealth`, `curmana`, `MovementType`, `npcflag`, `unit_flags`, `dynamicflags`, `ScriptName`, `VerifiedBuild`) VALUES
(91235,19307,557,0,0,3,1,0,0,-372.748,-147.504,-0.979576,1.17386,7200,5,0,30004,0,1,0,0,0,'',0);
```

- don't DELETE + INSERT to update only few fields of one row.

```sql
-- Wrong:
DELETE FROM `gameobject_loot_template` WHERE `Entry` = 28682 AND `Item` = 35723 AND `Reference` = 0;
INSERT INTO `gameobject_loot_template` (`Entry`, `Item`, `Reference`, `Chance`, `QuestRequired`, `LootMode`, `GroupId`, `MinCount`, `MaxCount`, `Comment`) VALUES
(28682,35723,0,100,0,1,0,1,1,NULL);

-- Correct:
UPDATE `gameobject_loot_template` SET `Chance` = 100 WHERE `Entry` = 28682 AND `Item` = 35723 AND `Reference` = 0;
```

- don't use database names.

```sql
-- Wrong:
UPDATE `world`.`creature`

-- Correct:
UPDATE `creature`
```

- don't put ' around numbers.

```sql
-- Wrong:
DELETE FROM `creature` WHERE `guid` = '91235' AND `id` = '19307';
INSERT INTO `creature` (`guid`, `id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `currentwaypoint`, `curhealth`, `curmana`, `MovementType`, `npcflag`, `unit_flags`, `dynamicflags`, `ScriptName`, `VerifiedBuild`) VALUES
('91235','19307','557','0','0','3','1','0','0','-372.748','-147.504','-0.979576','1.17386','7200','5','0','30004','0','1','0','0','0','','0');

-- Correct:
DELETE FROM `creature` WHERE `guid` = 91235 AND `id` = 19307;
INSERT INTO `creature` (`guid`, `id`, `map`, `zoneId`, `areaId`, `spawnMask`, `phaseMask`, `modelid`, `equipment_id`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecs`, `wander_distance`, `currentwaypoint`, `curhealth`, `curmana`, `MovementType`, `npcflag`, `unit_flags`, `dynamicflags`, `ScriptName`, `VerifiedBuild`) VALUES
(91235,19307,557,0,0,3,1,0,0,-372.748,-147.504,-0.979576,1.17386,7200,5,0,30004,0,1,0,0,0,'',0);
```

- don't put ( ) if they aren't needed.

```sql
-- Wrong:
DELETE FROM `smart_scripts` WHERE (`entryorguid` = 23094 AND `source_type` = 0);

-- Correct:
DELETE FROM `smart_scripts` WHERE `entryorguid` = 23094 AND `source_type` = 0;
```

- use only 1 DELETE + INSERT when we add multiple items to one table, unless you are scripting multiple creatures.

```sql
-- Wrong:
DELETE FROM `creature_questender` WHERE `id` = 28012 AND `quest` IN (13126, 13127);
INSERT INTO `creature_questender` (`id`, `quest`) VALUES (28012,13126);
INSERT INTO `creature_questender` (`id`, `quest`) VALUES (28012,13127);

-- Correct:
DELETE FROM `creature_questender` WHERE `id` = 28012 AND `quest` IN (13126, 13127);
INSERT INTO `creature_questender` (`id`, `quest`) VALUES
(28012,13126),
(28012,13127);
```

- always include columns in every INSERT INTO statement

```sql
-- Wrong:
INSERT INTO `gameobject_loot_template` VALUES (28682,35723,0,100,0,1,0,1,1,NULL);

-- Correct:
INSERT INTO `gameobject_loot_template` (`Entry`, `Item`, `Reference`, `Chance`, `QuestRequired`, `LootMode`, `GroupId`, `MinCount`, `MaxCount`, `Comment`) VALUES
(28682,35723,0,100,0,1,0,1,1,NULL);
```

- DELETE by guid AND entry to be sure we don't delete existing spawns.

```sql
-- Wrong:
DELETE FROM `creature` WHERE `guid` = 91235;
DELETE FROM `gameobject` WHERE `guid` = 54235;

-- Correct:
DELETE FROM `creature` WHERE `guid` = 91235 AND `id` = 19307;
DELETE FROM `gameobject` WHERE `guid` = 54235 AND `id` = 181401;
```

Find an example of a proper SQL Fix filled issue at \<to be filled\>