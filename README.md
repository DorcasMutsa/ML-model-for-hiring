# Salary Prediction Model for HR Department  

## Project Overview  
This project helps HR departments **predict salaries** for job candidates based on:  
- **Experience** (years)  
- **Written Test Score** (out of 10)  
- **Interview Score** (out of 10)  

A **machine learning regression model** is trained on historical hiring data (`hiring.csv`) to automate salary decisions.  

---

## Dataset  
File: `hiring.csv`  
Columns:  
1. `experience`: Years of experience (numeric or categorical)  
2. `test_score`: Written test score (0–10)  
3. `interview_score`: Interview score (0–10)  
4. `salary`: Salary offered (target variable)  

---

## How to Use  
### 1. Run in Google Colab  
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DorcasMutsa/ML-model-for-hiring/blob/main/MLHiring.ipynb)  

---

## Steps  
1. **Data Preprocessing**  
   - Handle missing values.  
   - Convert categorical experience (e.g., "2 yr") to numeric.  

2. **Exploratory Data Analysis (EDA)**  
   - Analyze correlations between features and salary.  
   - Visualize relationships (e.g., salary vs. experience).  

3. **Model Training**  
   - **Linear Regression** model trained on `experience`, `test_score`, and `interview_score`.  

4. **Predictions**  
   - Predict salaries for new candidates:  
     - **2 yr experience, 9 test score, 6 interview score** → **$59392.78**  
     - **12 yr experience, 10 test score, 10 interview score** → **$81119.79**  

---

## Results  
- **Mean Absolute Error (MAE)**: ~$14776.636590516402 (model accuracy metric).  
- **Key Insights**:  
  - Higher experience and test/interview scores lead to higher salaries.  
  - The model automates salary decisions for HR.  

---
