Vous trouverez ici des informations sur la configuration des paramètres, mais aucune information sur la structure de base du réseau. Vous trouverez ces informations sous [Connexion au réseau](Manuel-Connexion-au-réseau), [Webserver](Manuel-Webserver) st [Restserver](Manuel-Restserver).

La connexion au réseau offre les avantages suivants :
* Gestion des appareils et des données de mesure via le réseau de l'entreprise ou Internet. Tableaux de bord, automatisation des processus ou intégration dans votre solution d'entreprise, etc.
* Synchronisation automatique et de haute précision de l'heure et de la date
* Installer les mises à jour directement à partir d'Internet

> Veuillez noter que les configurations de réseau ne peuvent être effectuées qu'en accord avec votre administrateur informatique ou de réseau.

![Image](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/page%2012%20-%20github.png)
* 1 - Écran précédent
* 2 - (Dés)activation du réseau câblé (LAN)
* 3 - Détail configuration LAN
* 4 - (Dés)activation de la connexion au réseau de l'entreprise via WLAN (WiFi)
* 5 - Détail configuration WiFi
* 6 - (Dés)activer le _**Korrostop4.0**_ qui dispose de son propre WLAN (POINT D'ACCÈS)
* 7 - Détail Configuration POINT D'ACCÈS
* 8 - (Dés)activation du serveur WEB _**Korrostop4.0**_ (fournit les données de mesure sous forme de page WEB)
* 9 - (Dés)activation du serveur REST _**Korrostop4.0**_ (fournit les données de mesure par l'intermédiaire d'une interface REST via HTTP)
* 10 - (Dés)activation des pages WEB conçues par l'utilisateur et stockées sur une carte SD (actuellement non disponible)
* 11 - Accessibilité du serveur WEB et du serveur REST (uniquement pour les administrateurs informatiques)

> Si le serveur WEB est activé, le serveur REST doit également être activé.

### Vous accédez à l'écran suivant via * `3 - Détail configuration LAN` :

![Image](https://github.com/easymetal/Korrostop4.0-FR/blob/master/Images/pgNetworkLAN_small.jpg)
* 1 - Écran précédent
* 2 - Nom d'hôte (accessibilité de cet appareil via l'interface réseau LAN)
* 3 - Si une adresse IP est saisie ici, une IP fixe est utilisée au lieu d'une IP dynamique (serveur DNS). **Voir aussi la note en fin de page.** 
* 4 - Passerelle (seulement pour les adresses IP fixes)
* 5 - Masque réseau (seulement pour les adresses IP fixes)

### Vous accédez à l'écran suivant via * `5 - Détail configuration WIFI` :

![Image](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/network%20wifi%20-%20github.png)
* 1 - Écran précédent
* 2 - Nom d'hôte (accessibilité de cet appareil via l'interface réseau LAN)
* 3 - SSID (nom) de votre réseau WLAN
* 4 - Mot de passe de votre réseau WLAN
* 5 - Si une adresse IP est saisie ici, une IP fixe est utilisée au lieu d'une IP dynamique (serveur DNS). **Voir aussi la note en fin de page.** 
* 6 - Passerelle (seulement pour les adresses IP fixes)
* 7 - Masque réseau (seulement pour les adresses IP fixes)
* 8 - Recherche automatique de tous les réseaux WLAN disponibles

### Vous accédez à l'écran suivant via * `8 - Recherche automatique de tous les réseaux WLAN disponibles` :

![Image](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/page%2014%20-%20github.png)
* 1 - Écran précédent
* 2 - Liste des réseaux WLAN trouvés 
    * 3 - Nom
    * 4 - Méthode de cryptage
    * 5 - Force du signal (p. ex ici : -83 est plus éloigné et a un signal plus faible que -64)
* 6 - Défilement de la liste d'une page vers le haut
* 7 - Choix d'un réseau WLAN et retour à l'écran précédent (est repris dans le SSID)
* 8 - Défilement de la liste d'une page vers le bas
* 9 - Numéro de série
* 10 - Nombre de réseaux WLAN dans cette liste

### Vous accédez à l'écran suivant via * `7 - Détail configuration POINT D'ACCÈS` :

![Image](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/network%20AP%20-%20github.png)
* 1 - Écran précédent
* 2 - Nom d'hôte (accessibilité de cet appareil via votre propre POINT D'ACCÈS)
* 3 - SSID (nom) de votre réseau WLAN
* 4 - Mot de passe de votre réseau WLAN
* 5 - Méthodes de cryptage de votre propre POINT D'ACCÈS
* 6 - •	6 - Si une adresse IP est saisie ici, une IP fixe est utilisée au lieu d'une IP dynamique (serveur DNS). **Voir aussi la note en fin de page.** 
* 7 - Passerelle (seulement pour les adresses IP fixes)
* 8 - Masque réseau (seulement pour les adresses IP fixes)

> **Attention : les adresses IP fixes peuvent causer des interférences sur tous les ordinateurs de l'ensemble du réseau. La configuration d'adresses IP fixes n'est autorisée qu'après approbation de votre service informatique interne.** Exception : votre propre POINT D'ACCÈS est votre réseau propre.

> Veuillez noter que lors de la définition d'une **adresse IP fixe, la passerelle et le masque réseau également** doivent être modifiés.

> **Informations sur le nom de l'appareil ou le nom d'hôte**

> Lors de la livraison, le numéro de série (Objet IT : adresse MAC) précédé de **KS4_** est utilisé (laisser ce champ vide). Le nom de l'appareil peut être modifié (par ex. le nom de la machine EDM). Ce nom est également utilisé pour l'accessibilité via le réseau (objet IT : nom d'hôte). L'écrasement du nom est possible pour chaque canal réseau.