# Utilisation
## Journalisation
À intervalles réguliers, toutes les données mesurées sont inscrites sur la carte SD pour une éventuelle évaluation, ou transmises par connexion de données sur le réseau.

## Mises à jour
Vous avez besoin d'une carte SD pour les mises à jour. Les fichiers provenant d'Internet sont stockés sur cette carte et sont à nouveau supprimés après une mise à jour réussie.

## Pages Web individuelles
L'utilisateur peut également fournir ses propres pages pour le serveur WEB intégré. Celles-ci sont sauvegardées sur la carte SD.
> actuellement indisponible

# Cartes supportées
* Cartes SD **micro SDSC**
* Taux de transfert : 80 MHz
* Mode de bus de données : 1-bit
* Protocoles : SDIO
* Taille maximale : jusqu'à 128 Go (maximum 4G)

> La carte SD est insérée avec les broches de connexion orientées vers la droite (par rapport à la carte de circuits imprimés).

# Utilisation de la carte SD
## Sur Korrostop4.0
* Possibilité de consulter le répertoire des fichiers
* Écriture des données du journal
* La carte SD est utilisée en interne comme mémoire tampon lors des mises à jour
* **Korrostop4.0** utilise une seule ligne de données pour la transmission des données. La vitesse est ainsi réduite.

> Aucune donnée nécessaire au fonctionnement n'est stockée sur la carte SD. Pour des raisons de sécurité, le système dispose de sa propre mémoire permanente.

## Sur un ordinateur ou un lecteur de cartes
* La préparation de la carte à utiliser par **Korrostop4.0** doit être effectuée en dehors de **Korrostop4.0**. Voir les textes suivants.
* Les données du journal peuvent être évaluées en dehors de **Korrostop4.0**.

# Partitions et formatage
## Conditions pour un fonctionnement réussi dans **Korrostop4.0**
* Quelle que soit la capacité de la carte, **Korrostop4.0** ne peut traiter qu'un maximum de 4 Go
* Les cartes plus grandes doivent être « partitionnées »
* Une seule partition par carte est supportée
* Seul le format de fichier FAT est pris en charge (pas de FAT32, ni de NTFS ou autres)
* Plus de 512 fichiers sont supportés sur une carte
* Les sous-répertoires ne sont pas pris en charge
* Chaque fichier peut avoir une taille maximale de 2 Go

## Actions à entreprendre pour répondre aux exigences
* Pour les cartes de plus de 4 Go ou les cartes comportant plusieurs partitions (reconnaissables à plusieurs lettres de lecteur), les partitions doivent être supprimées et une seule partition de 4 Go maximum doit être créée.
* Une partition doit être formatée en FAT (taille standard du secteur, formatage rapide possible)
* Les cartes SD ont tendance à devenir défectueuses. Les cartes SD ne devraient donc pas être utilisées pour le stockage de données à long terme.
* Lorsque les cartes sont « défectueuses », elles peuvent éventuellement être « réparées » sur un ordinateur.
* Les ordinateurs n'ont généralement qu'un seul emplacement de carte standard dans lequel les cartes micro SD ne rentrent pas. Des adaptateurs de carte SD sont disponibles dans les commerces spécialisés. 
* Il est recommandé de garder les cartes SD en réserve (par ex. dans un `cache pour compartiment de rangement K11`)

### Possibilités d'initialisation
* Presque tous les systèmes d'exploitation actuels disposent d'outils pour partitionner et formater les cartes SD. Veuillez consulter le manuel de votre ordinateur/système d'exploitation.
* Divers outils gratuits ou payants sont proposés pour simplifier ou améliorer la manipulation.
* Des formats prêts à l'emploi sont proposés dans les magasins spécialisés.
* Ces actions ne sont actuellement pas prises en charge par **Korrostop4.0**.

# Cartes compatibles/ou leurs fournisseurs
> En principe, les cartes de tous les fabricants devraient fonctionner (à condition qu'elles soient conformes aux spécifications). Les spécifications des fabricants ne sont pas toujours entièrement respectées. Nous avons donc testé quelques cartes :

* Diverses cartes de SanDisk : aucun problème détecté.
* Diverses cartes de Kingston : aucun problème détecté.
* Diverses cartes de Transcend microSDHC Class 10 : aucun problème détecté.

![Image](https://github.com/easymetal/Korrostop4.0-FR/blob/master/Images/SD-Karten_small.jpg)