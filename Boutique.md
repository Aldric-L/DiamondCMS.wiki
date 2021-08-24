# Gestion de la boutique
Fonctionnalité extrêmement sensible, cette dernière doit être paramétrée avec précaution. Ses réglages ne sont modifiables que par les membres ayant le rôle diamond_master, ou disposant d'un niveau d'autorisation équivalent. 

## Changer de système de boutique
Depuis la 1.1 build F, vous pouvez utiliser une boutique externe au CMS. Pour cela, vous devez installer votre nouvelle boutique dans le dossier "ext" à la racine du site. Copiez-collez le lien, et ajoutez le à la config. Normalement tout fonctionne normalement ! Nota Bene : il est évidemment obligatoire de désactiver au préalable la boutique par défaut pour pouvoir ensuite activer une boutique externe. 

## Configuration générale
La boutique de DiamondCMS est conçue selon un système de monnaie virtuelle, échangeable contre des articles. Vous pouvez en modifier le nom, et définir la monnaie -réelle- que vous acceptez en échange. **Attention, vos prix en monnaie virtuelle doivent être en toutes taxes comprises.**


Les articles sont classés dans la boutique en fonction de catégories que vous pouvez créer. 

### Ajouter un article
**Avant d'ajouter un article, vous devez obligatoirement avoir créé une catégorie.** L'ajout d'un article est une tâche assez simple, qui peut toutefois se compliquer si vous souhaitez que l'achat de l'article ait une conséquence sur un serveur de jeu.


> En effet, si vous disposez de Diamond-ServerLink et que vous l'avez configuré correctement, vous pouvez faire exécuter une commande sur vos serveurs. Pour cela vous devez cocher la case, "Exécuter une commande sur ce serveur", et remplir le formulaire qui suit. Si vous ne souhaitez pas inscrire de commande, décochez la case, et laissez le terme "null" dans le champ "Commande à exécuter". _Il est vivement conseillé d'effectuer des tests pour vérifier le bon fonctionnement de votre configuration._

**Depuis la 1.1 :** Ce système a été modifié. Désormais, vous pouvez créer autant de tâches que vous voulez sur un même article. Chaque tâche correspond à une action à effectuer en interne pour que l'article soit livré au client (envoyer un colis, exécuter une commande sur un serveur). Vous pouvez créer des tâches manuelles (vous serez alors averti que vous devez intervenir pour livrer la commande du client), ou des tâches automatiques si vous disposez de l'addon DiamondServerLink. _Dans ce dernier cas, il est vivement conseillé d'effectuer des tests pour vérifier le bon fonctionnement de votre configuration._

### Fonctionnement de l'exécution des commandes lorsqu'un article est acheté
DiamondCMS fonctionne selon un système de tâches à exécuter. En effet, lorsqu'un achat est réalisé, une interface sécurisée est créée, vers laquelle l'acheteur est redirigé. Après un bref message de remerciement, celui-ci peut alors appuyer sur un bouton, renseigner son pseudo en ligne, et faire exécuter chaque commande que vous avez paramétrée auparavant. De ce fait, il peut choisir de recevoir son dû plusieurs heures, voire jours, après avoir payé.

**Depuis la 1.1 :** Si une tâche manuelle est associée à son article, cette page explique à l'acheteur qu'il doit attendre qu'un administrateur face le nécessaire pour lui livrer sa commande. Cette page le prévient aussi lorsque la commande a été livrée avec succès.

Désormais, vous pouvez aussi suspendre une ou plusieurs tâches manuellement (en cas de défaut de payement par exemple).


Sur votre interface admin, vous pouvez, sur la page "Tâches et commandes", voir les tâches, c'est-à-dire les commandes à effectuer sur le serveur, qui doivent être effectuées ou qui l'ont déjà été, et les commandes, c'est-à-dire les achats de produits avec de la monnaie virtuelle. 

## Paiements réels
La boutique de DiamondCMS est compatible avec PayPal et DédiPass pour que vos clients puissent acheter de la monnaie virtuelle en échange de monnaie bien réelle.

### Configuration de Dédipass
DédiPass est le service le plus simple à configurer, mais aussi le moins rémunérateur pour vous. 


Sur DiamondCMS, vous devez simplement ajouter votre clé publique, et votre clé privée. Vous n'avez pas à configurer les offres, puisque ceci se fait sur le site de dédipass.

![](https://aldric-l.github.io/DiamondCMS/files/wiki/ddp2.PNG)

**Sur le site de DédiPass :**
Sur la page "Configuration", les champs "URL d'installation", "URL de redirection" et "Nom de la monnaie virtuelle" doivent être remplis comme suit :
* "URL d'installation" : http://votresite.com/boutique/getmoney/ _(Attention, il y a une erreur sur la photo)_
* "URL de redirection" : http://votresite.com/boutique/getmoney/getback-DDPass/
* "Nom de la monnaie virtuelle" : vous devez mettre le même nom que celui que vous avez enregistré sur DiamondCMS


Après avoir défini vos offres, vous accédez à la page "Installation" (voir photo 2). Sur celle-ci récupérez votre clé publique et privée et enregistrez-la sur DiamondCMS.

![](https://aldric-l.github.io/DiamondCMS/files/wiki/ddp.PNG)

Vous pouvez alors utiliser le code de test que DédiPass vous a configuré. Attention, pour des raisons de sécurité, celui-ci ne permet d'obtenir qu'un seul token.

### Configuration de PayPal
Contrairement à DédiPass, vous devez paramétrer sur DiamondCMS, les offres que vous proposez (exemple : 1 unité de monnaie virtuelle en échange de 2 euros). Après cette étape effectuée, vous devez relier DiamondCMS avec votre compte PayPal.
**Attention, vous devez disposer d'un compte paypal professionnel pour pouvoir le relier à DiamondCMS.**

**Lien avec PayPal :** Voici un excellent tutoriel pour obtenir vos informations PayPal : https://www.primfx.com/integrer-paypal-express-checkout-son-site-php-496/obtenir-des-credentials




 


