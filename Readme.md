# Biological Age Estimation from Dermatological Data

## Project Description
This project aims to develop a regression model capable of predicting a patient’s biological age based on dermatological data. The goal is to master data preparation, modeling, and evaluation techniques in a medical data science context.

## Objectives
- Develop a regression model to predict biological age
- Master data preprocessing and modeling techniques (Data Science)
- Analyze the impact of dermatological features on age prediction
- Compare different regression algorithms

## Dataset
The dataset contains dermatological data including:
- Binary variables representing dermatological symptoms
- Patient age (target variable)
- Dermatological disease class

## Data Preparation

### 1. Data Cleaning
- Remove missing values
- Eliminate duplicates
- Perform descriptive data analysis

### 2. Exploratory Data Analysis (EDA)
- Age distribution
- Visualization of relationships between features and classes
- Correlation matrix
- VIF (Variance Inflation Factor) analysis to detect multicollinearity

### 3. Feature Selection
- Removal of features weakly correlated with age:
  erythema, scaling, exocytosis, hyperkeratosis, spongiosis, etc.
- Removal of features with high VIF (multicollinearity):
  band-like_infiltrate, polygonal_papules, saw-tooth_appearance_of_retes, focal_hypergranulosis

### 4. Normalization
- Apply StandardScaler to normalize variables

## Models Tested

### 1. Linear Regression
- MAE: 11.10 years
- RMSE: 13.35 years
- R²: 0.074 (7.4%)

### 2. Polynomial Regression (degree 2)
- Used PolynomialFeatures to capture non-linear relationships

### 3. Random Forest
- MAE: 11.64 years
- RMSE: 13.47 years
- R²: 0.058 (5.8%)
- Feature importance analysis

### 4. Lasso Regression
- R²: 0.054 (5.4%)
- Automatic feature selection using L1 regularization

### 5. Ridge Regression
- R²: 0.085 (8.5%)
- L2 regularization to reduce overfitting

### 6. Support Vector Regression (SVR)
- MAE: ~11 years
- R²: 0.087 (8.7%)
- Hyperparameter optimization using GridSearchCV
- Kernels tested: RBF and linear

### 7. Neural Network (Keras)
- Architecture: 128 → 64 → 1
- Activation: ReLU
- Optimizer: Adam
- MAE: 11–12 years
- R²: ~0

## Visualizations
- Age distribution
- Feature histograms by class and age group
- Boxplots for outlier analysis
- Pairplots for feature relationships
- Correlation matrix (heatmap)
- Predicted vs Actual Age plots for each model
- Feature importance plots (Random Forest)

## Results and Conclusions

### Performance
All tested models show similar and relatively low performance:
- Average MAE: ~11–12 years
- Best R²: 0.087 (8.7%) with SVR

### Key Insight
Dermatological features alone are not sufficient to accurately predict biological age.

### Possible Reasons
1. Dermatological symptoms are not strongly correlated with age
2. Biological age depends on many external factors not included in the dataset
3. Lack of relevant features (genetic, lifestyle, environmental factors)
4. Dataset size or diversity may be limited

### Future Improvements
- Enrich the dataset with additional variables (genetic, environmental, lifestyle)
- Collect more data to improve generalization
- Explore more advanced ensemble techniques
- Apply advanced feature engineering methods

## Technologies Used
- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- Statsmodels

## Installation
# Clone the repository
git clone https://github.com/your-username/age-biological-prediction.git
cd age-biological-prediction

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow statsmodels
