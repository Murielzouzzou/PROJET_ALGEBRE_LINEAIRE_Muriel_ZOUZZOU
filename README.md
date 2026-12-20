# Projet de recherche – Algèbre linéaire
## Application de la décomposition en valeurs singulières (SVD) aux systèmes de recommandation

**Étudiante :** Muriel ZOUZZOU  
**Formation :** Master MIASHS – M1  
**Année universitaire :** 2026–2027

## 1. Présentation du projet

Ce projet porte sur l'application de notions d'algèbre linéaire aux systèmes de recommandation, à travers l'étude de la décomposition en valeurs singulières (SVD).

L'objectif est d'étudier comment cette décomposition permet de représenter une matrice utilisateurs-films dans un espace de dimension réduite, puis de l'exploiter pour estimer les notes manquantes et proposer des recommandations de films.

L'étude s'appuie sur le jeu de données **MovieLens 32M**.

## 2. Organisation du dépôt

Le dépôt contient les éléments suivants :

### Rapport
- `RAPPORT_ANALYSE.pdf` : rapport final présentant les fondements mathématiques, la méthodologie, les expérimentations, les résultats et leur interprétation.
- `RAPPORT_TEX.tex` : fichier source LaTeX du rapport.

### Notebook Python
- `Analyse_recommander_notebook_Muriel_ZOUZZOU.ipynb` : notebook contenant les différentes étapes de l'analyse, de la préparation des données à l'évaluation du modèle de recommandation.

### Échantillons de données
- `ratings_500_users.csv`
- `ratings_1000_users.csv`
- `ratings_2000_users.csv`

Ces fichiers correspondent à différents échantillons du jeu de données, utilisés lors des analyses exploratoires et des expérimentations.

### Données originales
Les fichiers suivants proviennent du jeu de données MovieLens 32M :
- `ratings.csv` : évaluations des films par les utilisateurs.
- `movies.csv` : informations sur les films.
- `tags.csv` : étiquettes associées aux films.
- `links.csv` : identifiants externes des films.
- `README` et `checksums` : documentation et informations de vérification du jeu de données.

## 3. Méthodologie

Le travail comprend notamment :
- La préparation et le filtrage des données.
- La construction d'une matrice utilisateurs-films.
- Le centrage des notes par utilisateur.
- L'étude mathématique de la décomposition en valeurs singulières.
- La réduction de dimension par SVD tronquée.
- L'évaluation des prédictions à l'aide des métriques MAE et RMSE.
- La comparaison avec une méthode de référence.
- La génération de recommandations personnalisées.

## 4. Jeu de données

Les données utilisées sont issues de MovieLens 32M, mis à disposition par GroupLens Research.

Source : https://grouplens.org/datasets/movielens/32m/

## 5. Reproduction des analyses

Le notebook peut être ouvert avec Jupyter Notebook ou JupyterLab.

Les principales bibliothèques Python utilisées sont :
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

Les chemins d'accès aux fichiers de données doivent être adaptés à l'emplacement du dépôt sur la machine utilisée.

---

**Projet réalisé individuellement dans le cadre du cours de recherche en algèbre linéaire – Master MIASHS.**
