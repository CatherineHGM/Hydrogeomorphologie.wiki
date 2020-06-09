# Classification du sol

Avec l'identification du lit majeur il est possible de classifier le sol. Pour cela, télécharger les trois photos aériennes suivantes:<br>

<b>Aller sur TD1 => Photos aerienne<b><br>

(1)175_4991_2018<br>
(2)175_4989_2018<br>
(3)175_4987_2018<br>

https://usherbrooke-my.sharepoint.com/personal/bagt2301_usherbrooke_ca/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fbagt2301%5Fusherbrooke%5Fca%2FDocuments%2FTravaux%20dirig%C3%A9s<br>


> **Une fois ces images téléchargées, servez-vous de la délimitation du lit majeur obtenu au TD2. Vous pouvez commencer la classification. Assurez-vous d'avoir ces couches séléctionnées lorsque vous procédez à la classification du sol.**<br>

<h3 align="center">Classification du sol sur QGIS<br></h3>

1) Créer une entité polygonale du nom de <b>Occupation_sol</b>  ![Figure 2](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/ajoutshapefile.PNG) ‘Nouvelle couche shapefile’
2) Ce menu apparaît et il vous faut créer un polygone en prenant soin de préciser l’emplacement de la couche (nom de fichier) ainsi que la projection utilisé. Vous devez ajouter une colonne dans la section <b> Nouveau champ </b> et lui attribuer un nom significatif comme <b>Type occupation</b>.<br> 
4) Cliquer finalement sur <b> Ajouter à la liste des champs </b> <br>
5) Cliquer sur OK<br>

>>> Assurez vous d'avoir la bonne projection lorsque vous créez une nouvelle couche.(exemple: ici la projection est le NAD83/MTM zone7).<br>

![Figure 3](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/vectorisation.PNG)<br>
**Figure 2 représentant la création d'une nouvelle couche Shapefile**<br>

6) Le fichier apparaît dans le menu de gauche<br>
7) Faites un clic droit sur le fichier et cliquer sur ‘Basculer en mode édition‘<br>
8) Cliquer sur ‘Ajouter une entité polygonale’![Figure 4](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/entite%20polygonale.PNG) situé dans le menu en haut et tracer le polygone en essayant de suivre le tracé de votre zone d'occupation du sol (servez-vous de l’outil ‘Zoom’)<br>
9) Une fois le polygone crée faites un clic droit, ajouter un <b>id</b> ainsi qu'un <b>type d'occupation</b>, cliquer sur ‘OK’.

>>> Répétez cette étape pour le reste de vos entités.

**N’oubliez pas de sauvegarder votre édition avec l’outil ‘Enregistrer les modifications de la couche’![Figure 5](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/sauvegarde.PNG) et de sortir du mode ‘Édition’ en cliquant sur ‘Basculer en mode édition’. Les choix de classification du sol sont Arborée, Arbustive, Champ, Friche/paturage, Infrastructure, Milieu humide, Plan d'Eau et milieu humide.**

10) Ajouter une symbologie catégorisé pour faire ressortir les différentes classifications<br>
11) Faite un clic droit sur votre couche et sélectionner <b>Propriétés...</b> <br>
12) Dans le menu qui apparaît, sélectionner <b>Symbologie</b> <br>
13) Dans la fenêtre de droite sélectionner <b> Catégorisé </b> à la 1er ligne <br>
14) Dans la section <b>Colonne</b> choisissez votre colonne d'occupation du sol <br>
15) Cliquer sur le bouton <b>Classer</b> et les différentes valeurs apparaissent avec une couleur différente. <br>
![Figure 5](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/symbologie_attrayant.PNG)<br>
<b> Fiigure 3 représentant la symbologie de notre couche Occupation_sol</b>

> **Si la couleur ne vous convient pas pour une valeur vous pouvez la sélectionner individuellement pour choisir une autre couleur en faisant un double clic avec la souris.**

Le résultat attendu devrait s'approcher de celui-ci:<br>
![Figure 6](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/classification_sol_attrayant.PNG)<br>
<b>Figure 4 représentant le résultat obtenu suite à la classification du sol</b>

Si vous voulez les résultats, allez à l'adresse suivante: <br>
https://usherbrooke-my.sharepoint.com/personal/bagt2301_usherbrooke_ca/_layouts/15/onedrive.aspx?originalPath=aHR0cHM6Ly91c2hlcmJyb29rZS1teS5zaGFyZXBvaW50LmNvbS86ZjovZy9wZXJzb25hbC9iYWd0MjMwMV91c2hlcmJyb29rZV9jYS9FaHE4OXV3UlhFWkV1VkZyOXY4ZGNFb0I5R1pqcmZWR3k2cVFELWpac3FrTElBP3J0aW1lPS1NZEtIWDhNMkVn&id=%2Fpersonal%2Fbagt2301%5Fusherbrooke%5Fca%2FDocuments%2FTravaux%20dirig%C3%A9s

**Aller sur TD#3 et télecharger le fiichier sol.geojson **