# 🧬 Estimation de l'Âge Biologique à Partir de Données Dermatologiques

## 📋 Description du Projet

Ce projet vise à développer un modèle de régression capable de prédire l'âge biologique d'un patient à partir de données dermatologiques. L'objectif est de maîtriser les techniques de préparation, de modélisation et d'évaluation des données médicales.

## 🎯 Objectifs

- Développer un modèle de régression pour prédire l'âge biologique
- Maîtriser les techniques de préparation et de modélisation des données (Data Science)
- Analyser l'impact des caractéristiques dermatologiques sur la prédiction de l'âge
- Comparer différents algorithmes de régression

## 📊 Dataset

Le dataset utilisé contient des données dermatologiques incluant :
- Variables binaires représentant des symptômes dermatologiques
- Âge des patients (variable cible)
- Classe de maladie dermatologique

## 🔧 Préparation des Données

### 1. Nettoyage
- Suppression des valeurs manquantes
- Élimination des doublons
- Analyse descriptive des données

### 2. Analyse Exploratoire
- Distribution de l'âge
- Visualisation des relations entre variables et classes
- Matrices de corrélation
- Analyse VIF (Variance Inflation Factor) pour détecter la multicolinéarité

### 3. Sélection de Features
- Suppression des features faiblement corrélées avec l'âge :
  - `erythema`, `scaling`, `exocytosis`, `hyperkeratosis`, `spongiosis`, etc.
- Suppression des features avec VIF élevé (multicolinéarité) :
  - `band-like_infiltrate`, `polygonal_papules`, `saw-tooth_appearance_of_retes`, `focal_hypergranulosis`

### 4. Normalisation
- Application de `StandardScaler` pour normaliser les variables

## 🤖 Modèles Testés

### 1. Régression Linéaire
- **MAE** : 11.10 ans
- **RMSE** : 13.35 ans
- **R²** : 0.074 (7.4%)

### 2. Régression Polynomiale (degré 2)
- Utilisation de `PolynomialFeatures` pour capturer les relations non-linéaires

### 3. Random Forest
- **MAE** : 11.64 ans
- **RMSE** : 13.47 ans
- **R²** : 0.058 (5.8%)
- Analyse de l'importance des features

### 4. Lasso Regression
- **R²** : 0.054 (5.4%)
- Sélection automatique de variables par régularisation L1

### 5. Ridge Regression
- **R²** : 0.085 (8.5%)
- Régularisation L2 pour réduire l'overfitting

### 6. Support Vector Regression (SVR)
- **MAE** : ~11 ans
- **R²** : 0.087 (8.7%)
- Optimisation des hyperparamètres par GridSearchCV
- Noyaux testés : RBF et linéaire

### 7. Réseau de Neurones (Keras)
- Architecture : 128 → 64 → 1
- Activation : ReLU
- Optimiseur : Adam
- **MAE** : 11-12 ans
- **R²** : ~0

## 📈 Visualisations

- Distribution de l'âge
- Histogrammes des features par classe et par groupe d'âge
- Boxplots pour analyser les valeurs atypiques
- Pairplots pour les relations croisées
- Matrice de corrélation (heatmap)
- Graphiques "Predicted vs Actual Age" pour chaque modèle
- Importance des features (Random Forest)

## 💡 Résultats et Conclusions

### Performances
Tous les modèles testés montrent des performances similaires et relativement faibles :
- **MAE moyenne** : ~11-12 ans
- **R² maximum** : 0.087 (8.7%) avec SVR

### Constat Principal
**Les caractéristiques dermatologiques seules ne permettent pas de prédire efficacement l'âge biologique.**

### Raisons Possibles
1. Les symptômes dermatologiques ne sont pas suffisamment corrélés à l'âge
2. L'âge biologique dépend de nombreux autres facteurs non inclus dans le dataset
3. Manque de features pertinentes (facteurs génétiques, mode de vie, etc.)
4. Dataset potentiellement limité en taille ou en diversité

### Pistes d'Amélioration
- Enrichir le dataset avec d'autres variables (génétiques, environnementales)
- Collecter plus de données pour améliorer la généralisation
- Explorer des techniques d'ensemble plus sophistiquées
- Considérer des approches de feature engineering avancées

## 🛠️ Technologies Utilisées

- **Python 3.x**
- **Pandas** : Manipulation des données
- **NumPy** : Calculs numériques
- **Matplotlib & Seaborn** : Visualisations
- **Scikit-learn** : Modèles de machine learning
- **TensorFlow/Keras** : Réseau de neurones
- **Statsmodels** : Analyse VIF

## 📦 Installation
```bash
# Cloner le repository
git clone https://github.com/votre-username/age-biologique-prediction.git
cd age-biologique-prediction

# Installer les dépendances
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow statsmodels