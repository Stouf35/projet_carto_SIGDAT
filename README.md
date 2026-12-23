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
	- Récupération de la couche du découpage des communes de France (flux wfs BDTOPO)
	- filtrage sur la commune de rennes
	- Création d'une première mise en page dans QGIS 
		- Localisation de la ville de Rennes à trois échelles :
			- 1) localisation de Rennes à l'échelle régionale/départementale à gauche avec un médaillon représentant 2) la zone sur la france métropolitaine
			- 3) Limites communales de Rennes
	- Fond de carte OSM niveau 3 représentant les zones rurales / agricoles / hydrologiques / artificialisés
	Analyse : Selon les échalles, est mis en évidence le réseau routier (france métropolitaine), un territoire principalement rural (région) et une zone très urbanisée (échelle communale)
	-![Localisation de Rennes](rendus/Localisation_de_Rennes_-_de_la_France_à_la_Bretagne.png)
	
- Étape 3 : Densité de population par IRIS
	- Récupération des données sur les IRIS : contours à grande échelle et population (cartes.gouv.fr et INSÉE)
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
	
 - Étape 4 : Pourcentage de parcs dans chaque IRIS
	- Récupération de la couches des IRIS à grande échelle (cartes.gouv.fr)
	- Filtrage de ceux se situant sur le territoire rennais (code INSÉE = 35238)
	- Téléchargement via OSM des parcs de la ville de Rennes : leisure = park
	- Création de l'intersection de ces deux couches : la couche des parcs découpée par les IRIS
	- Utilisation de l'outil "statistiques par catégories" pour calculer la somme des surfaces de parc par IRIS
	- Jointure du champ sum calculé à la couche des IRIS
	- Création d'un champ de densité des surfaces de parc par IRIS (en pourcentage) = 100 * surfaceDesParcs / surfaceDeLIris
	- Mise en page de ce rendu dans une mise en page
	-![Densité de parcs par IRIS](rendus/Densité_de_parc_parcs_IRIS.png)	

 - Étape 5 : Évolution diachronique des paysages de la commune
	- Téléchargements de plusieurs images sur le site de l'IGN "remonter le temps" (parairies St Martin (82 ou 87); parc de Beauregard (86); zone atalante champeaux (86)) des années 80 aux années 2000
	- Récupération des orthophotos de rennes métropole sur leur plateforme (précisiopn 5cm).
	- Parmi les 3 zones récupérées sur remonter le temps, chacunes leurs spécificités :
		- Prairies Saint-martin : zone diverse entre artificialisation et renaturation, le tout traversé par un canal. La précision des orthophotos anciennes amène cependant à devoir les assembler et ce travail est compliqué.
		- Beauregard : artificialisation importante sur cette zone (logements et parcs), prolongement de la rocade, Toujours des terres agricoles (extérieures à la rocade) et une ferme à l'intérieur de la rocade. Une zone en travaux me freine cependant à choisir cette zone. 
		- Atalante Champeaux : Grosse artificialisation sur cette zone proche de la rocade. Un technopôle est apparu à la place de terrains agricoles.
		- Au vu des contraintes sur les deux premières zones, mon choix se porte sur la zone d'Atalante Champeaux, à l'ouest de la ville.
		- Je choisi la nomenclature "couverture" de l'OCS GE : il est possible de la simpléfier pour ne garder que des classes parlantes et elle considère la perméabilité du sol parmi les surfaces anthropisées.
		- Pour la photo historique de 1986, numérisation à la main, vérification des géométries, réparation de celles-ci avec l'outil mais aussi "à la main" puis classifiction de ces polygones selon 6 classes de l'OCS GE :
			- Zones imperméables bâties / Zones imperméables non bâties / Zones à métériaux minéraux / Zones à matériaux composites / Formations herbacées / Terres arables
		- Regroupement de ces zones par classe, téléchargement des style des l'OCS GE et application de ceux-ci sur la zone.
		- Numérisation sur une couche de polylignes des routes de la même zone.
		- Nouvelle couche de polygones et numérisation de la même zone en 2021 avec l'orthophoto de rennes métropole.
		- 
		
		
		
		
		- Géoréférencement des images de remonter le temps :
		_____________________________________
		|	| Lieux			| Résidu moyen	|
		|1	| Prairies SO 137	| 1.08 / 5		|
		|2  | Prairies NE 0158	| 6.26 / 5  			|		
		|3	| Prairies SO 0159	| 1.16 / 5				|
		|4	| Prairies SE 138	| 1.43 / 5		|
		|5	| Beauregard 1987			|	0.6				|
		|6	| Prairies 1987				|	1.4				|
		|7  | Beaureard 1991			|	2.3				|
		|8	| Champeaux 1998			|	0.5				|
		|9	| Prairies 1987				|	2.2				|
		|___________________________________________________|
	- Les Orthophotos 2025 récupérées grace au flux sont déjà géoréférencées
	- Création d'une couche temporaire de type point au centre de la zone à étudier
	- L'orthophoto actuelle n'est pas assez grande, celle de 1982 non plus
	- Téléchargement de 4 orthophotos actuelle et d'une orthophoto de 1987 couvrant suffisament les prairies Saint Martin
		
	
				
				
