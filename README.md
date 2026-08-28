# <center>Projet ML  Apprentissage et Reconnaissance (avec le Dataset "Iris")</center>

## 📋 Description

Le présent notebook Jupyter implémente deux exercices pratiques d'apprentissage automatique sur le dataset
**Iris** (150 échantillons, 3 classes) :

- **Exercice 1  Pipeline de classification supervisée** : exploration, prétraitement,
  standardisation, split train/test stratifié, et comparaison de 4 algorithmes de classification :
  - k-NN (k=3, 5, 7);
  - Naive Bayes (Gaussien);
  - Arbre de décision (max_depth=4);
  - Régression Logistique

  Évaluation via accuracy, precision, recall, F1-score, matrices de confusion et courbes ROC (One-vs-Rest).

- **Exercice 2  Clustering non supervisé** : k-means (k=2, 3, 4), méthode du coude,
  score de silhouette, comparaison aux vraies classes (ARI, NMI), et réduction de dimension via PCA
  (4D → 2D) pour la visualisation.

Le notebook est conçu pour s'exécuter intégralement et séquentiellement (`Kernel → Restart & Run All`).
Tous les graphiques s'affichent directement dans le notebook.

## 📁 Structure du dépôt

```
├── projet_ML.ipynb      # Notebook principal (les deux exercices)
├── requirements.txt      # Dépendances Python
├── README.md              # Ce fichier

```
### Structure interne du notebook

```
projet_ML.ipynb
├── 1. Import des bibliothèques
├── 2. Exercice 1  Classification
│   ├── Étape 1 : Exploration
│   ├── Étape 2 : Prétraitement 
│   ├── Étape 3 : Modèles 
│   └── Étape 4 : Analyse
└── 3. Exercice 2  Clustering
    ├── Étape 1 : K-means 
    ├── Étape 2 : Évaluation 
    └── Étape 3 : PCA
```
## 🚀 Installation

### 1. Installer Python

Téléchargez Python 3.10+ depuis : https://www.python.org/downloads/

### 2. Cloner le dépôt et créer un environnement virtuel (recommandé)

```bash
git clone https://github.com/<votre-utilisateur>/<nom-du-depot>.git
cd <nom-du-depot>

python3 -m venv venv
source venv/bin/activate        # Sur Windows : venv\Scripts\activate
```

### 3. Installer les dépendances

```bash
pip install -r requirements.txt
```

Ou directement, sans fichier requirements :

```bash
pip install scikit-learn numpy pandas matplotlib seaborn jupyter
```

> ⚠️ **Attention :** utilisez `scikit-learn` et non `sklearn` pour l'installation.

### 4. Vérifier l'installation

```bash
python -c "import sklearn; print('OK')"
```

## ▶️ Exécution

### Méthode 1 : Jupyter Notebook (recommandé)

```bash
jupyter notebook
```
Ouvrir `projet_ML.ipynb`, puis `Kernel → Restart & Run All` (ou `Cell → Run All`).

### Méthode 2 : JupyterLab

```bash
jupyter lab
```
Ouvrir `projet_ML.ipynb`, puis `Run → Run All Cells`.

### Méthode 3 : VS Code

Ouvrir VS Code → ouvrir `projet_ML.ipynb` → cliquer sur **Run All**.

## 📚 Dépendances

| Bibliothèque | Commande d'installation |
|---|---|
| scikit-learn | `pip install scikit-learn` |
| numpy | `pip install numpy` |
| pandas | `pip install pandas` |
| matplotlib | `pip install matplotlib` |
| seaborn | `pip install seaborn` |
| jupyter | `pip install jupyter` |

## 🛠️ Résolution des problèmes

**Erreur : `sklearn is deprecated`**
```bash
pip uninstall sklearn scikit-learn -y
pip install scikit-learn
```

**Erreur : `Module not found`**
```bash
pip install nom_du_module
```

**Le notebook ne s'affiche pas / Jupyter ne démarre pas**
```bash
pip install --upgrade jupyter
```

## 📊 Résultats principaux

- Tous les modèles supervisés atteignent une accuracy élevée sur le test set (l'espèce *setosa* est
  linéairement séparable, *versicolor*/*virginica* se chevauchent partiellement).
- La méthode du coude identifie k=3 comme nombre optimal de clusters, cohérent avec les 3 espèces réelles.
- La PCA (2 composantes) conserve la majorité de la variance du dataset et permet une visualisation 2D
  fidèle à la structure réelle des données.

## Licence

il s'agit d'un projet académique à usage éducatif

## Auteur 
**NINDAGIYE Prosper**
  GitHub: @nindagiyeprosper