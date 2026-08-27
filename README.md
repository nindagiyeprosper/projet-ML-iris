# Projet ML — Apprentissage et Reconnaissance (Dataset Iris)
## Description

Ce notebook implémente deux exercices pratiques d'apprentissage automatique sur le dataset **Iris** :

- **Exercice 1  Apprentissage supervisé** : pipeline complet (exploration, prétraitement,
  standardisation, split train/test stratifié) et comparaison de 4 algorithmes de classification :
  - k-NN (k=3, 5, 7)
  - Naive Bayes (Gaussien)
  - Arbre de décision (max_depth=4)
  - Régression Logistique

  Évaluation via accuracy, precision, recall, F1-score, matrices de confusion et courbes ROC (One-vs-Rest).

- **Exercice 2  Apprentissage non supervisé** : clustering **k-means** (k=2, 3, 4), méthode du coude,
  score de silhouette, comparaison aux vraies classes (ARI, NMI), et réduction de dimension via **PCA**
  (4D → 2D) pour la visualisation.

Le notebook est conçu pour s'exécuter intégralement et séquentiellement (`Kernel → Restart & Run All`).

## Structure du dépôt

```
.
├── projet_ML.ipynb      # Notebook principal (les deux exercices implimentées)
├── requirements.txt      # Dépendances Python
├── README.md             # Ce fichier

```

## Installation

```bash
# Cloner le dépôt
git clone https://github.com/<votre-utilisateur>/<nom-du-depot>.git
cd <nom-du-depot>

# Créer un environnement virtuel (recommandé)
python3 -m venv venv
source venv/bin/activate        # Sur Windows : venv\Scripts\activate

# Installer les dépendances
pip install -r requirements.txt
```

## Utilisation

```bash
jupyter notebook projet_ML.ipynb
```

Puis exécuter toutes les cellules dans l'ordre (`Kernel → Restart & Run All`).

## Résultats principaux

- Tous les modèles supervisés atteignent une accuracy élevée sur le test set (l'espèce *setosa* est
  linéairement séparable, *versicolor*/*virginica* se chevauchent partiellement).
- La méthode du coude identifie k=3 comme nombre optimal de clusters, cohérent avec les 3 espèces réelles.
- La PCA (2 composantes) conserve la majorité de la variance du dataset et permet une visualisation 2D
  fidèle à la structure réelle des données.

## dépendances utilisées

- Python 3
- scikit-learn
- pandas / numpy
- matplotlib / seaborn
- Jupyter Notebook

## Auteur: 
**NINDAGIYE Prosper**