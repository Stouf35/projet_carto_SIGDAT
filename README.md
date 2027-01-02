# projet_carto_SIGDAT

- [Rapport complet](rapport.md)
- Un webmapping a été réalisé sur ce projet, il est consultable à l'adresse : https://stouf35.github.io/webmapping_rennes/

Projet cartographique dans le cadre de la licence professionnelle Cartographie, Topographie et SIG à l'université de Caen.
Celui-ci s'articule de la sorte : 
- localisationlisation et présentation de la ville de Rennes
- densité de population dans les IRIS composants la ville de Rennes
- pourcentage de surface de parcs dans chaque IRIS de la ville
- évolution diachronique des paysages dans un quartier rennais (Quartier : Atalante Champeaux, à l'ouest)
- Webmapping

## Outils
- QGIS
- Services en lignes flux WMS, WFS, WMTS ou tuiles XYZ (BD_ORTHO, BD_TOPO)
- Données libres : Rennes métropole, INSEE, remonter le temps, OSM
- Fond de carte : positron
 
## Architecture

```text
├── data
|	├── densité
|	│   ├── couche_commune.gpkg
|	│   ├── IRIS.xlsx
|	│   └── IRIS_Rennes_population.gpkg
|	├── évolution diachronique
|	│   ├── Linéaires/
|	│   ├── photo/
|	│   ├── Surfaces/
|	│	└── ...
|	├── localisation
|	│   ├── AménagementsCyclables/
|	│   ├── RéseauSNCF
|	│   ├── RéseauSTAR
|	│	└── ...
|	└── parcs
|	    └── ...
├── QGIS
│   └── rennes.qgz
├── rendus
│   ├── Densité_de_population_par_IRIS.png
│   ├── Présentation_de_Rennes.png
│   ├── Densité_de_parc_par_IRIS.png
│   ├── Évolution_des_surfaces
│   ├── Répartition_de_l'occupation_du_sol.png
│   ├── Longueurs_d'aménagements.png
│   ├── LocalisationRennes_France_Bretagne.png
│   ├── MOS_Modes_d'occupation_du_sol.png
│   ├── MOS_Photographies.png
│   ├── Stats_pop.png
│   ├── Histogramme_Dpop.png
│   ├── Histogramme_DsurfaceParc.png
│   ├── MOS_NumerisationLineaires.png
│   ├── MOS_NumérisationSurfaces.png
│   ├── graphs.ods
│   ├── Charte graphique.txt
│   ├── Graphiques.odg
│   └── pdf
│       ├── Densité_parcs.pdf
│       ├── Densité_pop.pdf
│       ├── Graphiques.pdf
│       ├── Localisation_de_Rennes-De_la_France_à_la_Bretagne.pdf
│       ├── MOS.pdf
│       ├── MOS_NumérisationLinéaires.pdf
│       ├── MOS_NumérisationSurfaces.pdf
│       ├── MOS_Orthophotographies.pdf
│       └── Présentation_de_Rennes.pdf
├── sources
│   └── sources.md
├── .gitignore 
├── License
├── rapport.md
├── rapport.pdf
├── README.pdf
└── UE_SIG_CARTO-Devoir_Maison.pdf
```

## Avancement
- Étape 1 : Mise en place et architecture du projet
	
- Étape 2 : Localisation de Rennes : de la France à la Bretagne
	- Mise en place d'un fond de carte ESRI gris
	- Récupération de la couche du découpage des communes de France
	- filtrage sur la commune de rennes
	- Création d'une première mise en page dans QGIS 
		- Localisation de la ville de Rennes à trois échelles :
			- 1) localisation de la Bretagne en france dans un médaillon en haut à gauche
			- 2) Localisation de la Bretagne au sein de l'ouest de la France. Ses départements, ses préfectures et les préfectures alentours
		-![Localisation de Rennes](rendus/LocalisationRennes_France_Bretagne.png)	
			- 3) Au départ au sein de la même page, finalement sur une seconde page, la ville des Rennes : ses axes de transport principaux et ses éléments structurants
		-![Présentation de Rennes](rendus/Présentation_de_Rennes.png)
	
- Étape 3 : Densité de population par IRIS
	- Récupération des données sur les IRIS : contours à grande échelle et population
	- Données de population des IRIS en 2023 téléchargées sur le site de l'INSÉE
	- Contours des IRIS récupérés sur la BD TOPO
	- Importation des deux données dans QGIS
	- Vérifications que les code_géographiques (INSÉE) correspondent aux code_iris (contours)
	- Éxécution de la jointure dans QGIS selon ces champs
	- Création d'un champ superficie en attribuant pour valeur : $area / 1000000 (aire en km²)
	- (Merci l'IA :) Récupération du champ créé par jointure impossible (population d'un iris) donc nouvelle jointure avec l'outil "Joindre les attributs par valeur de champ" de manière à créer une nouvelle couche géopackage, et pouvoir récupérer la population pour chaque IRIS puis calculer la densité = population / superficie
	- Affichage de cette statistique avec une carte coroplèthe
	- Stilisation de cette affichage : nombre de classe : 5, du blanc au rouge, l'échelle logarithmique semble la plus pertinente pour apprécier les faibles valeurs et offre des seuils clairs.
	-![Densité de population par IRIS](rendus/Densité_de_population_par_IRIS.png)
	
- Étape 4 : Densité de surface de parc par IRIS
	- Récupération de la couches des IRIS à grande échelle
	- Filtrage de ceux se situant sur le territoire rennais (code INSÉE = 35238)
	- Téléchargement via OSM des parcs de la ville de Rennes : leisure = park
	- Création de l'intersection de ces deux couches : la couche des parcs découpée par les IRIS
	- Utilisation de l'outil "statistiques par catégories" pour calculer la somme des surfaces de parc par IRIS
	- Jointure du champ sum calculé à la couche des IRIS
	- Création d'un champ de densité des surfaces de parc par IRIS (en pourcentage) = 100 * surfaceDesParcs / surfaceDeLIris
	- Mise en page de ce rendu dans une mise en page
	-![Densité de parcs par IRIS](rendus/Densité_de_parc_par_IRIS.png)		
				
- Étape 5 : Évolution diahronique d'un quartier de la ville de Rennes
	- Récupération de plusieurs photos historiques de trois zones à Rennes : Les prairies Saint-Martin, Atalante champeaux et Beauregard
	- Ma préférence va sur les prairies Saint Martin avec la renaturation de ces prairies mais aussi de l'artificialisation des sols.
	- Les photos de 1982 sont nettes et définies, mais il faut en assembler 3 pour obtenir une zone assez grande. Les assemblages ne me conviennent pas et je jette l'éponge malgré bon nombre de points de contrôle.
	- Je ne choisi pas Beauregard non plus, une zone de traveaux me dérange et j'opte donc pour la zone d'Atalante champeaux, photos de 1987.
	- téléchargement des styles de l'OCS GE pour les appliquer aux zones numérisées.
	- Numérisation des surfaces de la zone (polygones) puis des routes (polylignes) en leur attribuant les styles de l'OCS GE pou les zones (vérifications, corrections, regroupement).	
	- Numérisation de l'orthophoto de 2021 avec la même zone tampon.
	- Travail chronophage, mais travail de numérisation terminé pour 2021 (vérification, correction et regrouppement).
	- Stylisation avec les styles de l'OCS GE.
	- Ajouts et calculs d'un champs de surface pour les zones et un champ de longueur pour les linéaires.
	- Mises en page des rendus (photos / linéaires / occupations des sols).
	
	### Évolution paysagère sur la zone Atalante Champeaux (1987-2021)

<p align="center">
  <img src="./rendus/MOS_Photographies.png" width="240" alt="Photographies">
  <img src="./rendus/MOS_NumerisationLineaires.png" width="240" alt="Linéaires">
  <img src="./rendus/MOS_NumerisationSurfaces.png" width="240" alt="Occupation des sols">
</p>

	- 31/12 Harmonisation des mises en page.

- Étape 6 : Webmapping
	- Téléchargement de l'extension QGIS2WEB
	- Copie du projet pour en faire un moins "lourd"
	- Travaille des couches de bus sur trois niveaux pour que ce ne soit pas trop lourd (ouest / première couronne / ville) et des pistes/bandes cyclables pour les ajouter au webmapping
	- Organisation / Hierarchisation des couches (modifications de symbologies (pas de motif), paramétrage des symboles svg...)
	- Paramétrage du webmapping dans qgis2web avec les visibilités initiales et les popups
	- Export du webmapping et commit de celui-ci sur mon github pour en faire une page :
	https://stouf35.github.io/webmapping_rennes/
	
	