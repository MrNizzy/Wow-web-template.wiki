# [[SQL] PNJ Luchador](https://forum.warsages.com/t/sql-pnj-luchador/189)
## Por [Taurinator](https://forum.warsages.com/u/Taurinator) y solucionado por [MrNizzy](https://github.com/MrNizzy)

* Tipo: Crear SQL.
* Nivel: Medio.
* Tablas usadas: [creature_template](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/1200128167/creature+template+3.3.5a), [smart_scripts](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/2130108/smart+scripts), [conditions](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/2130002/conditions)
* Servidor local de pruebas necesario: No, pero recomendable.

Queremos crear un PNJ llamado «Luchador», con aspecto de ogro y perteneciente a la facción «Monstruo». Este PNJ, en combate, debe lanzar un hechizo cada 5 segundos. La particularidad es que lanza [Bola de Fuego](http://es.wowhead.com/spell=133) si el objetivo pertenece a la Alianza y [Descarga de Escarcha](http://es.wowhead.com/spell=116) si el objetivo es de la Horda.

El resto de parámetros que no se indican aquí los dejamos a vuestra elección.

## Solución
> Advertencia. Este solución aún no está finalizada y tiene errores, procure no realizarlo.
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

# [[SQL] Bartolo el borracho](https://forum.warsages.com/t/sql-bartolo-el-borracho/188)
## Por [Taurinator](https://forum.warsages.com/u/Taurinator) y solucionado por [MrNizzy](https://github.com/MrNizzy)

* Tipo: Crear SQL.
* Nivel: Medio.
* Tablas usadas: [creature_template](https://wiki.warsages.com/index.php/Creature_template), [smart_scripts](https://wiki.warsages.com/index.php/Smart_scripts), [creature_addon](https://wiki.warsages.com/index.php/Creature_addon), [creature_text](https://wiki.warsages.com/index.php/Creature_text)
* Servidor local de pruebas necesario: Sí.

Queremos crear un PNJ con el nombre de «Bartolo el borracho», hacer que sostenga una jarra de cerveza en la mano y que esté realizando una emoción permanente de aturdido.

### 1. Creación del [creature_template](https://wiki.warsages.com/index.php/Creature_template)

Crear la criatura.

```SQL
DELETE FROM creature_template WHERE entry = 90000;

INSERT INTO creature_template (entry, modelid1, NAME, femaleName, subname, minlevel, maxlevel, faction) 
VALUES (90000, 74, 'Bartolo', '', 'El borracho', 87, 87, 35);

SELECT * FROM creature_template WHERE entry = 90000;
```

### 2. Creación del [creature_text](https://wiki.warsages.com/index.php/Creature_text)
Para crear la frase/diálogo lo hacemos de la siguiente manera.

```SQL
DELETE FROM creature_text WHERE entry = 90000;

INSERT INTO creature_text (entry, groupid, id, TEXT,TYPE, LANGUAGE, probability, duration, TextRange, COMMENT)
VALUES (90000, 0, 0, 'Tengo que dejar la bebida.', 12, 0, 100, 0, 0, 'Bartolo - El borracho');

SELECT * FROM creature_text WHERE entry = 90000;
```

### 3. Creación del [smart_scripts](https://wiki.warsages.com/index.php/Smart_scripts)

* Primero actualizamos el [creature_template](https://wiki.warsages.com/index.php/Creature_template) para que pueda usar la IA:
```SQL
UPDATE creature_template SET AIName = 'SmartAI' WHERE entry = 90000;
```

* Ahora si procedemos a crear la IA:
```SQL
DELETE FROM smart_scripts WHERE entryorguid = 90000;

INSERT INTO smart_scripts (entryorguid, source_type, id, link, event_type, event_phase_mask, event_chance, event_param1, event_param2, event_param3, event_param4, action_type, action_param1, action_param2, target_type, comment)
VALUES (90000, 0, 0, 0, 1, 0, 100, 0, 0, 30000, 40000, 1, 0, 0, 1, 'Bartolo - Fuera de combate - Hablando');

SELECT * FROM smart_scripts WHERE entryorguid = 90000;
```

### 4. Creación de [creature_addon](https://wiki.warsages.com/index.php/Creature_addon)

Para este paso es necesario entrar al juego e invocar el PNJ, seleccionarlo y luego usar el comando `.npc info` necesitaremos su GUID.
Para este ejercicio el resultado del GUID fue: 
> 362569 
#### Nota: Cada PNJ invocado tiene una GUID diferente no trate de usar este, ya que puede ser diferente.
Ahora con el GUID obtenido procedemos a crear el estado del PNJ que en este caso es estar aturdido.

```SQL
DELETE FROM creature_addon WHERE guid = 362569;

INSERT INTO creature_addon (guid, emote) 
VALUES (362569, 64);

SELECT * FROM creature WHERE guid = 362569;
```

### 5. Creación del [creature_equip_template](https://wiki.warsages.com/index.php/Creature_equip_template)

Ahora procederemos a ponerle una Jarra de Cerveza a nuestro amigo Bartolo.

```SQL
DELETE FROM creature_equip_template WHERE entry = 90000;

INSERT INTO creature_equip_template (entry, id, itemEntry1, itemEntry2, itemEntry3, VerifiedBuild)
VALUES (90000, 1, 32912, 0, 0, 0);

SELECT * FROM creature_equip_template WHERE entry = 90000;
```

### Resultado

![Larry](https://i.ibb.co/PxR1xrq/Wo-WScrn-Shot-032921-230246.jpg)