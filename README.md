# 🏥 Insurance Claim Prediction using Machine Learning (Regression)

## 📌 Project Overview
This project focuses on predicting insurance claim charges using machine learning regression techniques.  
The goal is to help insurance companies estimate future claim costs based on customer demographic and health-related features.

Dataset includes the following columns:
age, sex, bmi, children, smoker, region, charges (target variable).

---

## 🎯 Objectives
- Perform exploratory data analysis (EDA) on insurance data
- Identify key factors affecting insurance charges
- Build regression models to predict claim amount
- Compare model performance using standard evaluation metrics
- Extract business insights for insurance risk assessment

---

## 🛠️ Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- XGBoost

---

## 📊 Exploratory Data Analysis (EDA)

### 1. Distribution of Insurance Charges
- Charges are right-skewed with most customers having lower claims and a small group with very high charges.

### 2. Charges vs Smoker
- Smokers have significantly higher insurance charges compared to non-smokers.

### 3. Charges vs Age
- Insurance charges increase with age, especially for smokers.

### 4. Charges vs BMI
- Higher BMI is associated with higher medical charges.

### 5. Correlation Analysis
- Age shows moderate correlation with charges (~0.30).
- BMI has a positive correlation (~0.20).
- Smoker status is the strongest contributing factor.

---

## 🧮 Data Preprocessing
- Categorical variables (sex, smoker, region) encoded using OneHotEncoder
- Numerical features scaled using StandardScaler
- Train-test split performed for model evaluation

---

## 🤖 Machine Learning Models Used
- Linear Regression  
- Decision Tree Regressor  
- Random Forest Regressor  
- XGBoost Regressor  

---

## 📈 Model Performance

| Model | RMSE | MAE | R² Score |
|------|------|------|---------|
| Linear Regression | 3,359,615.85 | 4181.19 | 0.78 |
| Decision Tree Regressor | 3,785,752.91 | 2939.73 | 0.76 |
| Random Forest Regressor | 2,123,861.43 | 2536.20 | 0.86 |
| XGBoost Regressor | 2,352,459.74 | 2685.79 | 0.85 |

**Best Model:** Random Forest Regressor (highest R² and lowest error)

---

## 📊 Visualizations
- Distribution of insurance charges
- Charges vs smoker
- Charges vs age
- Charges vs BMI
- Correlation heatmap
- Actual vs predicted charges

---

## 🧠 Key Business Insights
- Smoking status is the most influential factor in predicting insurance charges.
- Older customers tend to generate higher claim amounts.
- Higher BMI increases medical costs.
- Random Forest and XGBoost outperform Linear Regression.
- The model can assist insurance companies in pricing policies and identifying high-risk customers.

---

## 🚀 Future Improvements
- Hyperparameter tuning
- Feature importance visualization
- Try Gradient Boosting models
- Deploy model using Streamlit or Flask
- Add SHAP explainability

---

## ✅ Conclusion
This project demonstrates how machine learning regression can be used to estimate insurance claim amounts and support data-driven decision-making in the insurance industry.

