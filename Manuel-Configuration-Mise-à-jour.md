# Introduction

Le logiciel est régulièrement adapté et étendu. Un mécanisme de mise à jour est prévu pour installer les corrections et améliorations les plus récentes sur votre appareil. Vous pouvez obtenir des mises à jour via Internet ou une carte SD. Pour la mise à jour sur Internet, vous avez besoin d’une carte SD afin de mettre en mémoire tampon les téléchargements. La carte SD doit disposer d'au moins 20 Mo de mémoire libre.

> Voir aussi [Réseau](Manuel-Configuration-Réseau) et [Connexion au réseau](Manuel-Connexion-au-réseau)

> Voir aussi [Cartes SD](ANNEXE-Cartes-SD) dans l’annexe relative à la nature de la carte mémoire et à la préparation.

> **Nous vous recommandons vivement de toujours installer les dernières mises à jour.** 

> Selon le volume, la mise à jour peut prendre entre quelques minutes et une demi-heure. Les mises à jour qui durent plusieurs minutes sont accompagnées de l'indication [Versions](Versions).

> La mise à jour reconnaît la version qu'elle peut mettre à jour sur la base de la version actuelle. Si vous n'avez pas effectué de mise à jour depuis longtemps, il se peut que plusieurs mises à jour soient en attente. Dans ce cas, vous devez répéter le processus de mise à jour. Sous [Versions](Versions) vous trouverez toutes les mises à jour répertoriées.

## Comment s'informer d'une nouvelle mise à jour ?
* Vous pouvez le vérifier vous-même via _**Korrostop**_. 
* Un autocollant lors du remplacement d‘un **E.KO IONISER** indique les nouvelles versions.
* Sur le site Web d' [**easymetal**](https://www.easymetal.com/fr.html) et sur [GitHub](https://github.com/easymetal/Korrostop4.0-FR/) sous [Versions](Versions).
* Bien entendu, votre revendeur sera informé des nouvelles mises à jour.

## Comment fonctionne une mise à jour

Deux possibilités :

### via Internet
* Insérer une carte SD comme mémoire tampon
* Établir une connexion réseau (Internet ou réseau local - via votre informatique interne) 
  * Configurer STA/LAN pour accéder au serveur de mise à jour
* Télécharger ensuite les données sur la carte SD, puis installer 
* Installation
* Les données sont automatiquement supprimées de la carte SD après la mise à jour.  
* Le système redémarre 2 fois

### via la carte SD sans internet

* Préparer la carte SD 
  * Partitionner/formater la carte SD
  * Télécharger la mise à jour sur Internet, la dézipper et la copier sur la carte SD
* L'appareil de mesure ne doit pas être connecté à d'autres appareils via USB pendant le processus de mise à jour.
* Installation
* Les données sont automatiquement supprimées de la carte SD après la mise à jour. 
* Le système redémarre 2 fois

# Guide utilisateur

## Situation initiale

![Image](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/page%2010%20-%20github.png)
* 1 - Écran précédent
* 2 - Configuration d’un serveur de mise à jour spécifique à l’entreprise et d’un chemin d'accès WEB. (uniquement après coordination et mise à disposition de votre informatique interne)
* 3 - Sauvegarde des paramètres ci-dessus
* 4 - Information sur la version actuelle installée
* 5 - Démarrer la recherche de mises à jour sur la carte SD et Internet.

## Recherche et téléchargement des mises à jour

Après avoir sélectionné `5 - Démarrer la recherche de mises à jour sur la carte SD et Internet `, il s'affiche ce qui suit :

![Image](https://github.com/easymetal/Korrostop4.0-FR/blob/master/Images/pgUpdate1_small.jpg)
* 1 - Écran précédent
* 2 - Aucune mise à jour sur la carte SD
* 3 - Téléchargement de la version SYS202002 disponible sur Internet
* 4 - Démarrer le téléchargement

Après ` 4 - Démarrer le téléchargement `, il s'affiche ce qui suit : Veuillez patienter jusqu'à la fin du téléchargement.

![Image](https://github.com/easymetal/Korrostop4.0-FR/blob/master/Images/pgUpdateA_small.jpg)

##Téléchargement des données terminé

Le système est maintenant prêt à être installé :

![Image](https://github.com/easymetal/Korrostop4.0-FR/blob/master/Images/pgUpdate2_small.jpg)
* 1 - la mise à jour sur la carte SD est SYS202005
* 2 - la mise à jour sur internet est SYS202005
* 3 - Démarrer l'installation

Après ` 3 - Démarrer l'installation `, l'image suivante apparaît (similaire à l'écran de démarrage, mais avec des informations différentes) :

![Image](https://github.com/easymetal/Korrostop4.0-FR/blob/master/Images/pgUpdate3_small.jpg)

Ensuite, l’écran de démarrage habituel suit.
### L'installation est maintenant terminée !

## Exemple d'un problème survenu

Et voici à quoi ressemble un écran lorsqu’il n’y a ni mise à jour sur la carte SD, ni connexion Internet :

![Image](https://github.com/easymetal/Korrostop4.0-FR/blob/master/Images/pgUpdate_small.jpg)
* 1 - Information sur l'absence de mise à jour de la carte SD
* 2 - Information indiquant qu'aucun serveur de mise à jour n'est disponible
* 3 - Autres informations

Divers problèmes s’affichent ainsi.