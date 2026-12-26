Évolution de la surface des glaciers du Valais entre 2010 et 2023 : rôle des caractéristiques topographiques
1. Contexte et objectifs
Les glaciers alpins connaissent une évolution importante de leur superficie sous l'effet du changement climatique. Le canton du Valais, qui comprend plusieurs grands ensembles glaciaires, constitue une zone d'étude pertinente pour analyser les différences spatiales de cette évolution.
Ce projet vise à étudier la perte de surface des glaciers valaisans entre 2010 et 2023 et à examiner dans quelle mesure leurs caractéristiques topographiques permettent d'expliquer les différences observées.
La question de recherche est la suivante :
Dans quelle mesure les caractéristiques topographiques des glaciers expliquent-elles les différences de perte de surface des glaciers du canton du Valais entre 2010 et 2023 ?
L'analyse porte sur quatre caractéristiques : l'altitude moyenne, la pente moyenne, l'orientation et la superficie initiale des glaciers. Les hypothèses de départ sont que l'altitude et l'exposition peuvent influencer les différences de perte de surface, tandis que la superficie initiale pourrait également être associée à leur évolution. La pente est examinée comme variable explicative complémentaire.
Le travail combine deux approches. Les traitements géographiques réalisés dans QGIS permettent de préparer les inventaires glaciaires et d'extraire les variables topographiques. Les analyses réalisées avec Python permettent ensuite d'étudier les relations statistiques, de construire un modèle prédictif et de cartographier les résultats.
2. Méthodologie
2.1 Géodonnées
L'étude repose principalement sur deux inventaires glaciaires :
•	Swiss Glacier Inventory 2010 (SGI2010), produit par GLAMOS et l'Université de Fribourg : téléchargement.
•	Swiss Glacier Inventory 2023 (SGI2023, version 2026), produit par GLAMOS, l'ETH Zurich et les universités de Fribourg et Zurich : téléchargement.
Les caractéristiques topographiques sont extraites à partir du modèle numérique de terrain swissALTI3D, fourni par swisstopo, avec une résolution de 10 m : documentation et téléchargement.
Les limites administratives du canton proviennent de la couche swissBOUNDARIES3D de swisstopo : accès aux données.
Les données vectorielles et raster sont utilisées dans le système de coordonnées CH1903+ / LV95 (EPSG:2056). Les inventaires glaciaires fournissent les géométries et les superficies nécessaires à la comparaison temporelle. Le modèle swissALTI3D permet d'extraire l'altitude, la pente et l'exposition des glaciers.
La perte relative de surface est calculée selon la formule :
[
perte_pct = \frac{S_{2010}-S_{2023}}{S_{2010}}\times100
]
Une valeur positive indique une perte de surface, une valeur négative une augmentation et une valeur nulle une superficie inchangée.
Incertitude des données : la résolution de 10 m du swissALTI3D correspond à la taille des cellules du raster et ne constitue pas une mesure de sa précision altimétrique. Les incertitudes de mesure des inventaires glaciaires et du modèle numérique de terrain doivent être documentées à partir des métadonnées officielles des produits. Les valeurs de précision correspondantes seront précisées dans la version finale du rapport.
2.2 Chaîne de prétraitement
Les données sont d'abord préparées dans QGIS. Les inventaires glaciaires de 2010 et 2023 sont découpés selon les limites du canton du Valais. Le modèle numérique de terrain est également découpé afin de calculer les caractéristiques topographiques des glaciers de 2010.
Les entités glaciaires de 2010 sont regroupées selon leur identifiant historique Parent1973, puis les statistiques zonales permettent d'extraire l'altitude, la pente et l'exposition moyennes. Les inventaires sont ensuite comparés afin de calculer l'évolution relative de la superficie.
Les correspondances entre les deux inventaires sont vérifiées afin de distinguer les évolutions glaciaires des problèmes d'identification ou d'appariement. Les observations présentant des valeurs manquantes ou des incohérences sont examinées avant leur exclusion.
Le jeu de données est ensuite importé dans Python pour les analyses statistiques. L'orientation est transformée en deux composantes circulaires, northness et eastness, tandis que la superficie initiale est transformée en logarithme décimal (log_surface).
Après nettoyage, 451 glaciers sont retenus pour la modélisation, sur les 603 observations initiales.
Le schéma détaillé de la chaîne de prétraitement est présenté en annexe.
3. Résultats
3.1 Analyse exploratoire
L'analyse exploratoire met en évidence des relations généralement faibles entre les caractéristiques topographiques et la perte relative de surface.
L'altitude moyenne ne présente pas de relation linéaire statistiquement significative avec la perte de surface (r = -0,042 ; p = 0,3583). La pente moyenne ne montre pas non plus de relation linéaire significative (r = -0,007 ; p = 0,8847).
L'orientation présente certaines tendances visuelles selon les directions, mais son caractère circulaire impose une interprétation prudente. Enfin, le logarithme de la superficie initiale présente une corrélation positive faible, mais statistiquement significative, avec la perte relative de surface (r = 0,137 ; p = 0,0028).
La cartographie révèle également une hétérogénéité spatiale des pertes. Les secteurs d'Aletsch présentent globalement des pertes plus faibles à modérées, tandis que certains glaciers des régions de Zermatt-Saas et du Val de Bagnes montrent des pertes plus importantes. Les cartes du Valais, du Val de Bagnes et d'Aletsch permettent d'illustrer ces contrastes à différentes échelles.
Figure 1. Répartition des pertes relatives de surface des glaciers dans l'ensemble du canton du Valais entre 2010 et 2023.
Figure 2. Détail de l'évolution des glaciers dans la région du Val de Bagnes.
Figure 3. Détail de l'évolution des glaciers dans la région d'Aletsch.
3.2 Modélisation spatialisée
Un modèle de régression Random Forest est entraîné afin d'estimer la perte relative de surface à partir de cinq variables explicatives : l'altitude moyenne, la pente moyenne, les composantes nord-sud et est-ouest de l'orientation, ainsi que le logarithme de la superficie initiale.
Les 451 observations sont réparties en trois sous-ensembles : 270 glaciers pour l'entraînement, 90 pour la calibration des intervalles de prédiction et 91 pour le test final.
Sur le jeu de test, le modèle obtient un coefficient de détermination de R² = 0,109, une erreur absolue moyenne (MAE) de 24,44 points de pourcentage et une racine de l'erreur quadratique moyenne (RMSE) de 32,81 points de pourcentage.
Le pouvoir explicatif du modèle reste donc limité. La comparaison avec une régression linéaire multiple montre néanmoins une légère amélioration des performances avec le Random Forest (R² = 0,053 pour la régression linéaire).
L'importance des variables dans le modèle indique que le logarithme de la superficie initiale possède la contribution la plus élevée (environ 36,2 %). La pente, l'altitude et les composantes de l'orientation présentent des importances plus faibles et relativement proches. Ces importances décrivent la contribution des variables aux prédictions du modèle ; elles ne démontrent pas une relation causale.
3.3 Incertitudes et limites
L'incertitude des prédictions est étudiée à l'aide de deux approches complémentaires.
La première mesure la dispersion des prédictions entre les arbres du Random Forest. L'écart-type moyen obtenu est de 27,22 points de pourcentage, avec une valeur maximale de 81,83 points de pourcentage. Il s'agit d'un indicateur de variabilité entre les arbres et non d'un intervalle de confiance formel.
La seconde approche repose sur la prédiction conforme. Une calibration sur 90 glaciers permet de déterminer une marge de prédiction de ±58,23 points de pourcentage, correspondant à une largeur moyenne d'intervalle de 116,45 points de pourcentage. Sur le jeu de test, la couverture observée atteint 90,1 %, proche du niveau visé de 90 %.
Ces intervalles de prédiction ont été retenus car ils renseignent sur l'incertitude associée aux valeurs individuelles estimées, plutôt que seulement sur l'incertitude de la relation moyenne. Leur largeur importante montre toutefois que les prédictions individuelles restent incertaines. De plus, la séparation aléatoire des données ne tient pas explicitement compte de l'autocorrélation spatiale éventuelle entre glaciers proches, ce qui constitue une limite de l'évaluation.
Enfin, l'incertitude de visualisation dépend notamment de l'échelle cartographique, de la résolution des données et du choix des classes de représentation. Elle doit être considérée lors de l'interprétation des cartes.
4. Données et métadonnées
Les données sources et les résultats intermédiaires et finaux sont regroupés dans le GeoPackage Projet_Glaciers_Valais.gpkg. Celui-ci contient notamment les couches utilisées pour l'analyse, les prédictions du Random Forest et les résultats du jeu de test.
Le projet complet est empaqueté et mis à disposition au format téléchargeable afin de permettre la consultation et la reproduction des traitements.
Lien de téléchargement du projet : [à compléter]
Les couches géographiques sont accompagnées de leurs informations descriptives, notamment leur source, leur système de coordonnées, leur rôle dans l'analyse et les traitements appliqués. Cette organisation vise à faciliter leur réutilisation conformément aux principes FAIR : facilité de recherche, accessibilité, interopérabilité et réutilisation des données.

<img width="1402" height="994" alt="image" src="https://github.com/user-attachments/assets/a408c9d8-04a5-4fe0-9645-576ffca112da" />

<img width="1404" height="990" alt="image" src="https://github.com/user-attachments/assets/43784a48-b459-4964-bdc1-319276c807cb" />

<img width="1402" height="988" alt="image" src="https://github.com/user-attachments/assets/63d7797e-66b9-45ff-8c8c-60cb7d4025ea" />


