# Installer correctement l'éditeur TinyMCE
Cet éditeur nécessite que vous obteniez une "API Key" pour fonctionner sur votre domaine. Par défaut le CMS vous en fournit une, mais celle-ci n'est que provisoire et engendre l'affichage d'un message sur tous les éditeurs, indiquant que le domaine n'est pas valide.
**_Fonctionnalité implémentée en 1.1 Build E_**

## Etape 1 : Créez un compte sur TinyMCE
Rendez-vous sur la page https://www.tiny.cloud/auth/signup/ et renseignez votre email et votre mot de passe. TinyMCE propose une version gratuite, vous n'aurez donc pas à payer.

## Etape 2 : Obtenez votre API Key
Rendez-vous sur "Dashboard" et copiez votre API Key.
![](https://aldric-l.github.io/DiamondCMS/files/wiki/tiny1.png)

## Etape 3 : Ajoutez votre domaine
Rendez-vous sur l'onglet "Approved Domains". Renseignez votre domaine et appuyez sur add. Par précaution, il est conseillé d'ajouter votre domaine une fois sans le sous domaine www, une fois avec, et surtout en ne mettant pas "http" ou "https" devant. 

## Etape 4 : Renseignez ces informations sur le CMS
Rendez-vous sur votre Panel Admin, rubrique configuration générale et ajoutez votre API Key comme indiqué.
![](https://aldric-l.github.io/DiamondCMS/files/wiki/tiny2.png)
Vous avez terminé !

N’hésitez pas à créer une issue en cas de problème.