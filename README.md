# ASTER — Audit de reproductibilité du CCR

CASE 1 — Évaluation pratique OSFS

## 1. Objectif et organisation du travail

Ce travail a pour objectif d’évaluer la reproductibilité des analyses d’images simulées de cancer colorectal (CCR), en étudiant le signal EpCAM par immunohistochimie (IHC) et immunofluorescence (IF), ainsi que la viabilité apparente avant et après traitement.

Deux laboratoires, Northbridge et Westhaven, ont analysé les mêmes images et obtenu des résultats différents. Notre groupe de quatre étudiants a réalisé un audit indépendant afin de comparer leurs méthodes, contrôler la qualité des données et interpréter les différences observées.

Tous les membres du groupe ont participé aux différentes étapes : analyse des images avec Fiji/ImageJ, contrôle et nettoyage des données, traitement avec Python, interprétation des résultats et rédaction du rapport.

## 2. Matériel et méthodes

Les images fournies dans le dossier "images/" sont des images pédagogiques simulées. Elles ont été conservées sans modification.

Les analyses ont été réalisées avec Fiji/ImageJ pour les mesures d'images, puis avec Python et Jupyter Notebook pour le contrôle qualité, les calculs, les tableaux et les graphiques.

### Immunohistochimie (IHC)

Le signal DAB a été étudié après déconvolution H-DAB (canal Colour_2, seuil 0–150 appliqué aux 9 images). La variable analysée est le pourcentage de surface positive ("dab_area_pct") sur l'image entière. Les images négatives servent de contrôles techniques, tandis que les images positives et traitées permettent d'étudier la variation du signal EpCAM.

Un test de seuil réalisé sur l'image "IHC_POS_01" a donné une surface positive de 41,469 %, alors que l'export principal indiquait 55,551 %. Cette différence montre que le choix des paramètres de seuil influence directement la mesure.

### Immunofluorescence (IF)

Le canal rouge a été utilisé pour mesurer l'intensité moyenne des pixels sur l'image entière, sans binarisation dans notre comparaison principale. Les résultats concernent un champ par condition. Ils doivent donc être considérés comme descriptifs.

### Comptage vivant/mort

Les canaux vert et rouge ont été séparés dans Fiji/ImageJ. Les objets détectés dans le canal vert ont été considérés comme vivants et ceux du canal rouge comme morts.

La viabilité apparente a été calculée selon la formule :

"Viabilité (%) = objets verts / (objets verts + objets rouges) × 100"

Le seuil inférieur d'intensité utilisé dans nos exports de comptage est de 80. Les objets détectés ne correspondent pas nécessairement à des cellules individuelles : la segmentation peut séparer ou regrouper des objets.

## 3. Contrôle qualité et nettoyage des données

Le fichier original "measurements_raw.csv" a été conservé sans modification.

Le contrôle qualité a identifié 34 observations initiales :

- Une valeur manquante : mesure Northbridge de "IHC_NEG_02".
- Une valeur invalide : 140 % pour "IHC_TRT_03" de Westhaven, car un pourcentage de surface ne peut pas dépasser 100 %.
- Deux doublons exacts.

Après exclusion de ces observations, 30 lignes ont été conservées. Les décisions d'exclusion sont documentées dans "results/qa_exclusions.csv".

Les 16 mesures indépendantes ont ensuite été intégrées aux données nettoyées, donnant un total de 46 observations dans le tableau combiné. Les données brutes ont été préservées afin de garantir la traçabilité des modifications.

## 4. Résultats et comparaison des laboratoires

### 4.1. Immunohistochimie (IHC)

Source| Négatif (%)| Positif (%)| Traité (%)
---|---|---|---
Analyse indépendante| 0,001| 55,367| 30,439
Northbridge| 0,000| 40,815| 9,771
Westhaven après contrôle qualité| 0,001| 55,509| 28,799

La diminution relative du signal entre les conditions positive et traitée est de 45,02 % dans notre analyse, de 76,06 % chez Northbridge et de 48,12 % chez Westhaven après contrôle qualité.

Le rapport initial de Westhaven indiquait 30,68 % pour la condition traitée. Après exclusion de la valeur invalide de 140 %, la moyenne corrigée est de 28,799 % sur deux champs valides.

Notre résultat est proche de celui de Westhaven. Cependant, Northbridge a utilisé un intervalle DAB de 0–75, tandis que Westhaven a utilisé un intervalle de 0–150. Les différences de seuil peuvent modifier la surface détectée et expliquer une partie des écarts.

Figure 1. Comparaison des résultats IHC

![Comparaison des résultats IHC](results/figures/ihc_comparison.png)

### 4.2. Immunofluorescence (IF)

Source| Négatif| Positif| Traité
---|---|---|---
Analyse indépendante| 1,578| 64,045| 28,813
Northbridge| 0,000| 135,573| 42,193
Westhaven| 1,578| 64,045| 28,813

Les résultats indépendants sont proches de ceux de Westhaven. Northbridge a toutefois binarisé le canal rouge avec un seuil de 50 : les pixels supérieurs ou égaux à 50 deviennent 255 et les autres deviennent 0. Cette méthode mesure une proportion de pixels sélectionnés plutôt que l'intensité moyenne originale. Les valeurs ne sont donc pas directement comparables.

### 4.3. Viabilité apparente

Source| Avant (%)| Après (%)
---|---|---
Analyse indépendante| 91,23| 50,91
Northbridge| 91,23| 50,91
Westhaven| 98,11| 52,17

Les résultats indiquent une diminution de la viabilité apparente après traitement. Cependant, Northbridge a utilisé une taille minimale de 200 px², tandis que Westhaven a utilisé 1000 px². Cette différence peut modifier le nombre d'objets retenus, notamment les petits objets. Le comptage dépend donc des paramètres de segmentation.

Figure 2. Comparaison de la viabilité apparente avant et après traitement

![Comparaison de la viabilité](results/figures/viability_comparison.png)

## 5. Discussion et verdict scientifique

Les trois analyses montrent une diminution du signal EpCAM dans la condition traitée. Cependant, l'ampleur de cette diminution varie selon les paramètres utilisés. Les contrôles négatifs IHC présentent des valeurs proches de zéro, ce qui indique un faible signal de fond dans les mesures obtenues.

Notre analyse est plus proche de Westhaven pour l'IHC et l'IF. Cela ne signifie pas que toutes les décisions méthodologiques de Westhaven sont correctes. En particulier, son filtre de taille minimale influence le comptage de viabilité. De même, l'affirmation selon laquelle ce comptage serait définitif est trop catégorique.

Nous concluons que les images analysées montrent une diminution du signal EpCAM et de la viabilité apparente après traitement. Toutefois, les images sont simulées et les mesures ne représentent pas des répétitions biologiques indépendantes. Ces résultats ne suffisent donc pas à démontrer un effet biologique définitif du traitement.

## Conclusion

Pour conclure, dans ce travail, nous avons cherché à comprendre pourquoi deux laboratoires pouvaient obtenir des résultats différents en analysant les mêmes images.

Pour cela, nous avons repris les mesures à l'aide du logiciel Fiji, écarté certaines valeurs problématiques des données, puis comparé les résultats avec Python.

Globalement, les trois analyses montrent la même tendance : une diminution après le traitement. Dans notre analyse, en immunohistochimie (IHC), la surface positive diminue de 55,4 % à 30,4 %. En immunofluorescence (IF), l'intensité moyenne du signal rouge passe de 64,0 à 28,8. Enfin, la viabilité apparente diminue de 91,2 % à 50,9 %.

Cependant, les résultats ne sont pas exactement les mêmes entre les laboratoires. Cela s'explique notamment par les différences de paramètres utilisés lors de l'analyse, comme les seuils de détection, la binarisation des images en IF et la taille minimale des objets comptabilisés. Nous avons également constaté des problèmes dans le tableau de données : une valeur manquante, une valeur invalide et des doublons.

Ainsi, nous pouvons dire que les différentes analyses montrent une tendance cohérente à la diminution après traitement. Cependant, l'ampleur de cette diminution dépend des méthodes et des paramètres utilisés.

Il est important de préciser que nous ne pouvons pas affirmer que le traitement est réellement efficace, car cette étude repose sur des images simulées et ne comporte pas de répétitions biologiques indépendantes.

Finalement, ce travail nous a permis de comprendre l'importance de la standardisation des méthodes d'analyse et de la reproductibilité des résultats. En recherche pharmacologique, il ne suffit pas d'obtenir des résultats chiffrés : il faut également pouvoir expliquer comment ils ont été obtenus et permettre à d'autres chercheurs de reproduire la même analyse.

## 6. Principes FAIR et reproductibilité

Les données sont organisées en fichiers CSV, les figures sont enregistrées dans "results/figures/" et les exports Fiji et les contours sont regroupés dans "results/".

Les données brutes sont séparées des données nettoyées. Les exclusions sont documentées et les résultats peuvent être vérifiés à partir des fichiers d'export et du notebook.

Fichiers et résultats principaux :

- [Données brutes](measurements_raw.csv)
- [Données indépendantes Fiji](fiji_results.csv)
- [Données nettoyées](results/measurements_clean.csv)
- [Tableau combiné](results/comparison_all.csv)
- [Résumé IHC](results/ihc_summary.csv)
- [Résumé de viabilité](results/viability_summary.csv)
- [Exclusions du contrôle qualité](results/qa_exclusions.csv)
- [Graphique IHC](results/figures/ihc_comparison.png)
- [Graphique de viabilité](results/figures/viability_comparison.png)
- [Exports Fiji et contours](results/)
- [Notebook d'analyse](analysis_starter.ipynb)

Cette organisation facilite l'accès, la vérification et la réutilisation des résultats. La reproductibilité reste toutefois limitée par la sensibilité des mesures aux paramètres de segmentation et par l'absence de répétitions biologiques indépendantes.

**Limites du dossier d'origine au regard des principes FAIR.** Le tableau `measurements_raw.csv` n'indique ni les paramètres d'analyse (seuils, taille minimale) ni la version du logiciel, et les unités n'ont pas de colonne dédiée. Il contient aussi une valeur manquante, une valeur impossible et des doublons. Nous n'avons pas trouvé de licence de réutilisation ni d'identifiant pérenne. Il faudrait ajouter un dictionnaire de données, les paramètres d'analyse, une licence et un identifiant (par exemple un DOI).

## 7. Outils et assistance technique

Les outils utilisés sont Fiji/ImageJ pour l'analyse des images, Python et ses bibliothèques pour le nettoyage, les calculs et les graphiques, ainsi que Jupyter Notebook pour conserver les étapes d'analyse et leurs résultats.

ChatGPT et Claude ont été utilisés comme assistance technique pour comprendre certaines commandes, résoudre des difficultés de programmation et améliorer la formulation du rapport. Les mesures, les contrôles qualité et l'interprétation scientifique ont été vérifiés à partir des fichiers du projet.
