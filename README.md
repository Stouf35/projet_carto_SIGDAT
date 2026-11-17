# projet_carto_SIGDAT
*En construction*

Projet cartographique en cours dans le cadre de la licence professionnelle Cartographie, Topographie et SIG à l'université de Caen.
Celui-ci s'articule de la sorte : 
- présentation, localisation de la ville de rennes
- densité de population dans les IRIS composants la ville de rennes
- pourcentage de parcs dans chaque IRIS de la ville
- évolution diachronique des paysages dans le quartier de Beauregard
- Webmapping

## Outils
- QGIS
- Services en lignes WMS, WFS, WMTS, tuiles XYZ
- Fond de carte : OpenStreetMap, positron
 
## Avancement
- Étape 1 : Mise en place et architecture du projet
	/data
		/densité
			IRIS.xlsx
			IRIS_Rennes_population.gpkg
		/évolution diachronique
		/localisation
			communes_FR.gpkg
			département_FR.gpkg
			region_FR.gpkg
		/parcs
			Rennes_Parcs.gpkg
		/wabmapping
		données.xlsx
	/rendus
		/pdf
			Densité par IRIS.pdf
		01_Localisation.qpt
		02_densité.qpt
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
	-![Densité de parcs par IRIS](rendus/Densité_de_population_par_IRIS_parcs_par_IRIS.png)
	
	
	
*Prochaine étape, récupérer / construire la couche des parcs de la ville de Rennes et bosser sur celle-ci*
*Note : le fond osm niveau 3 ne s'associe pas bien avec cette carte coroplèthe / afficher les noms des communes voisines ?*			
				
				
