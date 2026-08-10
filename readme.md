# 🏠 House Price Prediction using Machine Learning

An end-to-end Machine Learning project that predicts house prices using the **Ames Housing Dataset**. This project covers the complete ML workflow—from data cleaning and exploratory data analysis (EDA) to feature engineering, model building, hyperparameter tuning, dimensionality reduction, and model comparison.

---

## 📌 Project Overview

The objective of this project is to build a robust regression model capable of accurately predicting house sale prices based on various property features.

The project follows industry-standard machine learning practices:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Data Preprocessing
- Model Training
- Hyperparameter Tuning
- Model Evaluation
- Model Comparison
- Model Selection

---

## 📂 Project Structure

```
House_Price_Prediction/
│
├── data/
│
├── notebooks/
│
├── output/
│   ├── plots/
│   ├── model_comparison.csv
│   └── tuned_svr.pkl
│
├── reports/
│
├── README.md
├── requirements.txt
└── House_Price_Prediction.ipynb
```

---

# 📊 Exploratory Data Analysis

The following analyses were performed:

- Dataset Overview
- Missing Value Analysis
- Duplicate Detection
- Data Type Inspection
- Descriptive Statistics
- Target Variable Analysis
- Numerical Feature Analysis
- Categorical Feature Analysis
- Correlation Heatmap
- Outlier Detection
- Distribution Analysis

---

# 🛠 Feature Engineering

Several new features were created to improve model performance.

### Age Features

- HouseAge
- RemodelAge
- GarageAge

### Area Features

- TotalSF
- TotalPorchArea

### Bathroom Feature

- TotalBathrooms

### Binary Features

- HasGarage
- HasBasement
- HasFireplace

Several redundant features were removed after feature engineering to reduce multicollinearity.

---

# ⚙ Data Preprocessing

### Numerical Features

- Median Imputation
- Standard Scaling

### Categorical Features

- Most Frequent Imputation
- One-Hot Encoding

### Pipeline

- ColumnTransformer
- Scikit-Learn Pipeline

---

# 🤖 Machine Learning Models

The following regression models were implemented and compared:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Support Vector Regressor (SVR)

---

# 🔍 Hyperparameter Tuning

### Decision Tree

- max_depth
- min_samples_split
- min_samples_leaf
- max_features

---

### Random Forest

- n_estimators
- max_depth
- min_samples_split
- min_samples_leaf
- max_features

---

### Support Vector Regression

- C
- gamma
- epsilon

---

# 📈 PCA Experiment

Principal Component Analysis (PCA) was evaluated to investigate whether dimensionality reduction improves prediction performance.

### Results

- Reduced numerical features from **27 → 20 principal components**
- Preserved **96%** of the dataset variance
- No significant improvement in model performance
- Original engineered features produced better overall results

Therefore, PCA was **not included in the final model**.

---

# 📊 Model Evaluation Metrics

Models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score
- Cross Validation
- Train/Test Comparison

---

# 🏆 Final Model Comparison

| Model | Train R² | Test R² | CV Mean |
|--------|---------:|---------:|---------:|
| Linear Regression | 0.9426 | 0.9101 | 0.8224 |
| Decision Tree | 0.8343 | 0.8138 | 0.7738 |
| Random Forest | 0.9831 | 0.8885 | 0.8717 |
| **Support Vector Regression (SVR)** | **0.9442** | **0.9112** | **0.9025** |

---

# ✅ Final Model

After comparing all models, the **Support Vector Regressor (SVR)** was selected as the final model because it achieved:

- Highest Test R² Score
- Highest Cross Validation Score
- Lowest Mean Absolute Error

---

# 📦 Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Joblib

---

# 🚀 How to Run

Clone the repository

```bash
git clone https://github.com/yourusername/House_Price_Prediction.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

---

# 📌 Key Learnings

This project demonstrates practical experience in:

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- Feature Selection
- Machine Learning Pipelines
- Model Evaluation
- Hyperparameter Tuning
- Cross Validation
- Principal Component Analysis (PCA)
- Model Comparison
- Regression Algorithms

---
# 📝 Note: 

This model was trained on the Ames Housing dataset and is intended for demonstration and educational purposes. Predictions for properties outside the original dataset's market, such as Indian properties, may not accurately represent local market prices.
# 👨‍💻 Author

**Anwar Ansari**

MCA Student | Machine Learning & Data Analytics Enthusiast

GitHub: (https://github.com/Anwar6777)

---

⭐ If you found this project useful, consider giving it a star.
