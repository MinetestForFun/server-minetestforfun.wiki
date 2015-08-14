#Minetest to do list (MFF)

##MAJ et/ou Création mods
##MAJ du site
(Toutes les autres bonnes idées sur les pages actuelles / nouvelles pages sont les bienvenues, on peut en discuter)
*---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

    Nouveaux serveurs

    Minetest Arena, arene et FFA ont ce bastonne à volonté !

    skyblock server (deja pret, comem hg, plus grand chose a faire, certain serveur sont ouvert avec ce subgame)

    Minetest Defense, un style à la HG mais les joueurs sont ensembles et doivent construire une forteresse pour résister le plus longtemps aux monstrs qui arrive (comme le subgame)


    Surveiller les mods suivants

    https://forum.minetest.net/viewtopic.php?f=11&t=6099&start=50#p171161 => torchs style Minetest génial, et peut etre améliorer l'abm en cours par ce que propose jp ?

    Player animation => https://forum.minetest.net/viewtopic.php?f=5&t=10324&view=unread#unread

    FeedList RSSOwl : http://zerobin.qbuissondebon.info/?4928f73eab314517#Jh05xJVNm1Kns6/JJRstqJlsyTaiSlGyOQLC1q1DcYw= (Un système de surveillance par flux RSS a été mis en place sur mon aggrégateur de flux j’enverrai la liste)


    Surveiller les subgame/server suivants

    Carbone (https://gitorious.org/calinou/carbone/activities ) (dernière MAJ 03/03/15)

    BFD (https://github.com/Jordach/big_freaking_dig ) (dernière MAJ 03/03/15)

    Mineclone de Davedevils


    Event (idées)

    x vs x au château communautaire (japp)

    nouvel event 1vs1 ou 2vs2 à l'arène

    nouvel event mobs vs 1/2 joueur à l'arène

    un temple type "Aztèque" rempli de pièges (Mesecons)

    mettre des trampolines et des pic au plafond, et on dois choisir un trampoline pour passer au niveau suivant, donc soit on passe par le trou du plafonc sois on se prend des pic (crabman)mettre des trampolines et des pic au plafond, et on dois choisir un trampoline pour passer au niveau suivant, donc soit on passe par le trou du plafonc sois on se prend des pic (crabm

    Cavern Run (Une course basé sur le type de jeu runner), une course linéaire dans une caverne avec des pièges à esquiver sans arreter de courrir (si vous connaissez ce genre de jeu, vous devriez comprendre l'idée http://4.bp.blogspot.com/-y7-GC_vbOt0/T3G_Q04EcOI/AAAAAAAAAmQ/qckSL2hwYdA/s1600/obstacles.png )

    course de bateaux (obani)

    Course de luge avec l'objet du mod snow nommé sled sur de la neige (évident ^^) (JAPP) => la sled/luge ne fonctionne pas => demande de check faite sur le forum pour le modder

    chasse au trésor avec le mod compassgps

    course en ligne droite avec piège, à la fin il y a plusieurs coffres, dans un coffre il ce trouve un épée, il ne doit rester plus qu'un joueur ! => Obani


    Worldmap

    MTSatellite (https://bitbucket.org/s_l_teichmann/mtsatellite/overview )

    Terminé : http://minetestforfun-worldmap.qbuissondebon.info (disponible depuis l’onglet Worldmap du site minetestforfun.qbuissondebon.info)

    https://forum.minetest.net/viewtopic.php?f=14&t=10278&p=161822#p161822 / https://bitbucket.org/s_l_teichmann/mtsatellite/issue/1/issue-about-the-compilation


    Monitoring (web)

    A faire :

    Zabbix => Grafana (http://grafana.org/ ) avec le plugin https://github.com/alexanderzobnin/grafana-zabbix

    Voir avec ayntest ?

    http://grafana.ayntest.net/#/dashboard/file/minetest.json

    https://forum.minetest.net/viewtopic.php?f=10&t=11012&hilit=monitor


    Rollback

    Requires the “rollback” privilege.

    /rollback_check [range] [seconds] - Check who has last touched a node or near it, max. [seconds] ago (default [range]=0, default [seconds]=86400, which equals 24 hours in real time).

    /rollback <player name> [seconds] - Revert actions of a player; default for [seconds] is 60

    /rollback <actor name> [seconds]: - Revert actions of an actor (not a player); default for [seconds] is 60

    1 heure = 3600 secondes

    1 jour = 86400 secondes

    1 semaine = 604800 secondes


    Divers

    Commande pour encoder news.txt (ou autres) en UTF-8

    iconv -f iso-8859-14 -t utf-8 news.txt > news2.txt 

    Adresse de l’IRC : #minetestforfun @ irc.inchra.net (irc://irc.inchra.net/#minetestforfun)

    Wiki : http://wiki.minetest.net/Mods/IRC

    Commande pour régénérer une zone de la map (peut faire lagguer) :

     /deleteblocks (40 -20040 -685) (290 -19950 -496)

    Commande pour ce connecter au MFF-Bot et pouvoir utiliser les “irc_commands” :

    /msg MFF-Bot login Darcidride i*******

    Commandes pour Areas : https://github.com/ShadowNinja/areas

    Commande pour générer un labyrinthe de largeur x, longueur y, avec z étages, composé d'un sol en node a, de murs en node b, et d'un plafond en node c :

    /maze x y z a b c (si a, b, ou c n'est pas spécifié, il est remplacé par "default:cobble")

    Commande pour enlever les zones d’ombres bug totalement noire :

    /mapfix <rayon> (limité à 50 pour utilisateur et infini pour l’administrateur)

    Redémarrage du serveur une fois tous les : lundis ---72h---> jeudis ---48h---> samedis ---48h---> lundis

    1 Gold Coin = 100 Silver Coins = 10 000 Copper Coins

    A faire :

    Mettre en place sauvegarde en RSYNC (compressé, en différentiel et avec une synchro une fois toutes les 72h) de tout depuis le répertoire /home/quentinbd/* de la VM de Minetest







