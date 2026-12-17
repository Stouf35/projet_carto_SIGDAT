# projet_carto_SIGDAT
*En cours*

Projet cartographique dans le cadre de la licence professionnelle Cartographie, Topographie et SIG à l'université de Caen.
Celui-ci s'articule de la sorte : 
- présentation, localisation de la ville de rennes
- densité de population dans les IRIS composants la ville de rennes
- pourcentage de parcs dans chaque IRIS de la ville
- évolution diachronique des paysages dans un quartier rennais (prairies St Martin / Champeaux / Beauregard)
- Webmapping

## Outils
- QGIS
- Services en lignes flux WMS, WFS, WMTS ou tuiles XYZ, remonter le temps, données libres, OSM
- Fond de carte : OpenStreetMap, positron
 
## Avancement
- Étape 1 : Mise en place et architecture du projet
	/data
		/densité
			IRIS.xlsx
			IRIS_Rennes_population.gpkg
		/évolution diachronique
  			/images
		/localisation
			communes_FR.gpkg
			département_FR.gpkg
			region_FR.gpkg
		/parcs
			Rennes_Parcs.gpkg
		/webmapping
		données.xlsx
	/rendus
		/pdf
			Densité par IRIS.pdf
			01_Localisation.qpt
			02_densité.qpt
  			03_parcs.qpt
			Charte graphique.txt
	/QGIS
		rennes.qgz
	/sources
		sources.md
	
- Étape 2 : Localisation de Rennes : de la France à la Bretagne
	- Mise en place d'un fond de carte OSM
	- Récupération de la couche du découpage des communes de France
	- filtrage sur la commune de rennes
	- Création d'une première mise en page dans QGIS 
		- Localisation de la ville de Rennes à trois échelles :
			- 1) localisation de Rennes à l'échelle régionale/départementale à gauche avec un médaillon représentant 2) la zone sur la france métropolitaine
			- 3) Limites communales de Rennes
	- Fond de carte OSM niveau 3 représentant les zones rurales / agricoles / hydrologiques / artificialisés
	Analyse : Selon les échalles, est mis en évidence le réseau routier (france métropolitaine), un territoire principalement rural (région) et une zone très urbanisée (échelle communale)
	-![Localisation de Rennes](rendus/Localisation_de_Rennes_-_de_la_France_à_la_Bretagne.png)
	
- Étape 3 : Récupération des données sur les IRIS : contours à grande échelle et population
	- Données de population des IRIS en 2023 téléchargées sur le site de l'INSÉE
	- Contours des IRIS récupérés sur cartes.gouv
	- Incorporation des deux données dans QGIS
	- Vérifications que les code_géographiques (INSÉE) correspondent aux code_iris (contours)
	- Éxécution de la jointure dans QGIS selon ces champs
	- Création d'un champ superficie en attribuant pour valeurs : $area / 1000000 (aire en km²)
	- (Merci l'IA :) Récupération du champ créé par jointure impossible (population d'un iris) donc nouvelle jointure avec l'outil "Joindre les attributs par valeur de champ" de manière à créer une nouvelle couche géopackage, et pouvoir récupérer la population pour chaque IRIS puis calculer la densité = population / superficie
	- Affichage de cette statistique via une carte coroplèthe
	- Stilisation de cette affichage : nombre de classe : 5, du blanc au rouge, l'échelle logarithmique semble la plus pertinente pour définir l'étendue des classes.
	-![Densité de population par IRIS](rendus/Densité_de_population_par_IRIS.png)
	
- Étape 4 : 
	- Récupération de la couches des IRIS à grande échelle
	- Filtrage de ceux se situant sur le territoire rennais (code INSÉE = 35238)
	- Téléchargement via OSM des parcs de la ville de Rennes : leisure = park
	- Création de l'intersection de ces deux couches : la couche des parcs découpée par les IRIS
	- Utilisation de l'outil "statistiques par catégories" pour calculer la somme des surfaces de parc par IRIS
	- Jointure du champ sum calculé à la couche des IRIS
	- Création d'un champ de densité des surfaces de parc par IRIS (en pourcentage) = 100 * surfaceDesParcs / surfaceDeLIris
	- Mise en page de ce rendu dans une mise en page
	-![Densité de parcs par IRIS](rendus/Densité_de_parc_parcs_IRIS.png)		
				
- Étape 5 :
	- Récupération de plusieurs photos historiques de trois zones à Rennes : Les prairies Saint-Martin, Atalante champeaux et Beauregard
	- Ma préférence va sur les prairies Saint Martin avec la renaturation de ces prairies mais aussi de l'artificialisation des sols.
	- Les photos de 1982 sont nettes et définies, mais il faut en assembler 3 pour obtenir une zone assez grande. Les assemblages ne me conviennent pas et je jette l'éponge malgré bon nombre de points de contrôle.
	- Je ne choisi pas Beauregard non plus, une zone de traveaux me dérange et j'opte donc pour la zone d'Atalante champeaux, photos de 1987.
	- téléchargement des styles de l'OCS GE pour les appliquer aux zones numérisées.
	- Numérisation des surfaces de la zone (polygones) puis des routes (polylignes) en leur attribuant les styles de l'OCS GE pou les zones (vérifications, corrections, regroupement).	
	- Numérisation de l'orthophoto de 2021 avec la même zone tampon.
	- Travail chronophage, mais travail de numérisation terminé pour 2021 (vérification, correction et regrouppement).
	- Stylisation avec les styles de l'OCS GE.
	- Ajouts et calculs des champs de surface pour les zones et de longueur pour les linéaires
	- Mises en page des rendus (photos / linéaires / occupations des sols)
	- Mises en page des rendus (photos / linéaires / occupations des sols).

	### Évolution paysagère sur la zone Atalante Champeaux (1987-2021)

<p align="center">
  <img src="./rendus/MOS_Photos_aeriennes.png" width="240" alt="Photographies">
  <img src="./rendus/MOS_NumérisationLinéaires.png" width="240" alt="Linéaires">
  <img src="./rendus/MOS_NumérisationSurfaces.png" width="240" alt="Occupation des sols">
</p>

- Étape 6 : Webmapping