# Développer un Addon pour DiamondCMS

> Attention : Ce WIKI concerne la v2.0 de DiamondCMS, dont les sources ne sont pas encore publiques. Les fonctions et instructions proposées ici ne sont donc pas forcément valables sur la béta.

## Licence et droits
La première interrogation avant de développer un addon est évidemment celle de la licence. La politique de DiamondCMS en la matière est très simple : nous n'exerçons et n'exerceront aucun contrôle. Vos addons sont votre propriété, et vous êtes libres dans définir la licence. DiamondCMS vous invite toutefois vivement à opter pour des licences Creative Commons ou MIT pour rester dans l'idée opensource du projet. 

## Préambule sur ce qu'il est possible de faire, et ce qui n'est pas possible
Les addons de DiamondCMS ne doivent en aucun cas modifier les fichiers internes situés dans les autres fichiers. Un principe de séparation radical doit impérativement être respecté. L'addon ne peut accéder qu'aux fichiers de son dossier. 
Les addons de DiamondCMS peuvent rajouter des pages tant en admin qu'en normal, ou ajouter des fonctionnalités. Il n'y a _à priori_ aucune limite. Dans un soucis d'uniformité, il est fortement recommandé de ne pas créer de style propre à l'addon et d'utiliser les fonctions de création de pages pour ne pas porter atteinte à l'uniformité d'un thème.

## Ne pas prendre exemple sur Diamond-ServerLink
Dernier propos préliminaire : ne jamais prendre exemple sur Diamond-ServerLink. Cet addon n'en est à proprement parler pas un. En effet, il affecte des pages du noyau ce qui est contraire au principe de séparation. Mais comme il est développé par DiamondCMS, les développeurs se le permettent :) .

# Documentation technique
## Structure de l'addon
Un addon correspond à un dossier situé dans le dossier /addons/. Le nom du dossier doit être le nom de l'addon. Dans chaque dossier d'addon doit se trouver au moins un fichier `init.php` qui sera appelé à l'initialisation de chaque page. Il permet d'inclure toutes les ressources de l'addon et de déclarer les pages. 

L'addon respecte une structure MVC : les pages de l'addons sont accessibles par l'URL `http://votresite/NOM DE L'ADDON/NOM DE LA PAGE/` qui pointe vers le fichier situé en `/addons/VOTRE ADDON/controllers/NOM DE LA PAGE.php` . L'arborescence doit donc ressembler à minima à : 
/addons/VOTRE ADDON/
>controllers/
>models/
>views/
>init.php

## Le fameux init.php
Ce fichier est appelé à chaque initialisation de page. Il n'est évidemment pas appelé si l'addon est désactivé (un fichier `disabled.dcms` est ajouté à la racine du dossier de l'addon). 
### Gérer l'installation 
Si votre addon nécessite une installation (à cause d'une config par exemple), elle doit être prévue dans l'`init.php`. Veuillez noter que ce code sera exécuté à CHAQUE PAGE : ne surchargez donc pas d'instructions inutiles ou de vérifications à rallonges qui ne feraient que donner une image de lenteur au site visité.

**Exemple : D-Serverlink :**

**init.php :**

`require_once(ROOT . 'addons/Diamond-ServerLink/configmanager.php');
$cm = new DServerLink\ConfigManager();`

**configmanager.php :**

    public function __construct(){
        if (!file_exists(ROOT . 'config/serveurs.ini')){
            if (!copy(ROOT . "addons/Diamond-ServerLink/install_files/serveurs.ini", ROOT . "config/serveurs.ini") || !copy(ROOT . "addons/Diamond-ServerLink/install_files/rcon.log", ROOT . "logs/rcon.log")){
                die("Erreur critique d'installation de l'addon Diamond-ServerLink : impossible d'installer les fichiers.");
            }
            $this->configHasChanged = true;
        }
    }

    public function getConfig(){
        return parse_ini_file(ROOT . "config/serveurs.ini", true);
    } 

L'addon cherche donc à créer un fichier config à partir de la template qu'il stocke en `install_files/`

### Ajouter ses sources
Aucune fonction particulière n'est imposée, mais nous vous recommandons très très vivement d'utiliser un namespace PHP pour ne pas créer de conflits avec d'autres addons ou pages du CMS.

### Ajouter des pages en Panel Admin

**Apprenons par l'exemple de DServerLink**
![image](https://user-images.githubusercontent.com/64732248/185643224-64e1298d-3aa4-4390-aa38-6b01001ad8da.png)

Ces lignes créent un menu déroulant. Chaque lien est de la forme :
`array("Icone font awesome", "Nom d'affichage", "Lien" OU array pour menu déroulant, Niveau d'autorisation minimal pour accéder à la page);`

### Ajouter des pages