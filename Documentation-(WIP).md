## Installation de Repomanager

* Première installation

## Operations sur les repos

### Créer un miroir de repo

Un miroir de repo est un "clone" ou une "copie" à l'identique d'un repo distant (hébergé sur un autre serveur). 

La création d'un nouveau miroir passe donc d'abord par l'ajout du repo source que l'on souhaite cloner, si ce n'est pas déjà fait : [Ajouter un repo source](https://github.com/lbr38/repomanager/wiki/Documentation/_edit#cr%C3%A9er-ou-modifier-une-source)

Il devient alors possible de créer un nouveau miroir à partir du repo source : 

(insérer capture)

* Le nom du miroir peut être personnalisé ou bien il peut conserver le nom du repo source d'origine (si aucun nom personnalisé n'est spécifié).
* Sur un système Debian il faut préciser la **distribution** et la **section** que l'on souhaite copier.
* Le paramètre **GPG Check** peut être activé ou désactivé en fonction de si l'on souhaite vérifier ou non les signatures du repo source.
* Le paramètre **Signer avec GPG** peut être activé ou désactivé en fonction de si l'on souhaite signer les paquets copiés avec une clé GPG. 
* Le paramètre **Ajouter à un groupe** permet d'ajouter le miroir à un groupe existant à la fin de l'opération. Pour créer un nouveau groupe : [Créer un groupe](https://github.com/lbr38/repomanager/wiki/Documentation/_edit#cr%C3%A9er-un-groupe-de-repos)

(insérer capture)

Repomanager copie l'ensemble des paquets du repo source, les signe (si la signature GPG est activée) et crée les fichiers de metadatas.

Une fois l'opération terminée, le(s) hôte(s) client(s) peuvent alors accéder au repo et installer des paquets en installant le fichier de configuration du repo : (insérer lien)

### Créer un repo local
La création d'un nouveau repo local permet créer un repo qui n'est pas issu d'un repo source distant. L'opération créera un répertoire vide auquel il sera alors possible de charger des paquets depuis le navigateur.

Cela peut être utile lorsqu'on souhaite publier des paquets personnels, publier un patch zero-day...

Tout comme un miroir, le(s) hôte(s) client(s) peuvent alors accéder au repo et installer des paquets en installant le fichier de configuration du repo : (insérer lien)

### Mettre à jour un miroir de repo existant



### Pointer un environnement
### Dupliquer un repo
### Supprimer un miroir
### (Debian) Supprimer une distribution et ses miroirs
### (Debian) Supprimer un repo, ses distributions et ses miroirs
### Restaurer un miroir de repo archivé
### Supprimer définitivement un miroir de repo archivé
### Uploader ou supprimer des paquets d'un repo
### Resigner un repo

## Planifications et tâches récurrentes

### Activer les planifications
### Créer une nouvelle planification
### Supprimer une planification
### Créer une nouvelle tâche récurrente
### Supprimer une tâche récurrente

## Gestion des repos sources

### Créer ou modifier une source
### Supprimer une source

## Gestion des groupes

### Créer un groupe de repos
### Supprimer un groupe de repos

## Gestion des hôtes et des profils

### Activer la gestion des hôtes
### Activer la gestion des profils
### Enregistrer un nouvel hôte
### Supprimer un hôte

## Statistiques

### Activer les statistiques
### Visualiser les statistiques d'un repo

## Historique des opérations et des planifications

### Visualiser l'historique des opérations et des planifications

## Administration de Repomanager

### Configuration principale
### Création ou suppression d'environnements
### Tâches cron
### Vérification des bases de données
### Mettre à jour Repomanager

## Utiles

### (Re)mettre en place les bonnes permissions

## Erreurs

### Codes d'erreurs
### Visualiser les logs erreurs
