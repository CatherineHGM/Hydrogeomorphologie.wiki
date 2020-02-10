# Cartographier la mobilité de la rivière

### Espace de mobilité

L’espace de mobilité de la rivière est une information d’importance pour être en mesure d’effectuer un aménagement du territoire cohérent avec la mobilité du cours d’eau. Cet espace représente l’emplacement occupé par le lit mineur de la rivière dans le temps. Pour ce faire, un historique de la mobilité doit être fait ce qui permettra d’identifier l’espace de mobilité et faire des projections sur les zones susceptibles aux mouvements dans le futur (Choné, 2013). La méthodologie se résume en quatre étapes :<br>
(1) Choisir les données à utiliser pour l’historique,<br> 
(2) Diviser la rivière en tronçons (Indice de Brice), <br>
(3) vectoriser le lit mineur sur plusieurs années,<br> 
(4) déterminer l’espace de mobilité de la rivière.

### Données utilisées

Comme la méthode HGM se base sur une approche historique, la photographie aérienne constitue un moyen technique d’acquisition de données de choix. En effet, ancienne et rependue, la photographie aérienne donne généralement accès à une résolution temporelle intéressante tout en offrant la possibilité de l’interprétation stéréoscopique (Lelièvre et al., 2008). La photographie aérienne est principalement utilisée pour identifier l’espace de liberté. Cet espace représente les zones à risque d’érosion par la rivière (Choné, 2013). Une superposition de photographies aériennes historiques est faite dans un logiciel de SIG afin d’observer, entre autres, le mouvement du chenal, sa largeur, la surface érodée, le taux d’érosion et la direction du mouvement (Demers, 2017). Selon Choné (2013), une couverture historique minimale de 50 ans permet d’obtenir de bons résultats. La plus vieille couverture de photographies aériennes disponible pour le territoire étudier datait de 1945. La plus récente, sous forme d’orthophotographies, datait de 2018. La couverture historique totale sera donc de 73 ans.

La première étape de détermination de l’espace de mobilité est réalisée à l’aide du logiciel QGIS. Il suffit de sélectionner les photos aériennes de 1945 et 2018 pour arriver à notre fin. On procède, dans un premier temps, pour celles qui ne le sont pas, à la numérisation des photographies aériennes. Comme Choné (2013) le précise, il est important d’obtenir des valeurs de résolution autour des 0.70m/pixel pour rejoindre d’autres auteurs utilisant les mêmes procédés. En se servant du logiciel Qgis, on procède au géoréférencement des photos aériennes tout en prenant soin de prendre plusieurs points de contrôle pour une erreur qui soit la plus basse possible. Tel que préconisé dans Choné (2013), il s’agit d’avoir une erreur inférieure à 4 mètres. Il s’agit ensuite de vectoriser tout le lit de la rivière à travers les années sélectionnées. Cependant, le fait que la rivière présente des espaces où la mobilité est très variable, il devient impératif d’utiliser les photos aériennes de 1979 et 2007 pour mieux cerner le changement à travers les années. Ensuite, il faut procéder à une division de la rivière en plusieurs tronçons homogènes. Ces tronçons homogènes sont divisés en se basant sur l’indice de Brice:
![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/indice%20de%20brice.PNG)

_Figure 1 - Photos tirés du cours de bassin versant (GEO457)_

Une fois ces changements prises en compte, il est possible de tracer l’axe principal des méandres. C’est à partir de cet axe qu’il est possible par la suite de déterminer la mobilité de la rivière. À partir de l’axe principal des méandres, on doit calculer la distance qui le sépare du point maximum que la rivière à atteint à travers les années. Par-delà la mesure de la distance obtenue avec l’axe principal des méandres, il faut ajouter 5 mètres pour prendre en compte l’erreur dû au géoréférencement (Parish, 2004). L'espace de mobilité peut alors être tracé.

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







