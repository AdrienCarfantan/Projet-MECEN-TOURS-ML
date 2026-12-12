# Projet Machine Learning – Prédiction des maladies chroniques

## Présentation

L'objectif est de développer des modèles de Machine Learning capables de prédire la présence d'au moins une maladie chronique à partir de caractéristiques individuelles, comportementales et médicales.

Le travail repose sur le jeu de données *281K Patient Dataset for Multi-Disease Prediction*, disponible sur Kaggle.
Téléchargement de la base de donnée : https://www.kaggle.com/datasets/danishjmeo/281k-patient-dataset-for-multi-disease-prediction/data

## Objectifs

- Explorer et préparer le jeu de données.
- Étudier les relations entre les différentes variables.
- Identifier et éviter les risques de fuite d'information (*data leakage*).
- Construire des modèles de classification binaire.
- Comparer les performances de plusieurs algorithmes.
- Identifier les variables les plus importantes pour la prédiction.

## Méthodologie

Le projet est organisé en trois parties :

### 1. Analyse exploratoire

`01_analyse_exploratoire.ipynb`

- Découverte et description du jeu de données.
- Analyse des variables et de leurs distributions.
- Étude des doublons et des corrélations.
- Nettoyage et préparation des données.

### 2. Modélisation binaire – Modèles linéaires

`02_modelisation_binaire.ipynb`

- Préparation des variables explicatives.
- Construction d'un modèle de référence.
- Entraînement d'une régression logistique.
- Optimisation des hyperparamètres.
- Évaluation des performances.

### 3. Modélisation – Modèles non linéaires

`03_modelisation_non_lineaires.ipynb`

- Entraînement d'un arbre de décision.
- Entraînement d'une forêt aléatoire.
- Entraînement d'un modèle de gradient boosting.
- Comparaison des performances.
- Analyse de l'importance des variables.

## Installation

Cloner le dépôt et installer les dépendances du projet :

```bash
git clone https://github.com/AdrienCarfantan/Projet-MECEN-TOURS-ML.git
```
ajouter les dépendances :

```bash
uv sync
```

## Exécution

Les notebooks doivent être exécutés dans l'ordre :

1. `01_analyse_exploratoire.ipynb`
2. `02_modelisation_binaire.ipynb`
3. `03_modelisation_non_lineaires.ipynb`

## Auteur

- **Stelina Licos**
- **Adrien Carfantan**

## Licence

**CC-BY-SA - Master MECEN 2026-2027**

Projet développé dans le cadre du Master Mecen de l'Université de Tours.
