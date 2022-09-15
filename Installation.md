# Comment installer DiamondCMS

## Matériel nécessaire
DiamondCMS a été conçu comme étant le moins exigent possible. Toutefois, DiamondCMS a quelques besoins vitaux :
* Une base de données MySQL
* Un serveur WEB avec des droits d'accès 666 ou 777
* Un serveur WEB qui autorise la réécriture d'URL (les fichiers .htaccess)
* Un serveur WEB avec une version de PHP récente (7.4 minimum)
* Un serveur WEB dont vous pouvez ouvrir certains ports (si vous voulez mettre en place un lien avec un serveur de jeu)

***

## Installation
### Etape 0:
Le CMS vérifie qu'il dispose bien des droits d'écriture sur ses fichiers. S'il ne les a pas, il vous affiche les dossiers pour lesquels une action est nécessaire.
Vous devez au minimum mettre en 666 ou 777 les dossiers suivant :
* addons/
* views/
* installation/
* logs/
* config/

Pour cela, si vous utilisez FileZilla, effectuez un clique droit sur le dossier, choisissez "Modifier les droits d'accès" et remplissez la fenêtre comme suit :

![](https://aldric-l.github.io/DiamondCMS/files/wiki/filezilla.PNG)

Normalement, vous devriez pouvoir passer à l'étape suivante. Toute autre erreur est expliquée par l'installateur lorsqu'elle survient. 

### Etape 1:
Vous devez accepter les licences et CGU : DiamondCMS est un projet gratuit et Open Sources, ne l'oubliez pas !

### Etape 2: 
Cette étape est extrêmement classique : vous devez entrer vos informations de connexion à votre base de données MySQL. Ces dernières sont généralement fournies par votre hébergeur. 

Pour le port, si vous ne savez pas, laissez 3306.
Si vous souhaitez utiliser une IPV6, indiquez l'IPVP6 du serveur entre crochets. 
Pour procéder à l'installation, vous devez commencer par "Tester la connexion". Si le test fonctionne, le bouton d'installation se déverrouille automatiquement. Appuyez alors dessus pour lancer l'installation de la base de données. Une fois cette action terminée avec succès, le bouton pour passer à l'étape suivante est déverrouillé automatiquement. 

### Etape 3:
Cette étape consiste en la création du compte DiamondMaster qui dispose de toutes les autorisations.
Pour passer à l'étape suivante, vous devez au préalable avoir enregistré votre compte via le formulaire.

### Etape 4:
Cette dernière étape a pour but d'enregistrer les premières informations de configuration pour votre site. Ces dernières sont toutes modifiables par la suite. 

_Attention: le champ "Protocol" n'est pas esthétique. Il est très important. Si vous utilisez le https, il est essentiel de l'inscrire ici. (Déprécié depuis la 1.1 Build B._

**C'est ainsi que l'installation s'achève.** Toutefois, tout reste à configurer, notamment la liaison site-serveur.