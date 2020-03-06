Cliquer sur le lien suivant:
https://usherbrooke-my.sharepoint.com/personal/biaj1701_usherbrooke_ca/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fbiaj1701%5Fusherbrooke%5Fca%2FDocuments%2FTP2%5Flit%5Fmajeur%20%28copie%29%2Ezip&parent=%2Fpersonal%2Fbiaj1701%5Fusherbrooke%5Fca%2FDocuments&ct=1583505714839&or=OWA-NT&cid=c1e94282-ae90-4e24-b2b6-ede476b9ccdb&originalPath=aHR0cHM6Ly91c2hlcmJyb29rZS1teS5zaGFyZXBvaW50LmNvbS86dTovZy9wZXJzb25hbC9iaWFqMTcwMV91c2hlcmJyb29rZV9jYS9FVTBzVVlMSzBUNU5xTk1FbU56VlpXWUJyZ2UyVUNrUHpDWnM4aVp0dGNWeDRnP3J0aW1lPTVvVDRpTnpCMTBn


Ajouter le MNT et le MNP sur QGIS:

1) Cliquer sur l’onglet ‘Couche’ situé en haut à gauche; <br>
2) Cliquer sur ‘Ajouter une couche’ ensuite ‘Ajouter une couche raster…’; <br>
3) Ce menu apparaît: <br>

![Figure 1](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/menu%20ajout.PNG)
**Figure 1 - Représente l'ajout de MNT et MNP à partir de QGIS**<br>

---
<h2 align="center">Commençons avec le MNT</h2>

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

Cette symbologie, simulant des courbes de niveau, permet à l’interprète de rapidement identifier les changements brusques d’élévation. Ces changements sont représentés par une succession de plusieurs couleurs sur un court intervalle, visible sur la figure. Dans ces cas précis, on parle de terrasse. La discrimination de ces terrasses permet une première délimitation grossière du lit majeur. On remarque également, en périphérie de la rivière, des zones aux couleurs homogènes. Ces zones ont donc des élévations similaires et sont donc liées au lit majeur.

---
<h2 align="center">Créer une symbologie pour le MNP</h2>

![Figure 4](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/MNP_tableau_symb.PNG)<br>
<b>Figure 4 - Représente la mise en place de la symbologie du MNP<b>

<b>Appliquons une symbologie au MNP pour mieux distinguer les différentes élévations: </b>
1) Faites un clic droit sur la couche raster de 'MNP'<br>
2) Cliquer sur 'Propriétés...'<br>
3) Cliquer sur l'onglet 'Symbologie' situé à gauche<br>
4) Dans l'onglet 'Type de rendu' choisir 'Couleurs à bandes multiples'<br>
5) Cliquer sur 'OK' 

<b>Le résultat devrait s'approcher de celui-ci:</b><br>
![Figure 5](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/TP2_lit_majeur%20(copie)_MNP_symbologie%20(1).png)<br>
<b>Figure 5 - Représente le résultat de la symbologie du MNP<b>

---
<h2 align="center">Superposition des modèles et délimitation du lit majeur</h2>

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

Grâce à cette superposition, il est possible de tracer le lit majeur en passant en mode édition et refaire les mêmes étapes qu'au TD1 en ce qui concerne les aspects techniques pour le traçage. 

<b>Le résultat devrait ressembler à ceci:</b><br>
![Figure 8](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/Resultat%20d%C3%A9limitation%20lit%20majeur.png)<br>
<b>Figure 8 - Résultat de la délimitation du lit majeur (en rouge) sur la zone de test. L’arrière-plan utilisé pour cette figure sont les orthophotos de 2018.</b>




   





