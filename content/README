
# Projet – Évolution de la surface des glaciers du Valais (2010–2023)

## Présentation du README

Ce README présente les différentes étapes de réalisation du projet, depuis la préparation des données géographiques dans QGIS jusqu'à leur analyse et leur modélisation avec Python. Il décrit les traitements effectués, les données utilisées et les résultats produits, afin de permettre à toute personne de comprendre et de reproduire la démarche suivie.

## Présentation des étapes dans QGIS

Cette partie décrit les traitements réalisés dans QGIS pour extraire les données du canton du Valais, préparer les variables topographiques et comparer les surfaces glaciaires entre 2010 et 2023.

### Données sources

Les traitements reposent sur quatre jeux de données géographiques.

**1. Inventaire glaciaire 2010**
- Nom : Swiss Glacier Inventory 2010 (SGI2010)
- Producteur : GLAMOS / Université de Fribourg
- Type : vecteur (polygones)
- Lien : https://doi.glamos.ch/data/inventory/inventory_sgi2010_r2010.zip
- Date de consultation : 03.11.2026
- Système de coordonnées : CH1903+ / LV95 (EPSG:2056)
- Résolution / échelle : non applicable (données vectorielles)
- Licence : Creative Commons Attribution 4.0 International (CC BY 4.0)
- Rôle dans le projet : variable d'entrée et référence pour le calcul de la superficie initiale (2010)

**2. Inventaire glaciaire 2023**
- Nom : Swiss Glacier Inventory 2023 (SGI2023, version 2026)
- Producteur : GLAMOS / ETH Zurich / Universités de Fribourg et Zurich
- Type : vecteur (polygones)
- Lien : https://doi.glamos.ch/data/inventory/inventory_sgi2023_r2026.zip
- Date de consultation : 03.11.2026
- Système de coordonnées : CH1903+ / LV95 (EPSG:2056)
- Résolution / échelle : non applicable (données vectorielles)
- Licence : Creative Commons Attribution 4.0 International (CC BY 4.0)
- Rôle dans le projet : variable d'entrée pour le calcul de la superficie finale (2023) et de la perte relative de surface

**3. Modèle numérique de terrain**
- Nom : swissALTI3D
- Producteur : swisstopo
- Type : raster (GeoTIFF)
- Lien : https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissalti3d
- Date de consultation : 03.11.2026
- Système de coordonnées : CH1903+ / LV95 (EPSG:2056)
- Résolution : 10 m
- Licence : Open Government Data (OGD) - utilisation libre, mention de la source obligatoire
- Rôle dans le projet : variable d'entrée pour l'extraction de l'altitude moyenne et le calcul des rasters de pente et d'exposition, utilisées comme variables explicatives dans l'analyse
- Cette couche ne fait pas partie du dossiers rendu puisqu'elle est trop volumineuse!!!

**4. Limites administratives**
- Nom : swissBOUNDARIES3D – couche des cantons
- Producteur : swisstopo
- Type : vecteur (polygone)
- Lien : https://ogd.swisstopo.admin.ch/ch.swisstopo.swissboundaries3d?lang=fr
- Date de consultation : 03.11.2026
- Système de coordonnées : CH1903+ / LV95 (EPSG:2056)
- Résolution / échelle : non applicable (données vectorielles)
- Licence : Open Government Data (OGD) - utilisation libre, mention de la source obligatoire
- Rôle dans le projet : variable d'entrée pour la sélection spatiale des glaciers et pour l'habillage cartographique

### Étapes de géotraitement dans QGIS

Le modeleur QGIS a été utilisé pour préparer les données géographiques, extraire les caractéristiques topographiques des glaciers et calculer leur évolution de surface entre 2010 et 2023. Les onze étapes ci-dessous forment une chaîne continue, chacune s'appuyant sur le résultat de la précédente.

#### 1. Extraction du canton du Valais

- **Couche d'entrée :** `swissBOUNDARIES3D`
- **Opération :** extraction de l'entité correspondant au canton du Valais à l'aide de l'expression `"name" = 'Valais'`
- **Couche de sortie :** `results_limites_VS`

Cette couche définit les limites géographiques de la zone d'étude et sert de base à toutes les étapes de découpage suivantes.

#### 2. Découpage des inventaires glaciaires

- **Couches d'entrée :**
  - `SGI_2010`
  - `SGI_2023`
  - `results_limites_VS`
- **Opération :** découpage des deux inventaires glaciaires à l'aide des limites du canton du Valais
- **Couches de sortie :**
  - `results_Glacier_2010_VS`
  - `results_Glaciers_2023_VS`

Les deux inventaires sont ainsi restreints à la zone d'étude, ce qui évite de traiter des glaciers situés hors du Valais.

#### 3. Découpage du modèle numérique de terrain

- **Couches d'entrée :**
  - `swissALTI3D`
  - `results_limites_VS`
- **Opération :** découpage du raster swissALTI3D selon les limites du canton du Valais
- **Couche de sortie :** `temp_MNT_VS`

Le modèle numérique de terrain est ainsi réduit à la zone d'étude, ce qui facilite les calculs topographiques suivants.

#### 4. Calcul de l'altitude moyenne des glaciers

- **Couches d'entrée :**
  - `results_Glacier_2010_VS`
  - `temp_MNT_VS`
- **Opération :** calcul de la statistique zonale de moyenne (bande 1 du raster) pour chaque polygone glaciaire
- **Couche de sortie :** `temp_GlacierVS_2010_altitude`

La valeur obtenue est enregistrée dans le champ `alt_mean`, qui servira de variable explicative dans l'analyse.

#### 5. Calcul de la pente du terrain

- **Couche d'entrée :** `temp_MNT_VS`
- **Opération :** calcul de la pente à partir du modèle numérique de terrain avec l'outil GDAL ; le résultat est exprimé en degrés
- **Couche de sortie :** `results_MNT_VS_pente`

Cette couche raster représente la pente du terrain sur l'ensemble de la zone d'étude.

#### 6. Regroupement des entités glaciaires

- **Couche d'entrée :** `temp_GlacierVS_2010_altitude`
- **Opération :** regroupement des entités selon le champ `Parent1973`, afin de réunir les fragments appartenant à un même glacier historique. Les attributs sont agrégés comme suit :
  - `SGI` : première valeur
  - `Shape_Area` : somme des surfaces
  - `Parent1973` : première valeur
  - `alt_mean` : médiane
- **Couche de sortie :** `temp_GlacierVS_2010_agg`

Cette étape permet de travailler à l'échelle des glaciers regroupés plutôt qu'à celle de chaque fragment cartographié séparément.

#### 7. Calcul de la pente moyenne des glaciers

- **Couches d'entrée :**
  - `temp_GlacierVS_2010_agg`
  - `results_MNT_VS_pente`
- **Opération :** calcul de la moyenne zonale de la pente pour chaque glacier
- **Couche de sortie :** `temp_glaciers_2010_pente`

La valeur obtenue est enregistrée dans le champ `pente_mean`.

#### 8. Calcul de l'exposition du terrain

- **Couche d'entrée :** `temp_MNT_VS`
- **Opération :** calcul de l'exposition (aspect) à partir du modèle numérique de terrain avec l'outil GDAL
- **Couche de sortie :** `temp_MNT_VS_Aspect`

Le raster obtenu indique l'orientation des versants, exprimée en degrés.

#### 9. Calcul de l'exposition moyenne des glaciers

- **Couches d'entrée :**
  - `temp_glaciers_2010_pente`
  - `temp_MNT_VS_Aspect`
- **Opération :** calcul de la moyenne zonale de l'exposition pour chaque glacier
- **Couche de sortie :** `temp_glaciers_2010_aspect`

La valeur obtenue est enregistrée dans le champ `aspect_mean`.

#### 10. Jointure des inventaires glaciaires

- **Couches d'entrée :**
  - `temp_glaciers_2010_aspect`
  - `results_Glaciers_2023_VS`
- **Opération :** jointure des attributs des deux inventaires à partir des identifiants `SGI` (2010) et `sgi-id` (2023). Les entités sans correspondance ne sont pas automatiquement supprimées par le traitement
- **Couche de sortie :** `temp_comparaison_glaciers`

Cette étape réunit dans une même couche les caractéristiques topographiques de 2010 et les surfaces glaciaires de 2023. Le traitement des correspondances manquantes entre les deux inventaires est effectué ensuite dans le notebook Python (voir §4.2 du notebook).

#### 11. Calcul de la perte de surface

- **Couche d'entrée :** `temp_comparaison_glaciers`
- **Opération :** création du champ `perte_pct`, calculé à partir de la surface de 2010 (`Shape_Area`, convertie en km²) et de la surface de 2023 (`area_km2`)

Formule utilisée :

$$
perte\_pct = \frac{S_{2010} - S_{2023}}{S_{2010}} \times 100
$$

- **Couche de sortie :** `input_glaciers_regression`

Une valeur positive indique une perte de surface, une valeur négative une augmentation de surface. Cette couche constitue le point de départ des traitements effectués dans le notebook Python.

Cette seconde partie complète ainsi le travail réalisé dans QGIS en apportant une interprétation statistique des évolutions glaciaires et en produisant des résultats réutilisables dans l'environnement SIG.

## Présentation des étapes dans Python

Cette partie présente les traitements et analyses réalisés avec Python à partir des données géographiques préparées dans QGIS. L'objectif est d'étudier l'évolution des surfaces glaciaires du Valais entre 2010 et 2023 en explorant les relations entre les caractéristiques topographiques des glaciers et leur perte relative de surface.

Les analyses sont réalisées dans **Google Colab**, à l'aide de bibliothèques spécialisées dans le traitement des données, l'analyse statistique, la visualisation et la modélisation.

### 1. Configuration de l'environnement

Le notebook est développé dans Google Colab et s'appuie sur plusieurs bibliothèques Python :

- `Pandas` : manipulation et organisation des données tabulaires.
- `NumPy` : calculs numériques et transformations mathématiques.
- `GeoPandas` : lecture, manipulation et analyse des données géographiques vectorielles.
- `Matplotlib` et `Seaborn` : création des graphiques et visualisations.
- `Scikit-learn` : séparation des données, entraînement et évaluation des modèles de régression.
- `SciPy` : calcul de certaines statistiques, notamment les corrélations.
- `sqlite3` : inventaire des couches disponibles dans le GeoPackage.

Une graine aléatoire (`SEED = 42`) est fixée dès le départ afin de garantir la reproductibilité des résultats à chaque exécution du notebook.

Les données du projet sont stockées dans un GeoPackage unique, `Projet_Glaciers_Valais.gpkg`, qui regroupe les couches sources, les couches intermédiaires et les résultats des traitements réalisés dans QGIS. Il est accessible via Google Drive, les chemins d'accès étant définis de façon relative afin que le notebook reste exécutable sans modification sur une autre machine.

### 2. Chargement et présentation des données

La première étape consiste à charger le GeoPackage et à inventorier les couches géographiques qu'il contient.

La couche `input_glaciers_regression`, produite à l'issue des traitements dans QGIS, constitue la base de l'analyse Python. Elle regroupe les glaciers retenus pour l'étude, leurs caractéristiques topographiques et leur évolution de surface entre les deux inventaires.

Les variables principales sont les suivantes :

- `SGI` : identifiant du glacier dans l'inventaire de 2010.
- `alt_mean` : altitude moyenne du glacier, en mètres.
- `pente_mean` : pente moyenne du glacier, en degrés.
- `aspect_mean` : orientation moyenne du glacier, en degrés.
- `Shape_Area` : superficie initiale du glacier en 2010, en m².
- `perte_pct` : évolution relative de la superficie entre 2010 et 2023, en pourcentage.

Un premier examen des types de données, des valeurs manquantes et des statistiques descriptives permet de vérifier la structure du jeu de données avant de lancer les analyses.

### 3. Analyse exploratoire des données

L'analyse exploratoire vise à comprendre la distribution des pertes de surface et à examiner les relations éventuelles entre les caractéristiques des glaciers et leur évolution.

#### 3.1 Distribution de la perte de surface

La variable `perte_pct` représente l'évolution relative de la superficie entre 2010 et 2023. Son interprétation repose sur la convention suivante :

- Une valeur positive indique une perte de surface.
- Une valeur négative indique un gain de surface.
- Une valeur nulle indique une superficie inchangée.

Sa distribution est représentée graphiquement afin d'observer la dispersion des évolutions et de repérer les valeurs extrêmes.

#### 3.2 Relations entre les caractéristiques des glaciers et la perte de surface

Plusieurs relations sont étudiées à l'aide de nuages de points et de coefficients de corrélation :

- **Altitude moyenne :** relation entre l'altitude des glaciers et leur perte relative de surface.
- **Pente moyenne :** association éventuelle entre la déclivité du terrain et l'évolution des superficies.
- **Orientation :** différences de perte selon l'exposition des glaciers. Cette variable étant circulaire, son interprétation en degrés reste descriptive.
- **Superficie initiale :** relation entre la taille des glaciers en 2010 et leur perte relative, avec une représentation logarithmique pour tenir compte de la grande diversité des superficies.

Des coefficients de corrélation de Spearman complètent cette analyse afin d'examiner les associations entre les variables explicatives et la perte de surface.

#### 3.3 Analyse spatiale des pertes

Une carte thématique est réalisée avec GeoPandas et Matplotlib afin de représenter la répartition géographique des pertes relatives de surface dans le canton du Valais.

Cette représentation met en évidence les différences régionales entre les secteurs glaciaires et permet de visualiser l'hétérogénéité spatiale des évolutions observées.

### 4. Préparation des données pour la modélisation

Avant l'entraînement des modèles, le jeu de données fait l'objet d'un diagnostic et d'un nettoyage complémentaire.

#### 4.1 Diagnostic des valeurs manquantes

L'examen initial révèle 132 observations sans valeur calculée pour `perte_pct`, ainsi que quelques valeurs manquantes dans les variables topographiques.

Ces observations sont examinées afin de distinguer les problèmes d'appariement entre les inventaires des éventuelles disparitions glaciaires réelles.

#### 4.2 Vérification spatiale des correspondances

Une analyse complémentaire est réalisée à partir des géométries de l'inventaire glaciaire de 2023. Le recouvrement spatial est calculé pour les 132 glaciers ne disposant pas d'une perte de surface renseignée, en croisant leur géométrie de 2010 avec celle de l'inventaire de 2023.

Cette vérification permet de distinguer trois situations :

- **Aucun recouvrement significatif** avec l'inventaire 2023 (108 glaciers) : ces cas correspondent le plus souvent à une disparition réelle du glacier entre 2010 et 2023.
- **Un recouvrement important** avec l'inventaire 2023 (15 glaciers) : une correspondance spatiale existe, mais elle reste insuffisamment fiable pour calculer une perte de surface exploitable.
- **Un recouvrement partiel** avec l'inventaire 2023 (9 glaciers) : la correspondance est encore plus incertaine.

Les 24 glaciers présentant un recouvrement important ou partiel (15 + 9) ne disposent donc pas d'une correspondance suffisamment fiable pour calculer leur évolution de surface. Ils ne sont pas assimilés automatiquement à des disparitions, mais ne peuvent pas non plus être réintégrés dans la modélisation faute de valeur de perte fiable.

#### 4.3 Vérification des valeurs extrêmes

Les valeurs de `perte_pct` inférieures à -200 % font l'objet d'une vérification complémentaire. Les cas identifiés comme résultant d'incohérences d'appariement sont exclus de la modélisation.

Les valeurs positives très élevées sont conservées lorsque les vérifications cartographiques confirment qu'elles correspondent à des évolutions glaciaires réellement importantes.

#### 4.4 Constitution du jeu de données final

Les observations présentant des valeurs manquantes dans les variables nécessaires, une superficie initiale nulle ou négative, ou une valeur de perte inférieure à -200 %, sont exclues.

À l'issue de ce traitement, **451 glaciers sont retenus pour la modélisation**, à partir des 603 observations initiales.

#### 4.5 Transformation des variables

Deux transformations sont réalisées pour adapter les variables aux modèles :

- L'orientation (`aspect_mean`) est transformée en deux composantes circulaires :
  - `northness` : cosinus de l'orientation ;
  - `eastness` : sinus de l'orientation.
- La superficie initiale (`Shape_Area`) est transformée en logarithme décimal, donnant la variable `log_surface`.

Ces transformations permettent de mieux représenter le caractère circulaire de l'orientation et de limiter l'influence des grands écarts de superficie entre glaciers.

Les cinq variables explicatives finalement retenues sont :

- `alt_mean`
- `pente_mean`
- `northness`
- `eastness`
- `log_surface`

La variable à expliquer reste `perte_pct`.

#### 4.6 Séparation des données

Le jeu de données est réparti en trois sous-ensembles :

- 60 % pour l'entraînement du modèle, soit 270 glaciers ;
- 20 % pour la calibration des intervalles de prédiction, soit 90 glaciers ;
- 20 % pour l'évaluation finale, soit 91 glaciers.

La séparation est effectuée de manière aléatoire, avec une graine fixée à 42 afin de garantir la reproductibilité des résultats.

### 5. Modélisation et évaluation

#### 5.1 Modèle Random Forest

Un modèle de régression par forêt aléatoire (*Random Forest Regressor*) est utilisé pour estimer la perte relative de surface des glaciers.

Cet algorithme combine plusieurs arbres de décision et permet de représenter des relations potentiellement non linéaires entre les caractéristiques topographiques et la variable cible.

Le modèle est entraîné sur les 270 observations du jeu d'entraînement, puis utilisé pour effectuer des prédictions sur les 91 observations du jeu de test.

#### 5.2 Évaluation des performances

Les performances du modèle sont évaluées à l'aide de trois indicateurs :

- **R² :** part de la variabilité de la perte de surface expliquée par le modèle.
- **MAE :** erreur absolue moyenne entre les valeurs observées et prédites.
- **RMSE :** erreur quadratique moyenne, qui accorde davantage de poids aux erreurs importantes.

Le Random Forest obtient les résultats suivants sur le jeu de test :

- R² : 0,109
- MAE : 24,44 points de pourcentage
- RMSE : 32,81 points de pourcentage

Ces résultats indiquent un pouvoir explicatif limité, malgré la prise en compte de relations potentiellement non linéaires.

#### 5.3 Comparaison avec une régression linéaire

Afin d'évaluer l'intérêt du Random Forest, ses performances sont comparées à celles d'une régression linéaire multiple entraînée sur les mêmes données.

La régression linéaire obtient les résultats suivants :

- R² : 0,053
- MAE : 25,24 points de pourcentage
- RMSE : 33,82 points de pourcentage

Le Random Forest présente de meilleures performances sur les trois indicateurs, mais l'écart reste relativement modeste. Il est donc retenu comme modèle principal pour la suite de l'analyse.

### 6. Analyse des résidus

Les résidus correspondent à la différence entre les pertes de surface observées et les pertes prédites par le modèle :

$$
Résidu = Perte\ observée - Perte\ prédite
$$

Une valeur positive indique une sous-estimation de la perte par le modèle, tandis qu'une valeur négative indique une surestimation.

L'analyse comprend :

- Le calcul des résidus sur le jeu de test.
- La représentation graphique des erreurs en fonction des valeurs prédites.
- La cartographie des résidus pour les 91 glaciers du jeu de test, afin d'examiner leur répartition spatiale.

Sur le jeu de test, les résidus présentent une moyenne proche de zéro (0,82 point de pourcentage) et un écart-type de 32,98 points de pourcentage. Cela indique l'absence de biais systématique important, mais confirme une dispersion importante des erreurs individuelles.

Cette étape permet d'identifier les écarts entre observations et prédictions et d'examiner si certaines régions présentent des erreurs plus importantes.

### 7. Prédictions et analyse de l'incertitude

#### 7.1 Prédictions sur l'ensemble des glaciers

Après l'évaluation du modèle, le Random Forest est appliqué aux 451 glaciers retenus afin d'estimer leur perte relative de surface.

Les prédictions sont ensuite associées aux géométries correspondantes afin de permettre leur représentation cartographique directement dans Python.

#### 7.2 Estimation de la dispersion entre les arbres

L'incertitude est d'abord examinée à partir de la dispersion des prédictions produites par les différents arbres du Random Forest.

L'écart-type de ces prédictions est calculé pour chaque glacier. Il permet d'évaluer la variabilité des estimations au sein de la forêt aléatoire.

Cette mesure constitue un indicateur de dispersion entre les arbres et non un intervalle de confiance statistique.

#### 7.3 Intervalles de prédiction conformes

Une méthode de prédiction conforme (*conformal prediction*) est ensuite utilisée afin de construire des intervalles de prédiction avec un niveau de couverture visé de 90 %. Cette méthode est implémentée manuellement à partir des quantiles des erreurs absolues de calibration, sans recourir à une bibliothèque externe spécialisée.

Les erreurs absolues calculées sur les 90 observations de calibration permettent de déterminer une marge de prédiction de ±58,23 points de pourcentage.

Sur le jeu de test, la couverture observée atteint 90,1 %, ce qui est cohérent avec le niveau visé. La largeur moyenne des intervalles est toutefois de 116,45 points de pourcentage, ce qui traduit une incertitude importante autour des prédictions individuelles.

#### 7.4 Cartographie de l'incertitude

Deux représentations spatiales, réalisées directement en Python, complètent l'analyse :

- Une carte de la dispersion des prédictions entre les arbres du Random Forest, pour les 451 glaciers retenus.
- Une carte de la largeur des intervalles de prédiction conformes, pour les 91 glaciers du jeu de test.

Ces cartes permettent de localiser les observations et de visualiser les indicateurs d'incertitude associés aux estimations.

### 8. Export des résultats vers QGIS

Les résultats de l'analyse Python sont enregistrés dans le GeoPackage `Projet_Glaciers_Valais.gpkg`, afin de permettre leur réutilisation dans QGIS.

Trois nouvelles couches sont créées :

- `input_glaciers_analyse` : contient les 451 glaciers retenus pour la modélisation, avec leurs caractéristiques topographiques et leur perte relative de surface observée.
- `results_glaciers_predictions` : regroupe les prédictions du modèle Random Forest pour les 451 glaciers, ainsi que les indicateurs de dispersion des prédictions entre les arbres.
- `results_glaciers_test` : contient les 91 glaciers du jeu de test, avec les pertes de surface observées et prédites ainsi que les résidus du modèle.

La vérification du GeoPackage confirme que les trois couches ont été correctement enregistrées et contiennent le nombre d'entités attendu. Elles peuvent ainsi être ouvertes dans QGIS pour poursuivre la visualisation et l'analyse spatiale des résultats.

### 9. Conclusion

L'analyse réalisée avec Python permet de compléter les traitements géographiques effectués dans QGIS par une approche statistique et prédictive.

Les trois hypothèses de départ sont nuancées par les résultats :

- **H1** (altitude moyenne plus basse → perte plus importante) n'est pas confirmée (corrélation quasi nulle et non significative).
- **H2** (petite superficie initiale → perte proportionnellement plus importante) n'est pas vérifiée dans le sens attendu : la superficie initiale est la variable la plus influente du modèle, mais dans un sens inverse à celui postulé.
- **H3** (orientation sud → perte plus marquée) est partiellement confirmée, avec des pertes plus marquées pour certaines plages d'orientation spécifiques.

Les caractéristiques topographiques étudiées n'expliquent donc qu'une part limitée des différences de perte de surface entre les glaciers du Valais (R² = 0,109 sur le jeu de test). L'analyse des résidus et l'estimation de l'incertitude confirment cette limite : les intervalles de prédiction restent larges, ce qui traduit une variabilité résiduelle importante, probablement liée à des facteurs non intégrés au modèle (dynamique glaciaire propre à chaque glacier, variables climatiques locales, etc.).

À cela s'ajoute une limite méthodologique : 132 glaciers de l'inventaire initial (soit environ 22 %) ont dû être exclus de la modélisation faute de correspondance fiable entre les inventaires 2010 et 2023.

Des pistes d'amélioration sont envisageables pour de futurs travaux, notamment l'intégration de variables climatiques, une résolution temporelle plus fine, ou le recours à d'autres algorithmes de modélisation.

Malgré ces limites, les couches exportées (§8) restent directement exploitables dans QGIS pour la cartographie et l'analyse spatiale, ce qui constitue un apport concret du travail réalisé en Python pour la suite du projet.
