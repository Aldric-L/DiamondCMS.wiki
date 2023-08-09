# Comment lier votre site internet avec vos serveurs de jeu ?
**Attention :** DiamondCMS utilise son propre outil pour initier une connexion avec les serveurs de jeu, l'addon Diamond-ServerLink. Vous devez vérifier sur la page d'accueil du CMS que ce dernier est bien installé.

** A partir de la 2.0, il est désormais possible d'utiliser JSONAPI avec DiamondCMS.** Les versions précédentes ne sont pas compatibles.

# Avec JSONAPI (Minecraft)
Il vous faudra avoir installé Forge et JsonAPI reloaded sur votre serveur de jeu Bukkit ou Spigot. Une fois ceux-ci installés, RDV sur la config de JSONAPI : 
* dans le fichier config.yml, récupérez la valeur du champ "port" (généralement à 20059)
* dans le fichier users.yml, ajoutez un utilisateur pour faire le lien avec le CMS, comme suit : 


` 
users:
    - username: Diamond-ServerLink
      password: <choisissez celui que vous voulez>
      logging: true
      groups:
        - full_control    
`

Notez bien qu'il est impératif que l'utilisateur ait ce nom d'utilisateur (celui n'est pas modifiable dans la config du CMS). Pensez aussi à régler le salt à DiamondSALT sur les anciennes versions de JSONAPI.

Tout est terminé dans la partie serveur Minecraft. Il ne vous reste plus qu'à suivre le guide de l'assistant d'installation sur votre installation de DiamondCMS !

# Sans JSONAPI (Minecraft, et autres jeux Steam)
## Prérequis
Le système de lien avec le serveur a été pensé pour être le plus simple possible. Il ne requiert quasiment aucune manipulation sur les serveurs de jeu, et aucune installation de quelque logiciel que ce soit sur ces derniers.

Toutefois, pour fonctionner, certains ports doivent être ouverts. En effet, les ports sont des interfaces permettant l'envoi de données entre différents serveurs. Une configuration particulière est donc nécessaire.

> Rappel : Il existe deux manières de communiquer avec un serveur de jeu, la "Query" qui permet uniquement de réceptionner des informations non-confidentielles comme le nombre de joueurs, et le "RCon" qui permet l'envoi de commandes. Chaque mode de communication nécessite un port différent. Le RCon nécessite aussi la définition d'un mot de passe.

### Configuration des ports :
Tout d'abord, vous devez connaître, voire définir, les ports qui seront utilisés. Pour cela, rendez-vous sur vos serveurs de jeu. Considérant l'impossibilité de documenter le processus pour chaque jeu, ce guide se limitera à Minecraft pour le moment.

Sur Minecraft, la définition des ports se fait dans le fichier server.properties. Voici les lignes qui nous intéressent :
`
    query.port=25565
    rcon.port=25575       
    enable-rcon=true      
    enable-query=true
    rcon.password=VotreMotDePasse     
`

Sur les jeux Steam comme Garry's Mod, les ports "standards" sur les hébergements dédiés sont 27015 pour la query et le rcon. Il se peut toutefois que ceux-ci diffèrent chez vous. Nous vous invitons donc à faire des recherches de votre côté (notamment auprès de votre hébergeur) pour connaître vos spécificités. Le rcon et le mot de passe rcon se trouvent dans le fichier server.cfg (steamapps\common\GarrysModDS\garrysmod\cfg\server.cfg): 
`
    rcon_password ""
`

Vous devez absolument noter les différents ports et le mot de passe rcon. 
NB : Il n'est pas nécessaire réussir à connecter le rcon pour utiliser la query (c'est-à-dire pour récupérer les informations du serveur sans envoyer de commandes).

### Ouverture des Ports :
Les ports doivent être ouverts à la fois sur le serveur de jeu, **et sur le serveur hébergeant DiamondCMS.** Il est conseillé d'ouvrir les ports à la fois en TCP et UDP.
Si vous utilisez un hébergement mutualisé pour votre site internet, contactez le support de celui-ci pour qu'il vous ouvre les ports demandés. Sinon, cherchez un guide adapté à votre système d'exploitation.

## Configuration sur DiamondCMS
La configuration du lien avec le serveur se fait sur la page Configuration du CMS > Configuration générale. 
Vous devez inscrire les informations qui ont été récupérées précédemment. N'oubliez pas d'activer le lien avec le serveur. 

### Vérification du lien
Si tout est fonctionnel, vous devriez voir sur la page d'accueil du CMS, dans la section "Addons", le nom de votre serveur, suivi de son statut "Connecté". 
Vous pouvez tester le lien Rcon en envoyant des commandes sur la page d'accueil du panel admin. Notez que cette fonctionnalité n'est autorisée que pour le grade DiamondMaster ou équivalent.

## Erreurs fréquentes
Cette opération est relativement compliquée, il est donc normal que des erreurs apparaissent régulièrement.
Généralement, si l'erreur concerne la Query (CODE 400-400b-400c), c'est que vos réglages sont inexacts ou que vos ports ne sont pas configurés correctement. Relisez alors ce guide, et créez une issue si besoin.