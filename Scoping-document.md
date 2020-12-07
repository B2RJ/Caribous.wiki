# Document de cadrage

## Quel est le problème abordé / à quel besoin répondez vous ?

Le caribou (aussi appelé renne en Europe) est une espèce menacée. Nous souhaitons retranscrire l'évolution des caribous en Colombie Britannique (province du Canada) au cours du temps. Cette évolution est multiple : à la fois spatiale et démographique. Pour ce faire, nous analyserons les données et essaierons d'établir des corrélations, notamment avec l'activité humaine et le réchauffement climatique qui bouleversent les écosystèmes.

## À qui s’adresse la visualisation, quelles tâches seront effectuées au travers de votre projet ?

Bien qu'en priorité destinée aux habitants de Colombie Britannique, la visualisation s'adresse également à toute personne susceptible de vouloir réduire son empreinte écologique. Elle vise ainsi à faire prendre conscience aux utilisateurs, via un exemple local concret, l'impact de l'Homme sur l'environnement.  

Notre visualisation réalisera les tâches suivantes :  
* Identifier des facteurs qui impactent la position des caribous
* Identifier des facteurs qui impactent leur population
* Conclure sur la responsabilité de l'Homme sur l'environnement 

Ces tâches, très générales, seront implicitement liées à notre visualisation. En effet, cette dernière permettra de répondre à des questions plus précises, mais sera combinée avec des explications/interprétations qui nous permettront de mieux comprendre les phénomènes mis en jeu. Ces questions sont les suivantes :  
* Comment évolue la position moyenne des troupeaux de caribou ?
* Quelles zones peuvent être partagées par différents troupeaux ?
* Quelles sont les zones à risque pour les caribous ?
* Comment quantifier l'importance des causes de mortalité non naturelles ?
* Comment évolue la population / reproduction chez les caribous ?
* Quel est l'impact des changements climatiques sur les caribous ?
* … D’autres questions qui surviendront éventuellement au cours du projet

## Sources de données choisies

### Caribou Location Tracking

Il s'agit des principales données (disponibles [ici](https://www.kaggle.com/jessemostipak/caribou-location-tracking)) sur lesquelles s'appuie notre projet. Elles relatent la localisation des caribous en Colombie Britannique, de 1998 à 2016. Celles-ci sont décomposées en deux fichiers CSV :

#### individuals.csv
Ce fichier recense les positions où les caribous ont été pucés ainsi que leur cause de mort. Pour les femelles, il est également indiqué si elles sont enceintes ou non. Pour ce fichier, nous avons peu de données en comparaison avec le nombre de caribous, sur les causes de mortalités. En revanche, l’ajout des caribous ne suit pas la filiation des caribous déjà enregistrés. Les concepteurs de la base de données ajoutent de nouveau caribou dans la base de données par troupeau.

#### locations.csv
Ce fichier recense les positions des caribous de deux manières, plusieurs fois par jour pour certaines espèces, et une fois par mois suivant les années de relevés ; ainsi que l’espèce du caribou suivi. Nous aurons donc tout un traitement à faire sur la séparation des données en fonction des espèces. Ce fichier comporte des données très régulières ce qui permet un tracking précis des caribous permettant de tracer des itinéraires. 

### Climate Change: Earth Surface Temperature Data

Ce dataset (disponible [ici](https://www.kaggle.com/berkeleyearth/climate-change-earth-surface-temperature-data?select=GlobalLandTemperaturesByState.csv)) nous permet d’avoir un référentiel de température pour pouvoir établir un lien entre l’augmentation de la température et le comportement des caribous. 

#### GlobalLandTemperaturesByState.csv
Ce fichier contient le relevé de la température moyenne journalière, ainsi que l’incertitude moyenne pour différents pays (Russie, États-Unis, Inde, Chine, Canada, Brésil, Australie), compris entre le 1er novembre 1943 et le 1er septembre 2013.  
La régularité des informations permet de les lier assez facilement au relevé de position des caribous. En revanche, les données ne prennent pas en compte les biomes de la région. En effet, un autre dataset calcule la hausse de température pour chaque biome de la Colombie Britannique entre 1900 et 2013, cependant ces données ne sont pas adaptées à notre projet. Après de multiples recherches infructueuses, nous avons décidé de garder une seule température moyenne pour l’état, ce qui devrait suffire.

## Travaux importants liés au projet

Il existe plusieurs travaux en lien avec notre sujet, comme ce [rapport]( https://www2.gov.bc.ca/assets/gov/environment/plants-animals-and-ecosystems/wildlife-wildlife-habitat/caribou/science_update_final_from_web_jan_2014.pdf) *Science Update for the South Peace Northern Caribou*. Les données présentes sur la page Kaggle ont contribué à la rédaction de ce rapport. Notre objectif est de rendre plus ludique la lecture des données et du contexte. Ce rapport nous apporte également plus d'informations sur les données géographiques.  
Ce deuxième [rapport](https://www2.gov.bc.ca/assets/gov/environment/research-monitoring-and-reporting/reporting/envreportbc/archived-reports/climate-change/climatechangeindicators-13sept2016_final.pdf) *Indicators of Climate Change for British Columbia, 2016 Update* utilise les données météorologiques de la Colombie-Britannique. Notre objectif est donc de croiser ces données avec les positions géographiques des caribous au fil des années afin de constater un possible lien entre les deux. À nouveau, nous pourrons utiliser le rapport afin d’apporter plus de précision quant au contexte et au texte explicatif des différentes visualisations.  
Pour la visualisation, nous allons nous inspirer de la première visualisation disponible [ici]( https://alaska.usgs.gov/products/data/tracking/tracking.php?groupid=4) et visible ci-dessous. Nous pourrons ainsi montrer les déplacements d’un caribou au fil des saisons. Nous tâcherons d’ajouter une légende à la visualisation afin d’améliorer la lecture.


<p align="center">
  <img src="https://alaska.usgs.gov/products/data/tracking/blueWingedTeal_USGS_ASC_argos/blueWingedTeal_USGS_ASC_argos_all_animals_animation_geo_v13.gif">
</p>

## Organisation

### Moyens de communications

Pour communiquer, nous utiliserons Discord, et nous réaliserons des séances de travail à quatre en peer programming.

### Sessions de travail

Nous travaillerons des demi-journées libres pendant la semaine, et surtout pendant les vacances de Noël. De plus, comme notre projet en Data Mining s’appuie sur les mêmes données, nous prendrons également le temps de développer les points propres à ce projet-ci.

### Rôles

Comme nous avons l’habitude de travailler en peer programming dans les nombreux projets que nous avons réalisés jusqu’à maintenant, nous utiliserons l’extension **Live Share** de **Visual Studio Code** ainsi qu’un **serveur node.js**, permettant à chacun de visualiser en temps réel l’avancée du projet sur son navigateur web. Nos commits sur le github ne seront donc pas représentatifs de la participation de chacun, étant donné que nous éditerons en même temps le même document.

## Scan des esquisses finales
Nos esquisses finales sont disponibles [ici](https://github.com/B2RJ/Data-Visualization-Anthropocene/wiki/Finals-Sketches).
