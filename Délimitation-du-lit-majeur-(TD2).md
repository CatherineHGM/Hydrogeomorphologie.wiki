<p align="center">
<img width= 700 height = 600 src="https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/TD2%20(2).jpg"><br>
</p>
<h2 align="center">Manipulations (Noter que nous utilisons la version QGIS 3.4)</h2>

Cliquer sur le lien suivant:
https://usherbrooke-my.sharepoint.com/:f:/g/personal/bagt2301_usherbrooke_ca/Ehq89uwRXEZEuVFr9v8dcEoB9GZjrfVGy6qQD-jZsqkLIA?e=Mcg1y0 <br>

**Aller dans le dossier 'TD#2'**<br>
**Télécharger les deux fichiers .tif dans le dossier _Modele numérique_**

Ajouter le MNT et le MNP sur QGIS:

1) Cliquer sur l’onglet ‘Couche’ situé en haut à gauche; <br>
2) Cliquer sur ‘Ajouter une couche’ ensuite ‘Ajouter une couche raster…’; <br>
3) Ce menu apparaît: <br>

![Figure 1](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/ajoutmnpmnt.PNG)
**Figure 1 - Représente l'ajout de MNT et MNP à partir de QGIS**<br>

<p align="center">
<img src="https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/MNT.JPG">
</p>

![Figure 2](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/MNT_tableau_symbologie.PNG)<br>

<b>Figure 2 - Représente les choix pour la symbologie<b>

<b>Appliquons une symbologie au MNT pour mieux distinguer les différentes élévations: </b>

1) Faites un clic droit sur la couche raster de 'MNT'<br>
2) Cliquer sur 'Propriétés...'<br>
3) Cliquer sur l'onglet 'Symbologie' situé à gauche<br>
4) Dans l'onglet 'Type de rendu' choisissez **Palette/Valeurs uniques**<br>
5) Cliquer sur 'Classer'   

<b>Votre résultat devrait s'approcher de celui-ci:</b> <br>

![Figure 3](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/MNT_symbologie.png)<br>
<b>Figure 3 - Représente la symbologie de la couche de MNT<b>

<div align="justify">

>>> Cette symbologie, simulant des courbes de niveau, permet à l’interprète de rapidement identifier les changements brusques d’élévation. Ces changements sont représentés par une succession de plusieurs couleurs sur un court intervalle, visible sur la figure. Dans ces cas précis, on parle de terrasse. La discrimination de ces terrasses permet une première délimitation grossière du lit majeur. On remarque également, en périphérie de la rivière, des zones aux couleurs homogènes. Ces zones ont donc des élévations similaires et sont donc liées au lit majeur.
</div>

---
<p align="center">
<img src="https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/MNP.JPG">
</p>

![Figure 4](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/MNP_tableau_symb.PNG)<br>
<b>Figure 4 - Représente la mise en place de la symbologie du MNP<b>

<b>Appliquons une symbologie au MNP pour mieux distinguer les différentes élévations: </b>
1) Faites un clic droit sur la couche raster de 'MNP'<br>
2) Cliquer sur 'Propriétés...'<br>
3) Cliquer sur l'onglet 'Symbologie' situé à gauche<br>
4) Dans l'onglet 'Type de rendu' choisir 'Couleurs à bandes multiples'<br>
**Remarquez que l'encadré 'Min' doit être réglé à 11, car on sélectionne uniquement les pentes supérieures à 11% comme proposé par Montané et al. (2014). Ce choix permet de mieux identifier les berges de la rivière ainsi que les ruptures de pente qui caractérisent les limites du lit majeur.**
5) Cliquer sur 'OK' 

<b>Le résultat devrait s'approcher de celui-ci:</b><br>

![Figure 5](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/TP2_lit_majeur%20(copie)_MNP_symbologie%20(1).png)<br>
<b>Figure 5 - Représente le résultat de la symbologie du MNP<b>

---
<p align="center">
<img src="https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/delimitlitmajeur.JPG"><br>
</p>

![Figure 6](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/opacit%C3%A9%20MNT.PNG)<br>
<b>Figure 6 - Représente le réglage de l'opacité</b>

1) Assurez-vous que le MNT est au dessus du MNP dans l'onglet de couches
2) Faites un clic droit sur la couche du MNT et cliquer sur propriétés
3) Cliquer sur l'onglet 'Transparence'
4) Régler l'opacité globale à 50%
5) Cliquer sur 'OK'

<b>Le résultat devrait s'approcher de celui-ci:</b><br>

![Figure 7](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/Superposition%20du%20MNT%20et%20du%20MNP.png)<br>
<b>Figure 7 - Représente la superposition du MNT et du MNP</b>

Grâce à cette superposition, il est possible de tracer le lit majeur en passant en mode édition et refaire les mêmes étapes qu'au TD1 en ce qui concerne les aspects techniques pour le traçage. **Pour diviser en sections se servir des tronçons du TD1 pour ensuite commencer le tracé du lit majeur.** 
1) Créer un fichier de type polygone <br>
2) Commencer à tracer le polygone par tronçons <br>
3) Le tracé se fait à l’œil nu<br>
![Figure 8](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/litmajtrace.PNG)<br>
<b>Figure 8 - Représente le tracé du lit majeur</b>

<div align="justify">

>>> Dans le même lit majeur, on peut retrouver différentes élévations entre 0-2m maximum de différence. Ainsi, on peut voir dans le 2e tronçon, la couleur verte qui représente 197m et la couleur violet qui représente 198m qui sont dans le même lit majeur.
</div>

<p align="center">
<img src="https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/validationlitmajeur.JPG">
</p>

Pour valider le tracé du lit majeur, il est possible de se servir de l'outil 'Profile tool' sur QGIS. Cet outil est un plugin qu'il vous faudra ajouter à travers l'onglet **'Extension'**.

L'outil est utilisé de cette façon:
1) Appuyer sur l'icone Profile tool ![Figure 9](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/iconeprofile.PNG)<br>
2) Tracer votre axe transversale à la rivière et appuyer 2x de suite pour arrêter le tracé
3) Sélectionner le MNT
4) Appuyer sur 'Add Layer'
5) Le graphique d'élévation apparaît: <br>

![Figure 10](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/profiletool.PNG)<br>
<b>Figure 9 - Représente l'outil Profil Tool</b>

>>> Remarquez le creux dans le graphique, il représente le lit de la rivière. La plupart du graphique varie entre 198.5m et 199.5m. Par contre, aux extrémités du graphique, la pente monte soudainement. En général, cela constitue un bon indice pour mettre en place les frontières du lit majeur. Donc, on s'en sert pour valider nos tracé du lit majeur.


Une fois votre lit majeur tracé, le résultat devrait ressembler à ceci:<br>

![Figure 10](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/limaj.PNG)<br>
<b>Figure 10 - Résultat de la délimitation du lit majeur (en rouge) sur la zone de test. L’arrière-plan utilisé pour cette figure sont les orthophotos de 2018.</b>

<h3 align="center">Fin du TD2!!</h3>

***


Les résultats sont disponible sur:
https://usherbrooke-my.sharepoint.com/:f:/g/personal/bagt2301_usherbrooke_ca/Ehq89uwRXEZEuVFr9v8dcEoB9GZjrfVGy6qQD-jZsqkLIA?e=Mcg1y0

**Aller dans le dossier 'TD#2'**<br>
**Télécharger le fichier qui se trouve dans le dossier _'Résultats'_.**

### Pour aller plus loin
Essayez de délimiter le lit majeur de la rivière de votre choix en se servant de l'outil 'Profile tool'. 


   





