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
INSERT INTO creature_template (entry,modelid1,name,femaleName,subname,IconName,gossip_menu_id,minlevel,maxlevel,exp,faction) VALUES (200001,33,'Luchador','','De campeonato','',0,10,15,0,14);
```
#### Nota:
Para consultar la entrada creada puedes ejecutar el siguiente comando:
```SQL
SELECT * FROM creature_template WHERE entry = 200001;
```