De nombreux paramètres peuvent être modifiés dans la configuration. En quittant un domaine, un redémarrage du système est demandé. Les paramètres modifiés ne deviennent actifs qu'après un redémarrage du système.

![Image](https://github.com/easymetal/Korrostop4.0-DE/blob/master/Images/page%206%20-%20github.png)
* 1 - Écran précédent
* 2 - **Nom de l'appareil** (sur la base du numéro de série, peut toutefois être modifié à tout moment)
* 3 - Écran suivant
* 4 - Demandes de diverses options de réglage et actions 
  * 4.1 - Langues : changer de langue
  * 4.2 - Date/heure : fixation de la date et de l'heure (si le temps réel n'est pas défini) et définition de valeurs spécifiques à la date et à l'heure
  * 4.3 - Alarme : valeurs limites du système tricolore, comportement en cas de mesures potentiellement invalides
  * 4.4 - PLC : programmation des lignes de commande API
  * 4.5 - Gestion des utilisateurs : gérer jusqu’à 6 utilisateurs (nom et mot de passe), avec attribution des 3 rôles possibles
  * 4.6 - Système : nom de l’appareil, choix si les mesures/processus de démonstration ou les valeurs du simulateur sont affichées, choix de l’**E.KO IONISER** (Autodedect/1501/1502), des intervalles pour le journal et l’historique
  * 4.7 - Interface utilisateur : choix de l'écran de démarrage, de la luminosité de l'affichage, du temps avant que l'écran ne s'éteigne, d'activer ou de désactiver les périphériques d'entrée, et des unités affichées
  * 4.8 - Réseau : activer ou désactiver les composants réseau et les services réseau
  * 4.9 - Mise à jour : télécharger ou effectuer une mise à jour
  * 4.10 - Défauts de livraison : restauration de la configuration de livraison
  * 4.11 - Redémarrage : redémarrer le logiciel (ET NON LE MATÉRIEL)
  * 4.12 - Connexion : se connecter en tant qu’utilisateur avec (d’autres) privilèges
  * 4.13 - Déconnexion : déconnexion de l'utilisateur actuel
  * 4.14 - Interne : affichage des valeurs/listes internes (informations de démarrage depuis l’écran de démarrage, répertoire des fichiers de la carte SD, répertoire des fichiers de la mémoire de données interne, tâche actuelle et son statut)
  * 4.15 - Info/Calibration : affichage des valeurs mesurées internes, c'est-à-dire de toutes les valeurs mesurées.

Les écrans `4.1 - Langues`, 
`4.2 - Date/heure` si activé depuis la config.),
`4.3 - Alarme`, 
`4.4 - PLC`, 
`4.5 - Gestion des utilisateurs`, 
`4.6 - Système`, 
`4.7 - Interface utilisateur`, 
`4.8 - Réseau`, 
`4.9 - Mise à jour`, 
`4.10 - Défauts de livraison`, 
`4.11 - Redémarrage`, 
`4.14 - Interne` 
`4.15 - Info/Calibration`
ne peuvent être appelés après une connexion réussie que si l'utilisateur connecté a le rôle Configuration.

L'activation n'est plus nécessaire pour tous les écrans suivants [voir Saisie des données](Manuel-Saisie des données)
La validité des données est vérifiée à la sortie de ces écrans. Les erreurs sont signalées et sauvegarde, suppression ou annulation sont demandées.

> **Korrostop4.0** peut être utilisé tel que livré. Toutefois, il est vivement recommandé de toujours s'assurer d'avoir la version la plus récente. Tous les autres réglages sont facultatifs. Certains réglages concernent votre service informatique. Veuillez vous concerter avec votre département informatique.