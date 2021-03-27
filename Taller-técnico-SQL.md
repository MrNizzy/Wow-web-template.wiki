# [[SQL] PNJ Luchador](https://forum.warsages.com/t/sql-pnj-luchador/189)
## Por [Taurinator](https://forum.warsages.com/u/Taurinator) y solucionado por [MrNizzy](https://github.com/MrNizzy)

* Tipo: Crear SQL.
* Nivel: Medio.
* Tablas usadas: [creature_template](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/1200128167/creature+template+3.3.5a), [smart_scripts](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/2130108/smart+scripts), [conditions](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/2130002/conditions)
* Servidor local de pruebas necesario: No, pero recomendable.

Queremos crear un PNJ llamado «Luchador», con aspecto de ogro y perteneciente a la facción «Monstruo». Este PNJ, en combate, debe lanzar un hechizo cada 5 segundos. La particularidad es que lanza [Bola de Fuego](http://es.wowhead.com/spell=133) si el objetivo pertenece a la Alianza y [Descarga de Escarcha](http://es.wowhead.com/spell=116) si el objetivo es de la Horda.

El resto de parámetros que no se indican aquí los dejamos a vuestra elección.

## Solución
1. Creación del personaje en la tabla [creature_template](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/1200128167/creature+template+3.3.5a).
   * [IDs de las criaturas](https://wowpedia.fandom.com/wiki/CreatureDisplayID)
   * [IDs de las facciones](https://wiki.warsages.com/index.php/Faction.dbc)
```SQL
DELETE FROM creature_template WHERE entry = 200001;
INSERT INTO creature_template (`entry`,`modelid1`,`name`,`femaleName`,`subname`,`IconName`,`gossip_menu_id`,`minlevel`,`maxlevel`,`exp`,`faction`) VALUES (200001,33,'Luchador','','De campeonato','',0,10,15,0,14);
```
#### Nota:
Para consultar la entrada creada puedes ejecutar el siguiente comando:
```SQL
SELECT * FROM creature_template WHERE entry = 200001;
```
2. Creación de la entrada en [smart_scripts](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/2130108/smart+scripts) para la criatura creada.

```SQL
UPDATE `creature_template` SET `AIName`='SmartAI' WHERE `entry`=200001;
DELETE FROM `smart_scripts` WHERE `entryorguid` =200001 AND `source_type`=0;
INSERT INTO `smart_scripts` (`entryorguid`,`source_type`,`id`,`link`,`event_type`,`event_phase_mask`,`event_chance`,`event_flags`,`event_param1`,`event_param2`,`event_param3`,`event_param4`,`action_type`,`action_param1`,`action_param2`,`action_param3`,`action_param4`,`action_param5`,`action_param6`,`target_type`,`target_param1`,`target_param2`,`target_param3`,`target_x`,`target_y`,`target_z`,`target_o`,`comment`) VALUES
(200001,0,0,0,0,0,100,0,5000,5000,5000,5000,11,133,0,0,0,0,0,2,0,0,0,0,0,0,0,'Taller tecnico - Luchador Ogro - En combate - Lanzar hechizo 133');
```
#### Nota:
Para consultar la entrada creada puedes ejecutar el siguiente comando:
```SQL
SELECT * FROM smart_scripts WHERE entryorguid = 200001;
```

## Testeando Conditions

```SQL
DELETE FROM conditions WHERE SourceEntry = 200001 AND ConditionValue1 = 67;
INSERT INTO `conditions` (SourceTypeOrReferenceId,SourceGroup,SourceEntry,SourceId,ConditionTypeOrReference,ConditionTarget,ConditionValue1,ConditionValue2,ConditionValue3) 
VALUES (22,1,200001,0,6,1,67,0,0);
SELECT * FROM conditions WHERE SourceEntry = 200001 AND ConditionValue1 = 67;
```