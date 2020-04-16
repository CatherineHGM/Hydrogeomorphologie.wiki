### Espace de mobilité

L’espace de mobilité de la rivière est une information d’importance pour être en mesure d’effectuer un aménagement du territoire cohérent avec la mobilité du cours d’eau. Cet espace représente l’emplacement occupé par le lit mineur de la rivière dans le temps. Pour ce faire, un historique de la mobilité doit être fait ce qui permettra d’identifier l’espace de mobilité et faire des projections sur les zones susceptibles aux mouvements dans le futur (Choné, 2013). La méthodologie se résume en cinq étapes :<br>
(1) Choisir les données à utiliser pour l’historique (ces données devront être standardisées), <br> 
(2) Vectoriser le lit mineur sur plusieurs années, <br>
(3) Diviser la rivière en tronçons et valider par l’indice de Brice, <br> 
(4) Tracer l’axe principal des méandres, <br>
(5) Déterminer l’espace de mobilité de la rivière.

### Données utilisées

Comme la méthode HGM se base sur une approche historique, la photographie aérienne constitue un moyen technique d’acquisition de données de choix. La photographie aérienne étant disponible et répandue depuis le milieu du 20e siècle, elle donne généralement accès à une résolution temporelle intéressante tout en offrant la possibilité de l’interprétation stéréoscopique (Lelièvre et al., 2008). La photographie aérienne est principalement utilisée pour identifier l’espace de liberté. Cet espace représente les zones à risque d’érosion par la rivière (Choné, 2013). Une superposition de photographies aériennes historiques est faite dans un logiciel de SIG afin d’observer, entre autres, le mouvement du chenal, sa largeur, la surface érodée, le taux d’érosion et la direction du mouvement (Demers, 2017). Selon Choné (2013), une couverture historique minimale de 50 ans permet d’obtenir de bons résultats. La plus vieille couverture de photographies aériennes disponible pour le territoire étudier datait de 1945. La plus récente, sous forme d’orthophotographies, datait de 2018. La couverture historique totale sera donc de 73 ans.

La première étape de détermination de l’espace de mobilité est réalisée à l’aide du logiciel QGIS. Il suffit de sélectionner les photos aériennes de 1945 et 2018 pour arriver à notre fin. On procède, dans un premier temps, pour celles qui ne le sont pas, à la numérisation des photographies aériennes. Comme Choné (2013) le précise, il est important d’obtenir des valeurs de résolution autour des 0.70m/pixel pour rejoindre d’autres auteurs utilisant les mêmes procédés. En se servant du logiciel Qgis, on procède au géoréférencement des photos aériennes tout en prenant soin de prendre plusieurs points de contrôle pour une erreur qui soit la plus basse possible. Tel que préconisé dans Choné (2013), il s’agit d’avoir une erreur inférieure à 4 mètres. Il s’agit ensuite de vectoriser tout le lit de la rivière à travers les années sélectionnées. L’échelle de visualisation utilisée pour cette tâche est comprise dans l’intervalle 1 : 800 à 1 : 1500 comme proposé par Choné (2013). Dans le cas où la végétation recouvre une des berges, la position de la berge sera estimée en regardant la position de la berge en amont et en aval de cette section. Également proposé par Choné (2013), si les deux berges ne peuvent être distinguées à cause d’une végétation trop importante, le centre du chenal est représenté par une ligne simple. Cependant, le fait que la rivière présente des espaces où la mobilité est très variable, il devient impératif d’utiliser les photos aériennes de 1979 et 2007 pour mieux cerner le changement à travers les années. Ensuite, il faut procéder à une division de la rivière en plusieurs tronçons homogènes en utilisant la dernière année de vectorisation (2018). Ces tronçons homogènes sont divisés en se basant sur l’indice de Brice lorsque le changement de configuration du chenal ne suffit pas:<br>
![](https://github.com/Tarekhydro/Hydrogeomorphologie/blob/master/image/indice%20de%20brice.PNG)

_Figure 1 - Photos tirés du cours de bassin versant (GEO457)_

Il est aussi possible d'utiliser un modèle numérique de pente quand les paramètres précédents ne suffisent pas à diviser la rivière. Une fois ces changements prises en compte, il est possible de tracer l’axe principal des méandres. C’est à partir de cet axe qu’il est possible par la suite de déterminer la mobilité de la rivière. À partir de l’axe principal des méandres, on doit calculer la distance qui le sépare du point maximum que la rivière à atteint à travers les années. Par-delà la mesure de la distance obtenue avec l’axe principal des méandres, il faut ajouter 5 mètres pour prendre en compte l’erreur dû au géoréférencement (Parish, 2004). L'espace de mobilité peut alors être tracé.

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