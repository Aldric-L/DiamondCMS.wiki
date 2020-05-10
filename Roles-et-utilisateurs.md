# Rôles et gestion des utilisateurs
DiamondCMS gère les utilisateurs à partir d'un système de rôles. En effet, à chaque utilisateur est associé un rôle, et à chaque rôle, un niveau de permissions.

_Ce système est encore en béta._

## Gestion des rôles
Vous pouvez créer autant de rôles que vous souhaitez. Ces rôles ne sont en fait que des "Titres", les autorisations qui leur sont associées ne sont pas modifiables. En effet, lorsque vous créez un "rôle" vous choisissez le niveau d'autorisation dont il dispose. 
* 0 : Il s'agit d'un simple utilisateur.
* 1 : Ce niveau est purement honorifique, il n'accorde aucune autorisation, mais le CMS affichera le rôle de l'utilisateur devant son pseudo à chacune de ses interventions.
* 2 : Ce niveau accorde simplement la possibilité de gérer les tickets support ouverts par les utilisateurs.
* 3 : Ce niveau accorde en plus la gestion du forum.
* 4 : Ce niveau accorde de nombreuses fonctionnalités, comme l'accès à certaines fonctions de l'interface admin, ou la mention sur la page d'accueil dans la section "Notre équipe". Il n'a pas accès à la configuration du site, ni à la gestion de la boutique.
* 5 : Ce niveau est le plus élevé et accorde toutes les permissions. 

## Supprimer un rôle
Il est fortement déconseillé de supprimer des rôles. En effet, il est bien mieux d'ajouter des rôles et d'en laisser inutilisés pour éviter que des joueurs occupent un rôle que vous auriez supprimé. Si cela venait à survenir, le CMS produirait des comportements indéterminés. 
DiamondCMS est aussi livré avec des rôles prédéfinis qui sont supprimables -sauf pour celui nommé "Membre".

## Gestion des utilisateurs
Les rôles dont le niveau est supérieur ou égal à 4 peuvent modifier les informations des utilisateurs dont le niveau est strictement inférieur au leur. Ils peuvent alors bannir, modifier le nombre d'unités de monnaie virtuelle, ou modifier le rôle de l'utilisateur.