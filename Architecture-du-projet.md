Pour la réalisation du projet, nous avons récupéré choisis d'adopter l'architecture ci-dessous:

Concernant cette architecture, le projet est divisé en plusieurs dossiers afin de mieux se retrouver:

* |--- bdd/ 
* |--- bower_components/ 
* |--- calculatrice/ 
* |--- config/
* |--- dist/
* |--- img/
* |--- js/
* |--- less/
* |--- pages/
* |    |--- include/
* |--- script/


***


* bdd : dans ce dossier se trouve la base de donnée qui nous permet de tester notre application
* bower_components : dans ce dossier se trouve toutes les librairies utilisées dans le projet, tels que BootStrap.
* calculatrice : ce dossier possède tous les fichiers necessaire au developpement de la calculatrice de la caisse css, js, html
* config : ce dossier possède le fichier config.php permettant la connexion à la base de donnée, c'est dans ce fichier que le nom de la base utilisée est ajouté.
* dist : dans ce dossier se trouve tous les fichers de style
* img : il contient toutes les images utilisées dans l'interface
* js : à partir de ce dossier, toutes les fonctionnalités de l'interface sont générées grâce à du code javascript (gestion des affichages des pages selon les actions et l'utilisateur)
* less : il contient le CSS dynamique c'est-à-dire les fichier .less
* pages : il contient toutes les pages html de la caisse pasteque
* script : dans ce dossier vous trouverez tous les fichiers .php pour les différents modes de paiements 

