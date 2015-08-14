#### Mémo

- Rollback

Requires the “rollback” privilege.

/rollback_check [range] [seconds] - Check who has last touched a node or near it, max. [seconds] ago (default [range]=0, default [seconds]=86400, which equals 24 hours in real time).

/rollback <player name> [seconds] - Revert actions of a player; default for [seconds] is 60

/rollback <actor name> [seconds]: - Revert actions of an actor (not a player); default for [seconds] is 60

> 1 heure = 3600 secondes
> 1 jour = 86400 secondes
> 1 semaine = 604800 secondes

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
- Mettre en place sauvegarde en RSYNC (compressé, en différentiel et avec une synchro une fois toutes les 72h) de tout depuis le répertoire /home/quentinbd/* de la VM de Minetest