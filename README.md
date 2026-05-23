# Toyota Corolla Price Prediction using Multiple Linear Regression

This repository contains a machine learning project focused on predicting the price of Toyota Corolla cars using Multiple Linear Regression (MLR). The project includes exploratory data analysis (EDA), data preprocessing, model building, evaluation, and regularization techniques such as Ridge and Lasso Regression.

## File Included
- `MLR.ipynb` – Complete regression analysis and model implementation in Jupyter Notebook

---

# Project Objective

The main objective of this project is to build and evaluate multiple linear regression models to predict the price of Toyota Corolla cars based on various vehicle attributes.

---

# Dataset Description

The dataset contains the following variables:

- **Age** – Age of the car in years
- **KM** – Accumulated kilometers driven
- **FuelType** – Type of fuel (Petrol, Diesel, CNG)
- **HP** – Horse Power
- **Automatic** – Transmission type (Yes = 1, No = 0)
- **CC** – Engine cylinder volume in cubic centimeters
- **Doors** – Number of doors
- **Weight** – Weight of the car in kilograms
- **Quarterly_Tax** – Quarterly road tax
- **Price** – Selling price in Euros (Target Variable)

---

# Tasks Performed

## 1. Exploratory Data Analysis (EDA)
Performed detailed analysis to understand dataset characteristics:
- Statistical summaries
- Correlation analysis
- Missing value analysis
- Outlier detection
- Feature relationship visualization

### Visualizations Used
- Histograms
- Boxplots
- Scatter plots
- Correlation heatmaps
- Pair plots

---

## 2. Data Preprocessing
Prepared the dataset for machine learning by:
- Handling missing values
- Encoding categorical variables
- Feature scaling
- Detecting and treating outliers
- Splitting features and target variables

---

## 3. Train-Test Split
Divided the dataset into:
- 80% Training Data
- 20% Testing Data

---

## 4. Multiple Linear Regression Modeling
Built and compared multiple regression models:
- Basic Linear Regression Model
- Improved Regression Model
- Optimized Regression Model

### Model Interpretation
- Interpreted regression coefficients
- Analyzed feature importance
- Examined relationships between predictors and target variable

---

## 5. Model Evaluation
Evaluated model performance using:
- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

---

## 6. Regularization Techniques

### Ridge Regression
Applied Ridge Regression to reduce overfitting and handle multicollinearity.

### Lasso Regression
Applied Lasso Regression for feature selection and regularization.

---

# Interview Questions Covered

## 1. Normalization vs Standardization
Discussed:
- Definition
- Differences
- Importance in machine learning
- Applications in regression models

## 2. Multicollinearity Handling Techniques
Explored methods such as:
- Variance Inflation Factor (VIF)
- Feature Selection
- Ridge Regression
- Lasso Regression
- Dimensionality Reduction

---

# Technologies & Libraries Used
- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# Machine Learning Concepts Covered
- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Feature Engineering
- Multiple Linear Regression
- Model Evaluation
- Ridge Regression
- Lasso Regression
- Regularization
- Multicollinearity

---

# Learning Outcomes
This project helped develop skills in:
- Regression modeling
- Data preprocessing
- Machine learning workflows
- Feature analysis
- Model optimization
- Performance evaluation
- Statistical interpretation

---

# Conclusion
The project demonstrates how multiple linear regression and regularization techniques can be used to predict car prices effectively while handling issues such as overfitting and multicollinearity.

---

# Future Scope
- Advanced feature engineering
- Polynomial regression
- Ensemble learning methods
- Hyperparameter tuning
- Deployment using Streamlit or Flask

---

# Author
Sahithi