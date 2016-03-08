Pour la réalisation du projet, nous avons récupéré choisis d'adopter l'architecture ci-dessous:

Concernant cette architecture, le projet est divisé en plusieurs dossiers afin de mieux se retrouver:

* |--- bdd/ 
* |--- bower_components/ 
* |--- config/
* |--- dist/
* |    |---css/
* |    |---js/
* |--- img/
* |--- js/
* |--- less/
* |--- pages/
* |    |--- include/
* |--- script/


***


* bdd : dans ce dossier se trouve la base de donnée qui nous permet de tester notre application
* bower_components : dans ce dossier se trouve toutes les librairies utilisées dans le projet, tels que BootStrap.
* config : ce dossier possède le fichier config.php permettant la connexion à la base de donnée, c'es dans ce dossier que ce fait la configuration de la connexion à la base de données.
* dist : on y retrouve les feuilles de style et les fonctions javascript bootstrap mais aussi ceux de la calculatrice de la caisse.
* img : il contient toutes les images utilisées dans l'interface
* js : dans ce dossier se trouve toutes les fonctions javascript pour les différentes actions du logiciel de caisse.
* less : il contient le CSS dynamique c'est-à-dire les fichier .less
* pages : il contient toutes les pages HTML5 du logiciel pastèque
* script : dans ce dossier vous trouverez tous les script PHP pour la récupération des données depuis la base de données. 

