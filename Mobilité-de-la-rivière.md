<h1 align="center">Déterminer l’amplitude maximale</h1>

**1-Numérisation du lit de la rivière pour les années 1945 et 2018**

Cliquer sur l’adresse suivante :
https://usherbrooke-my.sharepoint.com/:f:/r/personal/biaj1701_usherbrooke_ca/Documents/TP1_mobilitee?csf=1&e=Ogravx

**Télécharger les fichiers :**<br>
1)175_4987_2018.tif <br>
2)175_4989_2018.tif <br>
3)175_4991_2018.tif <br>
4)A9430_24_1945.tif

**Ajouter ces fichiers sur QGIS:**<br>
1) Cliquer sur l’onglet ‘Couche’ situé en haut à gauche <br>
2) Cliquer sur ‘Ajouter une couche’ ensuite ‘Ajouter une couche raster…’ <br>
3) Ce menu apparaît: <br>

![Figure 1](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/menu%20ajout.PNG)
**Figure 1 représentant l'ajout de fichier à partir de QGIS**<br>

4) Cliquer sur ‘Ajouter’ et les fichiers s’ajoute automatiquement dans l’onglet ‘Couches’ de QGIS.

<h3 align="center">IL NE NOUS RESTE PLUS QU’A VECTORISER LES ANNEES 1945 ET 2018.<br>
 (COMMENCER AVEC L’ANNEE DE VOTRE CHOIX)</h3>

1) Créer un fichier shapefile grâce à l’outil ![Figure 2](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/ajoutshapefile.PNG) ‘Nouvelle couche shapefile’
2) Ce menu apparaît et il vous faut créer un polygone en prenant soin de préciser l’emplacement de la couche (nom de fichier) ainsi que la projection utilisé.<br>
![Figure 3](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/vectorisation.PNG)<br>
3) Le fichier apparaît dans le menu de gauche<br>
4) Faites un clic droit sur le fichier et cliquer sur ‘Basculer en mode édition‘<br>
5) Cliquer sur ‘Ajouter une entité polygonale’![Figure 4](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/entite%20polygonale.PNG) situé dans le menu en haut et tracer le polygone en essayant de suivre le tracé du lit mineur le mieux possible (servez-vous de l’outil ‘Zoom’)<br>
6) Une fois le polygone crée faites un clic droit, ajouter un id et cliquer sur ‘OK’. 

**N’oubliez pas de sauvegarder votre édition avec l’outil ‘Enregistrer les modifications de la couche’![Figure 5](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/sauvegarde.PNG) et de sortir du mode ‘Édition’ en cliquant sur ‘Basculer en mode édition’.**

Dépendemment de la longueur que vous choisissez de vectoriser, le résultat devrait ressembler à ceci :<br>
![Figure 6](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/resultat%20vectorisation.PNG)<br>
**Figure 2 représentant un exemple de vectorisation**

En jaune on distingue l’année 1945 et en brun l’année 2018. Remarquez comment le lit de la rivière à changé entre ces années.

<h2 align="center">Division de la rivière en tronçons<br> (Faites la division des tronçons sur l’année la plus récente)</h2>

1) Créer un fichier shapefile grâce à l’outil ![Figure 7](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/ajoutshapefile.PNG)  ‘Nouvelle couche shapefile’;
2) Ce menu apparaît et il vous faut créer un shapefile ‘Ligne’ en prenant soin de préciser l’emplacement de la couche (nom de fichier) ainsi que la projection utilisé;
3) Le fichier apparaît dans le menu de gauche;
4) Faites un clic droit sur le fichier et cliquer sur ‘Basculer en mode édition‘;
5) Cliquer sur ‘Ajouter une entité linéaire’ ![Figure 8](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/entite%20lineaire.PNG) situé dans le menu en haut et tracer la ligne de sorte à diviser la rivière de sorte à utiliser l’indice de Brice;
6) Une fois la ligne créé faites un clic droit, ajouter un id et cliquer sur ‘OK’.

Une fois tous les lignes créés, commencer à calculer l’indice de sinuosité de Brice. Pour chaque section noter le type de chenal (rectiligne, sinueux ou à méandre)

Si 2 chenaux se suivent et sont du même type, alors joignez les ensemble. Le résultat final devrait ressembler à ceci tout dépendamment de l’endroit étudié :<br>
![Figure 9](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/tronconsimg.PNG)<br>
**Figure 4 représentant les tronçons qui divise la rivière selon le type de chenal**

Les tronçons sont représentés en vert. À partir d’en haut à droite, le premier tronçons est un chenal sinueux suivies d’un chenal à méandre suivi d’un chenal sinueux suivi d’un chenal à méandre.

<h2 align="center">Axe principal des méandres<br>
(Servez vous des fichiers vectorisés pour les années 1945 et 2018)<br>
Les années 1979 et 2007 ont été ajoutées</h2>












