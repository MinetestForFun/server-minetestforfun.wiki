# Minetest to do list (MFF)

Bienvenue sur le Wiki du dépôt du serveur __MinetestForFun__

### Naviguer dans les sections suivantes
##### - MAJ et Création mods
##### - MAJ du site
##### - Nouveaux serveurs ?
##### - Surveillance de mods et subgame
##### - Idées d'Events
##### - Worldmap
##### - Monitoring (web)
##### - Divers

--------------------------------------------------------------------------------------------------------------

#### Worldmap
- MTSatellite (https://bitbucket.org/s_l_teichmann/mtsatellite/overview )

Terminé : http://minetestforfun-worldmap.qbuissondebon.info (disponible depuis l’onglet Worldmap du site minetestforfun.qbuissondebon.info)

https://forum.minetest.net/viewtopic.php?f=14&t=10278&p=161822#p161822 / https://bitbucket.org/s_l_teichmann/mtsatellite/issue/1/issue-about-the-compilation


#### Monitoring (web)
- Zabbix => Grafana (http://grafana.org/ ) avec le plugin https://github.com/alexanderzobnin/grafana-zabbix

Voir avec ayntest ?

http://grafana.ayntest.net/#/dashboard/file/minetest.json

https://forum.minetest.net/viewtopic.php?f=10&t=11012&hilit=monitor

- Rollback
Requires the “rollback” privilege.

/rollback_check [range] [seconds] - Check who has last touched a node or near it, max. [seconds] ago (default [range]=0, default [seconds]=86400, which equals 24 hours in real time).

/rollback <player name> [seconds] - Revert actions of a player; default for [seconds] is 60

/rollback <actor name> [seconds]: - Revert actions of an actor (not a player); default for [seconds] is 60

> 1 heure = 3600 secondes
> 1 jour = 86400 secondes
> 1 semaine = 604800 secondes

#### Divers

- Commande pour encoder news.txt (ou autres) en UTF-8
iconv -f iso-8859-14 -t utf-8 news.txt > news2.txt 
- Adresse de l’IRC : #minetestforfun @ irc.inchra.net (irc://irc.inchra.net/#minetestforfun)
Wiki de l'IRC: http://wiki.minetest.net/Mods/IRC
- Commande pour régénérer une zone de la map (peut faire lagguer) :
/deleteblocks (40 -20040 -685) (290 -19950 -496)
- Commande pour ce connecter au MFF-Bot et pouvoir utiliser les “irc_commands” :
/msg MFF-Bot login Darcidride i*******
- Commandes pour Areas : https://github.com/ShadowNinja/areas
- Commande pour générer un labyrinthe de largeur x, longueur y, avec z étages, composé d'un sol en node a, de murs en node b, et d'un plafond en node c :
/maze x y z a b c (si a, b, ou c n'est pas spécifié, il est remplacé par "default:cobble")
- Commande pour enlever les zones d’ombres bug totalement noire :
/mapfix <rayon> (limité à 50 pour utilisateur et infini pour l’administrateur)
- Redémarrage du serveur toutes les 24h entre 4h30 et 5h
- 1 Gold Coin = 10 Silver Coins = 100 Copper Coins
    A faire :

- Mettre en place sauvegarde en RSYNC (compressé, en différentiel et avec une synchro une fois toutes les 72h) de tout depuis le répertoire /home/quentinbd/* de la VM de Minetest

(Toutes les autres bonnes idées sur les pages actuelles / nouvelles pages sont les bienvenues, nous pouvons en discuter)