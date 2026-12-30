# DS_Master_project_5

Projet 5 du parcours Data Scientist d'OpenClassrooms : segmentez des clients d'un site e-commerce, à partir des données de la plateforme brésilienne Olist.

| Fichier | Contenu |
|---|---|
| `Terrien_Audrey_1_notebook_exploration_042023.ipynb` | Nettoyage et exploration : lit les fichiers d'Olist, crée `data/df_final.csv` |
| `Terrien_Audrey_2_notebook_essais_042023.ipynb` | Essais de modélisation : lit `data/df_final.csv`, crée les modèles de `data/` (avec une correction ajoutée à la fin, voir l'erratum) |
| `Terrien_Audrey_3_notebook_simulation_042023.ipynb` | Stabilité des segments dans le temps et maintenance (avec une correction ajoutée à la fin, voir l'erratum) |
| `olist_Terrien_Audrey_4_presentation_042023.pdf` et `.pptx` | Présentation |
| `functions.py` | Fonctions annexes, non utilisées par les notebooks |
| `BdD_projet5.png` | Schéma de la base de données |

## Faire tourner les notebooks

Les notebooks s'exécutent avec ces versions :

| Outil | Version |
|---|---|
| Python | 3.11.9 |
| pandas | 1.5.3 |
| numpy | 1.26.4 |
| scikit-learn | 1.2.2 |
| scipy | 1.13.1 |
| matplotlib | 3.7.5 |
| seaborn | 0.12.2 |
| plotly | 5.13.1 |
| missingno | 0.5.2 |
| geopy | 2.3.0 |
| yellowbrick | 1.5 |
| ipython | 8.39.0 |
| ipykernel | 7.4.0 |
| jupyterlab | 4.7.0 |

La liste complète, dépendances indirectes comprises, est dans `requirements.txt`. Les versions comptent :

- **Python** : 3.11 (3.11.5 au minimum), car pandas 1.5.3 n'est pas disponible pour Python 3.12 et plus.
- **scikit-learn** : les modèles de `data/` ont été enregistrés avec la version 1.2.2.

Les notebooks ont été créés en 2023 sur Google Colab. Pour qu'ils fonctionnent sur n'importe quel ordinateur, les chemins Google Drive ont été remplacés par des chemins relatifs, et une cellule du notebook 3 reprend quatre fonctions du notebook 2, nécessaires pour charger les modèles. Les autres changements sont décrits dans l'erratum.

### 1. Récupérer le projet

Avec [Git](https://git-scm.com/downloads) :

```
git clone https://github.com/a-terrien/DS_Master_project_5.git
cd DS_Master_project_5
```

Sans Git : bouton **Code > Download ZIP** sur la page GitHub du projet, puis décompressez le fichier téléchargé et ouvrez un terminal dans le dossier obtenu.

### 2. Les données

Il n'y a rien à télécharger, tout est dans le dossier `data/` :

| Fichiers | Contenu |
|---|---|
| `olist_*.csv` et `product_category_name_translation.csv` | Les 9 fichiers d'origine |
| `df_final.csv` | Résultat du notebook 1 : une ligne par client (92 884 clients) |
| `best_model.joblib` | Modèle final sans la récence (essai 14) |
| `recency_model.joblib` | Modèle final avec la récence (essai 15), le modèle retenu |
| `recency_model_2023.joblib` | Copie du modèle retenu, utilisée par la correction du notebook 2 |
| Autres `.csv` et `.joblib` | Résultats et modèles intermédiaires du notebook 2 |

#### Origine des données

Les 9 fichiers d'origine viennent de Kaggle : [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Pour les récupérer à la source, cliquez sur **Download** sur la page Kaggle, décompressez l'archive et placez les fichiers CSV dans `data/`, sans changer leur nom.

#### Quel notebook lancer ?

Les résultats de chaque notebook étant fournis, les trois peuvent être lancés séparément.

- **Notebooks 1 et 3** : ils s'exécutent en entier.
- **Notebook 2** : il s'exécute en entier, mais demande environ 2 h 40 sur un Mac Intel de 16 Go. Ses résultats sont visibles sans l'exécuter. Le relancer remplace les modèles et résultats de `data/`, sauf `recency_model_2023.joblib`. Avec 16 Go de mémoire, lancez-le de préférence depuis un terminal, sans autre logiciel lourd ouvert :

  ```
  jupyter nbconvert --to notebook --execute Terrien_Audrey_2_notebook_essais_042023.ipynb --output notebook_2_relance.ipynb --ExecutePreprocessor.timeout=-1
  ```

  Sous Windows, remplacez `jupyter` par `.venv\Scripts\jupyter`, et sous macOS ou Linux par `.venv/bin/jupyter`.
- **Correction à la fin du notebook 2** : elle s'exécute seule, en quelques minutes, sans lancer le reste du notebook.

### 3. Installer l'environnement et lancer Jupyter

Choisissez l'une des trois options, puis ouvrez un notebook dans JupyterLab. Si un noyau est demandé, prenez **Python 3 (ipykernel)**.

#### Option A : Windows

Installez [Python 3.11.9 (64 bits)](https://www.python.org/downloads/release/python-3119/), puis dans PowerShell :

```powershell
py -3.11 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m jupyterlab
```

#### Option B : macOS ou Linux

Installez Python 3.11.9, par exemple avec [pyenv](https://github.com/pyenv/pyenv) (`pyenv install 3.11.9`, puis `pyenv shell 3.11.9`). Ensuite :

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m jupyterlab
```

#### Option C : Docker (tous systèmes)

Avec [Docker Desktop](https://www.docker.com/products/docker-desktop/) démarré, dans un terminal macOS ou Linux, ou dans PowerShell sous Windows :

```
docker build -t projet5 .
docker run --rm -it -p 127.0.0.1:8888:8888 -v "${PWD}:/projet" projet5
```

Ouvrez ensuite l'adresse affichée dans le terminal qui commence par `http://127.0.0.1:8888/lab?token=`. Le dossier du projet est partagé avec le conteneur : vos modifications sont donc conservées. Si le noyau s'arrête pendant l'exécution, augmentez la mémoire allouée à Docker dans ses réglages.

#### Utiliser VS Code à la place de JupyterLab

1. Suivez l'option A ou B, sans la dernière commande (celle qui lance `jupyterlab`).
2. Dans VS Code, installez les extensions **Python** et **Jupyter** de Microsoft.
3. Ouvrez le dossier `DS_Master_project_5` lui-même (**File > Open Folder**), et non un dossier parent.
4. Ouvrez un notebook, puis cliquez sur le nom du noyau (ou **Select Kernel**) en haut à droite.
5. Choisissez **Python Environments**, puis `.venv` (Python 3.11.9).
6. Exécutez les cellules (voir plus haut le temps et la mémoire nécessaires au notebook 2).

Si `.venv` n'apparaît pas, ouvrez la palette de commandes (`Ctrl+Shift+P`, ou `Cmd+Shift+P` sur Mac), lancez **Developer: Reload Window**, puis recommencez à l'étape 4.

### Vérifier l'environnement

Dans une cellule d'un notebook :

```python
import sys, pandas, numpy, matplotlib, seaborn, sklearn, scipy, plotly, yellowbrick
print(sys.version.split()[0], pandas.__version__, numpy.__version__, matplotlib.__version__,
      seaborn.__version__, sklearn.__version__, scipy.__version__, plotly.__version__, yellowbrick.__version__)
```

Résultat attendu : `3.11.9 1.5.3 1.26.4 3.7.5 0.12.2 1.2.2 1.13.1 5.13.1 1.5`

## Erratum

La présentation est conservée dans sa version d'origine, de même que l'analyse des notebooks. Une relecture a depuis fait apparaître les erreurs ci-dessous.

**Une partie « Correction ajoutée après coup (décembre 2026) » a été ajoutée à la fin des notebooks 2 et 3.** Elle ne fait pas partie du travail d'origine d'avril 2023 et n'apparaît pas dans la présentation. Dans les notebooks 1 et 3, les cellules d'origine n'ont pas été modifiées, en dehors des chemins de fichiers, et leurs résultats sont ceux de 2023. Le notebook 2 a été réexécuté en entier en décembre 2026, avec deux changements décrits plus bas. Sa version de 2023 reste consultable dans [l'historique Git](https://github.com/a-terrien/DS_Master_project_5/blob/1e774b8/Terrien_Audrey_2_notebook_essais_042023.ipynb).

### Notebook 2 : noms de variables décalés

Dans les essais 7, 8, 13, 14 et 15, les variables transformées portent de mauvais noms : le `ColumnTransformer` renvoie les colonnes dans un autre ordre que celui du fichier. **Les groupes de clients sont les mêmes, mais les graphiques qui servent à les décrire sont mal étiquetés.** Pour le modèle retenu :

| Nom affiché (diapo 24) | Nom réel | F-score |
|---|---|---|
| `monetary_value` | `review_length` (longueur des commentaires) | 785 682 |
| `recency` | `frequency` (fréquence d'achat) | 119 618 |
| `delivery_time` | `score` (note) | 107 560 |
| `delay_time` | `delay_time` (retard) | 51 258 |
| `score` | `delivery_time` (délai de livraison) | 3 849 |
| `frequency` | `monetary_value` (montant dépensé) | 382 |
| `review_length` | `recency` (récence) | 32 |

Les profils de la diapo 25 sont à remplacer par ceux-ci, avec la même numérotation :

| Cluster | Clients | Profil corrigé |
|---|---|---|
| 0 | 43 430 | Très satisfaits (5/5), livrés à l'heure, peu ou pas de commentaire |
| 1 | 10 147 | Mécontents (2,4/5) sans aucun retard de livraison, longs commentaires |
| 2 | 21 201 | Avis mitigé (3,5/5), sans retard, peu ou pas de commentaire |
| 3 | 9 896 | Très satisfaits (5/5), avec de longs commentaires |
| 4 | 2 464 | Clients fidèles : 2,1 commandes et 302 réals en moyenne, satisfaits (4,3/5) |
| 5 | 3 184 | Livrés en retard (11 jours en moyenne), mécontents (2,2/5), peu de commentaires |
| 6 | 2 562 | Livrés en retard (12 jours en moyenne), très mécontents (1,6/5), longs commentaires |

### Notebook 2 : recherche d'hyperparamètres sans effet

Dans l'essai 14, la mesure choisie (`mean_squared_error`) ne peut pas être calculée sans valeur à prédire. Tous les scores valent `nan`, et la recherche a gardé le premier tirage au sort. Les paramètres retenus n'ont donc pas été comparés à d'autres.

La correction compare la silhouette du modèle final selon le nombre de groupes :

| Nombre de groupes | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|
| Silhouette moyenne | 0,62 | 0,65 | 0,65 | 0,67 | 0,68 | 0,70 | 0,72 |

Sept groupes sont le meilleur choix parmi les valeurs testées en 2023 (4, 6 et 7), mais pas un optimum.

### Notebook 2 : changements pour pouvoir le réexécuter

Les deux cellules concernées portent un commentaire daté de décembre 2026 :

- **Dendrogramme (partie 2.3)** : il est calculé sur 20 % des clients au lieu de 50 %, car la version d'origine demandait plus de 16 Go de mémoire. La structure du graphique est la même. Le commentaire qui suit décrit la version à 50 %.
- **`label_kmeans7`** : cette variable n'était définie dans aucune cellule, celle qui la créait n'ayant pas été conservée. Une cellule la recrée avec la même méthode que pour les variables RFM.

Les avertissements répétés de la recherche d'hyperparamètres (essai 14) ont été réduits à un exemplaire de chaque.

### Notebook 3 : maintenance tous les 6 mois

Cette conclusion repose sur un ARI de 0,66 en juillet 2017, mesuré une seule fois. Avec 10 graines différentes, cette chute ne se reproduit pas (ARI de 0,90 à 0,95 pour ce mois), et l'ARI moyen est le même avant et après six mois :

| ARI moyen | Mois 2 à 6 | Mois 7 à 20 |
|---|---|---|
| Modèle de janvier 2017 contre modèle du mois | 0,88 | 0,88 |
| Repère : deux modèles du même mois, graines différentes | 0,93 | 0,96 |

Le modèle est donc stable, mais le délai de 6 mois n'est pas démontré. Il serait plus adapté de suivre l'ARI chaque mois et de réentraîner le modèle lorsque la moyenne passe durablement sous un seuil choisi avec Olist.

### Présentation

| Diapo | Ce qui est écrit ou affiché | Correction |
|---|---|---|
| 8 | Panier moyen de 183 réals | 165 réals. 183 est le troisième quartile |
| 10 | Distance moyenne de 590,6 km | 600,5 km. 590,6 est l'écart-type |
| 11 | Délai de livraison moyen d'environ 10 jours | Environ 13 jours. 9,6 est l'écart-type |
| 15 | Clusters 0 et 5 « actifs », clusters 1 et 6 « anciens » | C'est l'inverse : une récence élevée signifie un dernier achat ancien |
| 16, 17 | Meilleur nombre de clusters : 7 | 2, comme le montrent les graphiques et les profils |
| 19 | Silhouette de KMeans inférieure « de peu » à celle de DBSCAN | L'écart est net : 0,33 contre 0,72. Ce sont les scores finaux qui sont proches (0,74 et 0,75) |
| 22 | Recherche des hyperparamètres | Elle n'a comparé aucun modèle, voir plus haut |
| 23, 24, 25 | Résultats du meilleur modèle | Les diapos 23 et 24 ne viennent pas du même entraînement que le tableau de la diapo 25 : le numéro et la taille de certains groupes diffèrent |
| 24 | Noms des variables et des facteurs, « plus grands facteurs » | Noms décalés, voir plus haut. Cinq variables, et non quatre, ont un F-score supérieur à 1000 |
| 25 | Graphiques et description des clusters | Voir les profils corrigés plus haut. Le tableau de moyennes de la diapo est juste |
| 27 | Formule de l'ARI | ARI = (RI − RI attendu) / (RI maximal − RI attendu), où RI est la part des paires de clients classées de la même façon dans les deux partitions |
| 27 | Maintenance tous les 6 mois | Non démontrée, voir plus haut |

### Effet sur les conclusions

| Conclusion | Après relecture |
|---|---|
| KMeans avec 7 groupes | Maintenue, mais 7 n'est pas un optimum |
| Variables qui séparent le mieux les groupes | Remplacées : longueur des commentaires, fréquence, note et retard |
| Description des 7 groupes | Remplacée par les profils corrigés |
| Modèle avec la récence | À nuancer : la récence n'a presque aucun effet sur les groupes |
| Segments stables dans le temps | Maintenue |
| Maintenance tous les 6 mois | Non démontrée |

### Reproductibilité

Une graine est fixée au début des notebooks 2 et 3, mais pas dans le modèle KMeans final. Ses résultats dépendent donc de l'ordre d'exécution des cellules, qui n'était pas linéaire en 2023. En relançant les notebooks, le numéro des groupes et les valeurs d'ARI peuvent différer légèrement de ceux affichés. En réentraînant le modèle retenu avec 8 graines, les groupes sont identiques à ceux de 2023 dans 4 cas, et très proches dans les autres (ARI d'environ 0,93).

La réexécution complète du notebook 2 redonne exactement les 7 groupes de clients de la diapo 25, avec d'autres numéros, et la même silhouette (0,67). Quelques résultats intermédiaires diffèrent de 2023 :

- **KMeans avec les variables RFM (diapo 15)** : 4 et 7 groupes restent les deux meilleurs choix, mais leur ordre s'inverse. Le F-score de la fréquence est de 2 012 327, au lieu de 1 371 603 dans le commentaire.
- **Essais 6, 8, 11 et 13** : le nombre de groupes ou les scores changent.
- **Essai 12** : ses scores s'affichent désormais (silhouette de 0,63), ils manquaient en 2023.
