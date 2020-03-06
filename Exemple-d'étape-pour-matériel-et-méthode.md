# Cartographier la mobilité de la rivière

<h1 align="center">Travail pratique 1</h1> 
<h1 align="center">Déterminer l’amplitude maximale</h1>

<h2 align="center">Vectorisation du lit de la rivière pour les années 1945 et 2018 </h2>

Cliquer sur l’adresse suivante :
https://usherbrooke-my.sharepoint.com/:f:/r/personal/biaj1701_usherbrooke_ca/Documents/TP1_mobilitee?csf=1&e=Ogravx

**Télécharger les fichiers:** <br>
(1) 175_4987_2018.tif<br>
(2) 175_4989_2018.tif<br>
(3) 175_4991_2018.tif<br>
(4) A9430_24_1945.tif<br>

**Ajouter ces fichiers sur QGIS:**<br>
(1) Cliquer sur l’onglet ‘_Couche_’ situé en haut à gauche<br>
(2) Cliquer sur ‘Ajouter une couche’ ensuite ‘_Ajouter une couche raster…_’<br>
(3) Ce menu apparaît :<br>

![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/menu%20ajout.PNG)<br>

(4) Cliquer sur ‘_Ajouter_’ et les fichiers s’ajoute automatiquement dans l’onglet ‘_Couches_’ de QGIS.

<p align="center"><b>IL NE NOUS RESTE PLUS QU’A VECTORISER LES ANNÉES 1945 ET 2018.</b></p>
<p align="center"><b>(COMMENCER AVEC L’ANNÉE DE VOTRE CHOIX)</b></p>

(1) Créer un fichier shapefile grâce à l’outil ![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/ajoutshapefile.PNG)‘_Nouvelle couche shapefile_’<br>
(2) Ce menu apparaît et il vous faut créer un polygone en prenant soin de préciser l’emplacement de la couche (nom de fichier) ainsi que la projection utilisée.<br>
![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/vectorisation.PNG)<br>
(3) Le fichier apparaît dans le menu de gauche<br>
(4) Faites un clic droit sur le fichier et cliquer sur ‘_Basculer en mode édition_‘<br>
(5) Cliquer sur ‘_Ajouter une entité polygonale_’ ![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/entite%20polygonale.PNG) situé dans le menu en haut et tracer le polygone en essayant de suivre le tracé du lit mineur le mieux possible (servez-vous de l’outil ‘_Zoom_’)<br>
(6) Une fois le polygone crée faites un clic droit, ajouter un id et cliquer sur ‘_OK_’. 

N’oubliez pas de sauvegarder votre édition avec l’outil ‘_Enregistrer les modifications de la couche_’ ![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/sauvegarde.PNG) et de sortir du mode ‘_Édition_’ en cliquant sur ‘_Basculer en mode édition_’.

Dépendamment de la longueur que vous choisissez de vectoriser, le résultat devrait ressembler à ceci:<br>
![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/resultat%20vectorisation.PNG)<br>

En jaune, on distingue l’année 1945 et en brun l’année 2018. Remarquez comment le lit de la rivière à changé entre ces années.

<h2 align="center">Division de la rivière en tronçons</h2>
<p align="center"><b>(Faites la division des tronçons sur l’année la plus récente)</b></p>

(1) Créer un fichier shapefile grâce à l’outil ![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/ajoutshapefile.PNG) ‘_Nouvelle couche shapefile_’<br>
(2) Ce menu apparaît et il vous faut créer un shaepfile ‘_Ligne_’ en prenant soin de préciser l’emplacement de la couche (nom de fichier) ainsi que la projection utilisé.<br> 
(3) Le fichier apparaît dans le menu de gauche<br>
(4) Faites un clic droit sur le fichier et cliquer sur ‘_Basculer en mode édition_‘<br>
(5) Cliquer sur ‘_Ajouter une entité linéaire_’ ![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/entite%20lineaire.PNG) situé dans le menu en haut et tracer la ligne de sorte à diviser la rivière de sorte à utiliser l’indice de Brice<br>
(6) Une fois la ligne créé, faites un clic droit, ajouter un id et cliquer sur ‘_OK_’.

Une fois tous les lignes créés, commencer à calculer l’indice de sinuosité de Brice. Pour chaque section noter le type de chenal (rectiligne, sinueux ou à méandre)

<p align="center"><b>Si 2 chenaux se suivent et sont du même type, alors joignez les ensemble.</b></p>
<p align="center"><b>Le résultat final devrait ressembler à ceci tout dépendamment de l’endroit étudié: </b></p>

![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/tronconsimg.PNG)<br>

Les tronçons sont représentés en vert. À partir d’en haut à droite, le premier tronçons est un chenal sinueux suivies d’un chenal à méandre suivi d’un chenal sinueux suivi d’un chenal à méandre. Tous on été classé grâce à l'indice de sinuosité de Brice.

<h2 align="center">Tracer l'axe principal des méandres</h2>
<p align="center"><b>(Servez vous des fichiers vectorisés pour les années 1945 et 2018)</b></p>
<p align="center"><b>Les années 1979 et 2007 ont été ajoutées à titre d'exemple</b></p>

(1) Une fois tous les lits mineur en vue sur la carte, créer un Shapefile ‘Ligne’<br>
(2) Procéder de la même façon qu’à l’étape précédente pour tracer votre axe<br>
(3) Tracer l’axe principal des méandres.

Le résultat devrait ressembler à ceci :<br>

![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/axe_principal.PNG)

Les lignes en pointillées représentent l’axe principal. L’année 1945 est en jaune, 1979 en violet, 2007 en gris et 2018 en brun.

<h2 align="center"><b>Déterminer l’amplitude maximale</h2>

(1) Créer une entité polygonale<br>
(2) Tracer le polygone en prenant le maximum d’amplitude des 4 années étudiées pour chaque tronçon<br>
<p align="center"><b>Une fois le polygone obtenu, rajouter 5 m pour combler l’erreur dû au géoréferencement</b></p>
(3) Cliquer sur l’onglet ‘Traitement’ => 'Boîte à outils'<br>
(4) Écrivez ‘buffer’ sur l’onglet ‘Rechercher…’ de la ‘Boite à outils de traitements’<br>
(5) Sélectionner ‘Tampon’ dans l’onglet ‘Géométrie vectorielle’<br>

![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/tampon.PNG)<br>

(6) Dans la fenêtre qui apparaît sélectionner votre couche source (le polygone que vous venez de créer)<br>
(7) Régler la distance sur 5 mètres dans l’onglet ‘_Distance_’<br>
(8) Précisez l’emplacement et le nom de la couche créé dans l’onglet ‘_Mise en tampon_’<br>
(9) Appuyer sur ‘_Exécuter_’

Voici un exemple de résultat:<br>
![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/amplitude%20maximale.PNG)<br>

L’amplitude maximale est représenté par le polygone violet. Pour une meilleure visualisation les années 1945 et 2018 ont été représentées, mais les années 1979 et 2007 ont aussi été utilisé pour le tracé de l’amplitude maximale. 

### Pour aller plus loin

Selon la mobilité de la zone, une couverture de photographies aériennes 1979 et une couverture d’orthophotographies de 2007 pourront être ajoutées pour permettre d'avoir une mobilité de rivière plus représentative.

## Références

- Choné, G., 2013. L’espace de mobilité des rivières du sud du Québec : implications pour les
écosystèmes et la gestion des rivières dans une perspective de changements climatiques., Mémoire de maîtrise, Université Concordia.

- Demers, S. et Massé, S., 2017, Cartographie des aléas fluviaux de la rivière coaticook : diagnostic,
méthodologie et recommandations, p. 39.

- Lelièvre, M.A., Buffin-Bélanger, T. et Morneau, F., 2008, L’approche hydrogéomorphologique pour
la cartographie des zones à risque d’inondation dans les vallées de petites et moyennes tailles :
un exemple commenté pour la vallée de la rivière-au-renard, dans Comptes rendus de la 4ième
conférence canadienne sur les géorisques : des causes à la gestion.

- Parish Geomorphic, 2004. Belt width delineation procedures, Rapport technique 98-023. 







