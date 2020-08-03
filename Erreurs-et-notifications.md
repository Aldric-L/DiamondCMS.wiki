# Erreurs et notifications levées par DiamondCMS
DiamondCMS est livré avec à la fois un système d'erreurs centralisé et fiable, et un système de notifications. 

## Les notifications
DiamondCMS envoie une notification lorsqu'une action importante est effectuée par rapport à un membre, ou par rapport au site internet. 

Il existe plusieurs types de notifications :
* **Contact :** Une demande de contact a été réalisée sur l'interface _ad hoc_
* **Support :** Un ticket de support a été créé ou une réponse y a été apportée
* **Erreur :** Une erreur grave est survenue
* **Forum :** Une nouvelle action a été enregistrée en rapport avec vos sujets sur le forum
* Autre.

Si le système de notifications peut parfois dysfonctionner, toutes les notifications à destination des administrateurs sont consultables sur la page "Notifications", et celles à destination des joueurs, sur la page de leur profil lorsqu'ils sont connectés. 

## Les erreurs
DiamondCMS a été conçu pour être le plus facilement dépannable. De ce fait, il existe de nombreux codes d'erreur pour permettre de bien cerner les problèmes qui peuvent survenir. Ce guide tente ainsi d'apporter une explication à chaque code erreur. 

### 111
Il s'agit probablement d'une erreur de droits d'accès. Vérifiez-les à partir du guide d'installation
**Attention, si cette erreur survient dans une boite de dialogue Javascript (sans aucun message l'entourant comme "Contactez notre support" ou "Le site que vous visitez rencontre un problème"), contactez nous par les issues Github car quelque chose de plus profond ne fonctionne pas.**
> Impossible d’accéder aux dossiers et fichiers de DiamondCMS.

### 122 à 125 _(Depuis la 1.1)_
Ces erreurs sont des erreurs systèmes levées par le langage de programmation (PHP). Si vous êtes développeur et que vous pensez pouvoir les résoudre, vous retrouverez plus de détails dans le fichier logs/dev_errors.log . **Sinon, contactez-nous au plus vite.**

> Erreur interne : PHP a levé une erreur interne. Le fonctionnement de la page que vous visitez a pu être impacté.

> Erreur interne : PHP a levé une alerte. Le fonctionnement de la page que vous visitez a pu être impacté.

> Erreur interne : PHP a levé une erreur de syntaxe. Le fonctionnement de la page que vous visitez a pu être impacté.

> Erreur interne : PHP a levé une notice. Le fonctionnement de la page que vous visitez a pu être impacté.

### 130 et 131
Le CMS intègre un système d'image qui permet de générer à partir de fichiers images, des images exploitables, c'est-à-dire redimensionnées et rognées si besoin.
Le fichier image n'est pas accessible. Vérifiez les droits d'accès et le dossier views/uploads/img/
Erreur dans le thème que vous utilisez
> Impossible de générer une image (Erreur de paramètres URL)

> Impossible de générer une image (Impossible d'ouvrir le fichier)

### 140, 150, 331a,b,c,d,e,f,g,h,i
Ces erreurs sont liées à un oubli dans les formulaires envoyés lors de l'inscription ou la connexion par exemple. Dans l'ordre :
> Un formulaire doit être rempli entièrement avant d'être renvoyé.

> Ce nom est déjà utilisé.

> Vous devez préciser un pseudo pour vous inscrire !

> Vous devez préciser une adresse email pour votre inscription !

> Vous devez préciser un mot de passe pour vous inscrire !

> Vous devez préciser le deuxième mot de passe pour valider votre inscription !

> Votre mot de passe doit faire plus de 6 caractères pour valider votre inscription !

> Les deux mots de passe ne correspondent pas !

> Vous devez préciser un pseudo pour vous connecter !

> Vous devez préciser un mot de passe pour vous connecter !

> Les espaces ne sont pas autorisés dans les pseudos !


### 311 et 321
Ces erreurs sont liées au système de vote.
> Vous devez être connecté pour effectuer cette action !
> Vous ne pouvez voter qu'une fois par jour !

### 332 et 333
Ces erreurs sont liées à des problèmes dans l'installation et la connexion
> Aucun compte ne correspond.
> Votre pseudo ou votre email ou votre ip sont déjà utilisés dans un autre compte !

### 341, 341b, 342, 342a, 342b, 342c, ..., jusqu'à 343c
**Ces erreurs sont à reporter immédiatement en issue. Elles sont liées à un bug dans le fonctionnement du CMS lors de l'appel à la base de données.**

### 350 _(Depuis la 1.1)_
Un problème a été rencontré lors de la création de la page. Vérifiez le bon fonctionnement de la base de données et les droits d'accès du dossier "config".

> Erreur interne : Impossible de créer la page demandée.

### 400 à 440 sauf 401 et 402
Impossible de se connecter au serveur de jeu. Soit il est éteint, soit la connexion est mal paramétrée. 

### 450 à 470 et 401 et 402
Impossible d’initier une connexion RCON voire d'envoyer une commande. Attention, cette erreur peut entraîner une erreur lors d'un achat dans votre boutique. 

### 510 à 530 
Erreur dans l'upload d'un fichier sur le serveur. Vérifiez les droits d'accès. 

### 540 à 541
Erreur lors de la suppression d'un fichier. Vérifiez les droits d'accès et le dossier views/uploads/

### 600 à 614 _(Depuis la 1.1)_
**Contactez-nous immédiatement. Un problème a été trouvé dans le code source de DiamondCMS.**