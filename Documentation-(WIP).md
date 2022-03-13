## Installation de Repomanager

* Première installation

## Operations sur les repos

### Créer un miroir de repo

Un miroir de repo est un "clone" ou "copie" à l'identique d'un repo distant (hébergé sur un autre serveur). 

La création d'un nouveau miroir passe donc d'abord par l'ajout du repo source que l'on souhaite cloner, si ce n'est pas déjà fait : [Ajouter un repo source](https://github.com/lbr38/repomanager/wiki/Documentation-%28WIP%29/_edit#ajouter-ou-modifier-un-repo-source)

Il devient alors possible de créer un nouveau miroir à partir du repo source : 

<p align="center"><img src="https://github.com/lbr38/repomanager-docs/blob/main/screenshots/operations/new/newrepo-1.png?raw=true" width="850" title="hover text"></p>

<p align="center"><img src="https://github.com/lbr38/repomanager-docs/blob/main/screenshots/operations/new/newrepo-2.png?raw=true" width="450" title="hover text"></p>

* Le nom du miroir peut être personnalisé ou bien il peut conserver le nom du repo source d'origine (si aucun nom personnalisé n'est spécifié).
* Sur un système Debian il faut préciser la **distribution** et la **section** que l'on souhaite copier.
* Le paramètre **GPG Check** peut être activé ou désactivé en fonction de si l'on souhaite vérifier ou non les signatures du repo source.
* Le paramètre **Signer avec GPG** peut être activé ou désactivé en fonction de si l'on souhaite signer les paquets copiés avec une clé GPG. 
* Le paramètre **Ajouter à un groupe** permet d'ajouter le miroir à un groupe existant à la fin de l'opération. Pour créer un nouveau groupe : [Créer un groupe](https://github.com/lbr38/repomanager/wiki/Documentation/_edit#cr%C3%A9er-un-groupe-de-repos)

<p align="center"><img src="https://github.com/lbr38/repomanager-docs/blob/main/screenshots/operations/new/newrepo-3.png?raw=true" width="850" title="hover text"></p>

Au cours de l'opération, Repomanager copie l'ensemble des paquets du repo source, les signe (si la signature GPG est activée) et crée les fichiers de metadatas.

Une fois l'opération terminée, le(s) hôte(s) client(s) peuvent alors accéder au repo et installer des paquets en installant le fichier de configuration du repo : (insérer lien)

### Créer un repo local
La création d'un nouveau repo local permet créer un repo qui n'est pas issu d'un repo source distant. L'opération créera un répertoire vide auquel il sera alors possible de charger des paquets depuis le navigateur.

Cela peut être utile lorsqu'on souhaite publier des paquets personnels, publier un patch zero-day...

<p align="center"><img src="https://github.com/lbr38/repomanager-docs/blob/main/screenshots/operations/new/newrepo-1.png?raw=true" width="850" title="hover text"></p>

<p align="center"><img src="https://github.com/lbr38/repomanager-docs/blob/main/screenshots/operations/new/newrepo-4.png?raw=true" width="450" title="hover text"></p>

Tout comme un miroir, le(s) hôte(s) client(s) peuvent alors accéder au repo et installer des paquets en installant le fichier de configuration du repo : (insérer lien)

### Mettre à jour un miroir de repo existant

Les miroirs de repo sont horodatés et figés à leur date de création (le moment où ils ont cloné un repo distant). Il est possible de les mettre à jour afin de récupérer les dernières version de paquets présentes sur le repo source distant dont ils sont originaires.

Il est possible de visualiser le repo source dont est originaire un miroir en survolant l'icone (insérer capture) avec la souris.

Pour mettre à jour un miroir, cliquer sur l'icone (insérer capture). L'activation ou non des paramètres **GPG Check** et **Signer avec GPG** sera demandé.

Au cours de l'opération, Repomanager copie l'ensemble des paquets du repo source, les signe (si la signature GPG est activée) et crée les fichiers de metadatas.

Une fois l'opération terminée, la date du miroir sera modifiée à la date du jour et les paquets du miroir seront accessibles au(x) hôte(s) client(s).

NB: la mise à jour d'un miroir est uniquement possible sur l'environnement par défaut (bas de la chaine) du miroir. Pour plus d'informations concernant les environnements : (insérer lien)

### Pointer un environnement
### Dupliquer un repo
### Supprimer un miroir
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

## Gestion des environnements de repo

### Concept d'environnement
### Créer un environnement
### Supprimer un environnement

## Gestion des repos sources

### Ajouter ou modifier un repo source
### Supprimer un repo source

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
### Tâches cron
### Vérification des bases de données
### Mettre à jour Repomanager

## Utiles

### (Re)mettre en place les bonnes permissions

## Erreurs

### Codes d'erreurs
### Visualiser les logs erreurs
