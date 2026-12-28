# Rapport final

## Évolution de la surface des glaciers du Valais entre 2010 et 2023 : rôle des caractéristiques topographiques

## 2.1 Contexte et objectifs

Sous l'effet du changement climatique, les glaciers alpins connaissent un recul marqué de leur superficie, avec des rythmes qui varient sensiblement d'un glacier à l'autre. Le canton du Valais, qui abrite plusieurs grands ensembles glaciaires, constitue un terrain d'étude particulièrement adapté pour observer ces différences spatiales.

Ce projet étudie la perte de surface des glaciers valaisans entre 2010 et 2023 et cherche à comprendre dans quelle mesure leurs caractéristiques topographiques permettent d'expliquer les écarts observés d'un glacier à l'autre. La question de recherche est la suivante :

**Dans quelle mesure les caractéristiques topographiques des glaciers expliquent-elles les différences de perte de surface des glaciers du canton du Valais entre 2010 et 2023 ?**

Trois hypothèses structurent l'analyse :

- **H1** : les glaciers situés à une altitude moyenne plus basse perdent proportionnellement plus de surface.
- **H2** : les glaciers de petite superficie initiale perdent proportionnellement plus de surface que les grands glaciers.
- **H3** : l'orientation du glacier, via l'exposition au rayonnement solaire, influence sa perte de surface, les expositions sud étant plus affectées que les expositions nord.

La pente moyenne est intégrée comme variable explicative complémentaire, sans hypothèse directionnelle préalable.

Le travail combine deux approches complémentaires. Les traitements géographiques réalisés dans QGIS permettent de préparer les inventaires glaciaires et d'en extraire les variables topographiques. Les analyses réalisées en Python permettent ensuite d'étudier les relations statistiques entre ces variables et la perte de surface, de construire un modèle prédictif, puis de cartographier les résultats.

## 2.2 Méthodologie

### 2.2.1 Géodonnées

L'étude s'appuie principalement sur deux inventaires glaciaires :

- **Swiss Glacier Inventory 2010 (SGI2010)**, produit par GLAMOS et l'Université de Fribourg. Licence CC BY 4.0. Date de consultation : 03.11.2026.
- **Swiss Glacier Inventory 2023 (SGI2023, version 2026)**, produit par GLAMOS, l'ETH Zurich et les universités de Fribourg et Zurich. Licence CC BY 4.0. Date de consultation : 03.11.2026.

Les caractéristiques topographiques sont extraites à partir du modèle numérique de terrain **swissALTI3D**, fourni par swisstopo sous licence Open Government Data (OGD), avec une résolution de 10 m. Date de consultation : 03.11.2026.

Les limites administratives du canton proviennent de la couche **swissBOUNDARIES3D** de swisstopo, également sous licence OGD. Date de consultation : 03.11.2026.

Toutes les données vectorielles et raster sont utilisées dans le système de coordonnées CH1903+ / LV95 (EPSG:2056). Les inventaires glaciaires fournissent les géométries et les superficies nécessaires à la comparaison temporelle, tandis que le modèle swissALTI3D permet de calculer l'altitude, la pente et l'exposition moyennes de chaque glacier.

La perte relative de surface est calculée selon la formule suivante :

$$
perte\_pct = \frac{S_{2010} - S_{2023}}{S_{2010}} \times 100
$$

Une valeur positive indique une perte de surface, une valeur négative une augmentation, et une valeur nulle une superficie inchangée.

**Incertitude des données.** La résolution de 10 m du swissALTI3D correspond à la taille des cellules du raster et ne constitue pas, en soi, une mesure de sa précision altimétrique. Les incertitudes propres aux inventaires glaciaires et au modèle numérique de terrain devront être documentées plus précisément à partir des métadonnées officielles de ces produits dans une version ultérieure du rapport.

### 2.2.2 Chaîne de prétraitement

Les données sont d'abord préparées dans QGIS. Les inventaires glaciaires de 2010 et 2023 sont découpés selon les limites du canton du Valais, de même que le modèle numérique de terrain, utilisé pour calculer les caractéristiques topographiques des glaciers de 2010.

Les entités glaciaires de 2010 sont regroupées selon leur identifiant historique `Parent1973`, puis des statistiques zonales permettent d'en extraire l'altitude, la pente et l'exposition moyennes. Les deux inventaires sont ensuite comparés afin de calculer l'évolution relative de la superficie de chaque glacier.

Les correspondances entre les deux inventaires sont vérifiées afin de distinguer les véritables évolutions glaciaires des simples problèmes d'identification ou d'appariement entre les jeux de données. Les observations présentant des valeurs manquantes ou des incohérences sont examinées avant d'être, le cas échéant, exclues.

Le jeu de données est ensuite importé dans Python pour les analyses statistiques. L'orientation, variable circulaire, est transformée en deux composantes linéaires (`northness` et `eastness`), tandis que la superficie initiale est transformée en logarithme décimal (`log_surface`) afin de limiter l'influence des écarts de taille entre glaciers.

Après ce nettoyage, **451 glaciers sont retenus pour la modélisation**, sur les 603 observations initiales.

Le schéma détaillé de la chaîne de prétraitement est présenté en Annexe 1.

## 2.3 Résultats

### 2.3.1 Analyse exploratoire

L'analyse exploratoire révèle des relations globalement faibles entre les caractéristiques topographiques et la perte relative de surface.

L'altitude moyenne ne présente pas de relation linéaire statistiquement significative avec la perte de surface (r = -0,042 ; p = 0,3583) : **H1 n'est pas confirmée**. La pente moyenne ne montre pas davantage de relation linéaire significative (r = -0,007 ; p = 0,8847).

Le logarithme de la superficie initiale présente, lui, une corrélation positive faible mais statistiquement significative avec la perte relative de surface (r = 0,137 ; p = 0,0028). Ce résultat va toutefois dans le sens inverse de celui attendu : ce sont les glaciers de plus grande superficie initiale qui tendent à perdre proportionnellement davantage, et non l'inverse. **H2 n'est donc pas vérifiée dans le sens postulé.**

L'orientation montre des tendances visuelles selon les directions, avec des pertes plus marquées pour les expositions comprises entre 100° et 150° ainsi qu'entre 240° et 250°. Le caractère circulaire de cette variable impose toutefois une interprétation prudente de ces résultats. **H3 est donc partiellement confirmée.**

Les cartes présentées en Annexe 2 et Annexe 3 illustrent par ailleurs une hétérogénéité spatiale marquée des pertes à l'échelle régionale, certains secteurs présentant des évolutions nettement plus marquées que d'autres.

### 2.3.2 Modélisation spatialisée

Un modèle de régression Random Forest est entraîné afin d'estimer la perte relative de surface à partir de cinq variables explicatives : l'altitude moyenne, la pente moyenne, les deux composantes de l'orientation (`northness`, `eastness`), et le logarithme de la superficie initiale.

Les 451 observations sont réparties en trois sous-ensembles : 270 glaciers pour l'entraînement, 90 pour la calibration des intervalles de prédiction, et 91 pour l'évaluation finale.

Sur le jeu de test, le modèle obtient un coefficient de détermination de R² = 0,109, une erreur absolue moyenne (MAE) de 24,44 points de pourcentage, et une racine de l'erreur quadratique moyenne (RMSE) de 32,81 points de pourcentage. Le pouvoir explicatif du modèle reste donc limité, même s'il surpasse légèrement une régression linéaire multiple entraînée sur les mêmes données (R² = 0,053).

L'analyse des importances du modèle montre que le logarithme de la superficie initiale est, de loin, la variable la plus influente (environ 36,2 % de l'importance totale). La pente, l'altitude et les deux composantes de l'orientation contribuent de façon plus modeste et relativement comparable entre elles. Ces importances décrivent la contribution des variables aux prédictions du modèle ; elles ne permettent pas, à elles seules, de conclure à une relation de cause à effet.

### 2.3.3 Incertitudes et limites

L'incertitude des prédictions est étudiée selon deux approches complémentaires.

La première repose sur la dispersion des prédictions entre les différents arbres du Random Forest. L'écart-type moyen obtenu est de 27,22 points de pourcentage, avec un maximum de 81,83 points de pourcentage. Il s'agit d'un indicateur de variabilité interne au modèle, et non d'un intervalle de confiance au sens statistique.

La seconde approche repose sur la prédiction conforme (*conformal prediction*), implémentée directement dans le cadre du projet sans recourir à une bibliothèque externe spécialisée. La calibration, effectuée sur 90 glaciers, permet de déterminer une marge de prédiction de ±58,23 points de pourcentage, pour une largeur moyenne d'intervalle de 116,45 points de pourcentage. Sur le jeu de test, la couverture observée atteint 90,1 %, un résultat cohérent avec le niveau de couverture visé de 90 %.

Ces intervalles ont été privilégiés car ils renseignent sur l'incertitude associée à chaque estimation individuelle, et non uniquement sur l'incertitude de la tendance moyenne. Leur largeur importante confirme cependant que les prédictions individuelles restent peu précises à l'échelle d'un glacier donné. Par ailleurs, la répartition aléatoire des données entre les sous-ensembles ne tient pas explicitement compte d'une éventuelle autocorrélation spatiale entre glaciers voisins, ce qui constitue une limite de l'évaluation actuelle.

Enfin, l'incertitude de visualisation - liée à l'échelle cartographique, à la résolution des données et au choix des classes de représentation - doit être gardée à l'esprit lors de la lecture des cartes en annexe.

## 2.4 Données et métadonnées

Les données sources ainsi que les résultats intermédiaires et finaux sont regroupés dans un GeoPackage unique, `Projet_Glaciers_Valais.gpkg`, qui rassemble les couches utilisées pour l'analyse, les prédictions du modèle Random Forest et les résultats du jeu de test.

Le projet complet, incluant les données, le notebook et la documentation associée, est mis à disposition au format téléchargeable afin de permettre sa consultation et la reproduction des traitements.

**Lien de téléchargement du projet** : [à compléter]

Chaque couche géographique est accompagnée de ses informations descriptives : source, système de coordonnées, licence, rôle dans l'analyse et traitements appliqués. Cette organisation vise à faciliter la réutilisation des données conformément aux principes FAIR (facilité de recherche, accessibilité, interopérabilité et réutilisation).


---

# Avant de publier

- Collez ce bloc à la toute fin de votre fichier `content/rapport_final.md`.
- Vérifiez que les trois noms de fichiers (`Chaîne_géotraitement.png`, `Carte1.png`, `Carte2.png`) correspondent exactement, caractère pour caractère, aux fichiers réellement présents dans votre dossier `content/` sur GitHub - en particulier l'accent sur "Chaîne" et l'extension.
- Si une image ne s'affiche pas une fois le site reconstruit, le plus probable est une différence d'extension ou de casse entre le nom réel du fichier et celui écrit dans le Markdown.

## Annexes

Annexe 1. Schéma de la chaîne de prétraitement des données géospatiales (QGIS).

```{image} Chaîne_géotraitement.png
:alt: Schéma de la chaîne de prétraitement des données géospatiales
:width: 600px
:align: center
Annexe 2 - Carte Valais
Répartition des pertes relatives de surface des glaciers [Valais], entre 2010 et 2023. Sources : SGI2010, SGI2023 (GLAMOS), swissBOUNDARIES3D (swisstopo). SCR : CH1903+ / LV95 (EPSG :2056). Auteur : [Raposo Dany]. Date : [27.12.2026].

<img width="1387" height="979" alt="image" src="https://github.com/user-attachments/assets/d92896ff-c383-4964-b4bb-eddca800348b" />

Annexe 3 - Carte Région Aletsch
Répartition des pertes relatives de surface des glaciers [Aletsch], entre 2010 et 2023. Sources : SGI2010, SGI2023 (GLAMOS), swissBOUNDARIES3D (swisstopo). SCR : CH1903+ / LV95 (EPSG :2056). Auteur : [Raposo Dany]. Date : [27.12.2026].

<img width="1385" height="975" alt="image" src="https://github.com/user-attachments/assets/0d3405d9-6af7-4c61-906b-bdc281460e55" />

