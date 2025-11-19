# Coronary Artery Disease Prediction using Machine Learning

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Machine Learning](https://img.shields.io/badge/ML-Supervised%20Learning-green.svg)
![Status](https://img.shields.io/badge/Status-Complete-success.svg)

## 📋 Project Overview

A comprehensive machine learning project for predicting coronary artery disease (CAD) and maximum heart rate using clinical patient data. This project implements and compares multiple supervised learning algorithms with rigorous statistical validation.

**Key Achievement**: 81.57% classification accuracy, outperforming published benchmarks on the Cleveland heart disease dataset.

## 🎯 Objectives

1. **Regression Task**: Predict maximum heart rate (thalach) from clinical features
2. **Classification Task**: Diagnose presence of coronary artery disease (binary classification)

## 📊 Dataset

- **Source**: Cleveland Heart Disease Dataset (UCI Machine Learning Repository)
- **Patients**: 298 individuals
- **Features**: 12 clinical and demographic attributes
- **Target Variables**: 
  - Regression: Maximum heart rate achieved (continuous)
  - Classification: CAD presence (binary: 0 = no disease, 1 = disease present)

### Key Features
- Age, sex, chest pain type (cp)
- Resting blood pressure (trestbps)
- Serum cholesterol (chol)
- Maximum heart rate achieved (thalach)
- Exercise-induced angina (exang)
- ST depression (oldpeak)
- Number of major vessels colored by fluoroscopy (ca)

## 🔬 Methods & Models

### Regression Models
- **Regularized Linear Regression (Ridge)** ⭐ Best performer
  - Optimal λ: 35.56
  - Test MSE: 346.94 ± 111.19
  - R²: 0.4043
- **Artificial Neural Network (ANN)**
  - Hidden units: 1-50 (optimized via cross-validation)
  - Test MSE: 372.00 ± 122.76
- **Baseline Model** (mean predictor)

### Classification Models
- **Logistic Regression with L2 Regularization** ⭐ Best performer
  - Test Error: 0.1843 ± 0.0617
  - Accuracy: **81.57%**
  - Optimal λ: 29.76
- **Classification Tree**
  - Max depth: 2-5 (optimized)
  - Test Error: 0.2282 ± 0.0695
- **Baseline Classifier** (majority class)

## 📈 Key Results

### Regression Analysis
- Regularized linear regression significantly outperformed ANN (p = 0.039)
- Age is the strongest negative predictor of heart rate (β = -6.40)
- 40% of variance explained by linear model suggests need for additional features

### Classification Analysis
- Logistic regression achieved 81.57% accuracy (vs. 80.32% in literature)
- No significant difference between logistic regression and decision trees (p = 0.182)
- Both models significantly outperform baseline (p < 0.001)
- Most influential features:
  - Number of diseased vessels (ca): β = -0.53
  - Sex: β = -0.42
  - Chest pain type (cp_0): β = -0.36

### Statistical Validation
- **Two-level cross-validation**: K₁ = K₂ = 10 folds
- **Statistical tests**: Paired t-test (regression), Correlated t-test (classification)
- Proper handling of data leakage through nested CV

## 🛠️ Technical Implementation

### Data Preprocessing
- One-hot encoding for categorical features
- Standardization (z-score normalization)
- Stratified train-test splits
- Missing value handling

### Validation Strategy
```
Outer Loop (K=10): Generalization error estimation
  └─ Inner Loop (K=10): Hyperparameter optimization
```

### Technologies Used
- **Python 3.8+**
- **scikit-learn**: Model implementation and evaluation
- **NumPy & Pandas**: Data manipulation
- **Matplotlib & Seaborn**: Visualization
- **SciPy**: Statistical testing

## 📁 Repository Structure
```
├── code/
│   ├── regression_analysis.py          # Linear regression + ANN comparison
│   └── classification_analysis.py      # Logistic regression + tree classifier
├── data/
│   └── heart_disease_data.csv          # Cleveland dataset
├── reports/
│   ├── Report_1_Exploratory_Analysis.pdf
│   └── Report_2_Model_Comparison.pdf
├── visualizations/
│   ├── correlation_heatmap.png
│   ├── pca_analysis.png
│   └── model_comparison.png
├── requirements.txt
└── README.md
```

## 🚀 Getting Started

### Installation
```bash
# Clone the repository
git clone https://github.com/yourusername/coronary-disease-prediction-ml.git
cd coronary-disease-prediction-ml

# Install dependencies
pip install -r requirements.txt
```

### Usage
```python
# Run regression analysis
python code/regression_analysis.py

# Run classification analysis
python code/classification_analysis.py
```

## 📊 Key Visualizations

1. **Correlation Heatmap**: Shows relationships between clinical features
2. **PCA Analysis**: 10 components needed for 90% variance explanation
3. **Cross-Validation Results**: Fold-by-fold performance comparison
4. **Feature Importance**: Top predictors for both tasks

## 🔍 Key Insights

1. **Regularization provides minimal benefit**: Optimal λ values are low, indicating well-conditioned features with limited multicollinearity

2. **Simpler models perform best**: Complex ANNs and deep trees don't improve over linear models, suggesting missing features rather than complex relationships

3. **Age dominates heart rate but not disease**: Age strongly affects functional capacity but isn't the strongest CAD discriminator

4. **Exercise metrics are critical**: Exercise-induced angina and ST depression appear in both tasks as key predictors

## 📚 Academic Context

This project was completed as part of the Machine Learning course (02452) at the Technical University of Denmark (DTU).

**Team Members**: Francisco Ferro Pereira, Guillermo Quiroga Ocaña, Mauricio Parás Lagunes

## 📖 References

1. Detrano, R. et al. (1989). "International application of a new probability algorithm for the diagnosis of coronary artery disease." *American Journal of Cardiology*, 64(5), 304-310.

2. Friedman, J., Hastie, T., & Tibshirani, R. (2010). "Regularization Paths for Generalized Linear Models via Coordinate Descent." *Journal of Statistical Software*, 33(1), 1-22.

## 📄 License

This project is available for educational and portfolio purposes.


---

⭐ If you find this project useful, please consider starring the repository!
