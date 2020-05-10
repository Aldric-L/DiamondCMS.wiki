# Gestion de la boutique
Fonctionnalité extrêmement sensible, cette dernière doit être paramétrer avec précaution. Ses réglages ne sont modifiables que par les membres ayant le rôle diamond_master, ou disposant d'un niveau d'autorisation équivalent. 

## Installation
### Configuration générale
La boutique de DiamondCMS est conçue selon un système de monnaie virtuelle, échangeable contre des articles. Vous pouvez en modifier le nom, et définir la monnaie -réelle- que vous acceptez en échange. Attention, vos prix en monnaie virtuelle doivent être en toutes taxes comprises.

Les articles sont classés dans la boutique en fonction de catégories que vous pouvez créer. 

### Ajouter un article
**Avant d'ajouter un article, vous devez obligatoirement avoir créé une catégorie.** L'ajout d'un article est une tâche assez simple, qui peut toutefois se compliquer si vous souhaitez que l'achat de l'article ait une conséquence sur un serveur de jeu.
En effet, si vous disposez de Diamond-ServerLink et que vous l'avez configuré correctement, vous pouvez faire exécuter une commande sur vos serveurs. Pour cela vous devez cocher la case, "Exécuter une commande sur ce serveur", et remplir le formulaire qui suit. Si vous ne souhaitez pas inscrire de commande, décochez la case, et laissez le terme "null" dans le champ "Commande à exécuter". _Il est vivement conseillé d'effectuer des tests pour vérifier le bon fonctionnement de votre configuration._

### Fonctionnement de l'exécution des commandes lorsqu'un article est acheté
DiamondCMS fonctionne selon un système de tâches à exécuter. En effet, lorsqu'un achat est réalisé, une interface sécurisée est créée, vers laquelle l'acheteur est redirigé. Après un bref message de remerciement, celui-ci peut alors appuyer sur un bouton, renseigner son pseudo en ligne, et faire exécuter chaque commande que vous avez paramétré auparavant. De ce fait, il peut choisir de recevoir son dû plusieurs heures, voire jours, après avoir payé. 


Sur votre interface admin, vous pouvez, sur la page "Tâches et commandes", voir les tâches, c'est-à-dire les commandes à effectuer sur le serveur, qui doivent être effectuées ou qui l'ont déjà été, et les commandes, c'est-à-dire les achats de produits avec de la monnaie virtuelle. 