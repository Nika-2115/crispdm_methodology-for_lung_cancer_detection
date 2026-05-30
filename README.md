# 🫁 Pulmonary Disease Prediction Using Machine Learning

A machine learning project that predicts the likelihood of pulmonary disease using patient health, lifestyle, and symptom data. The project follows the CRISP-DM methodology and evaluates multiple classification algorithms to identify high-risk individuals and support early diagnosis.

## 🚀 Project Overview

Pulmonary diseases, particularly lung cancer, are often diagnosed at advanced stages, reducing treatment effectiveness. This project leverages machine learning techniques to predict disease risk based on clinical and lifestyle indicators, enabling earlier intervention and improved healthcare outcomes.

## 🎯 Objectives

- Predict the presence of pulmonary disease using patient data.
- Compare multiple machine learning classification models.
- Identify the most influential health indicators.
- Build a deployment-ready predictive pipeline.
- Support data-driven healthcare decision-making.

## 📊 Dataset

The dataset contains **5,000 patient records** with **17 features** related to:

- Age
- Gender
- Smoking habits
- Alcohol consumption
- Mental stress
- Pollution exposure
- Energy levels
- Oxygen saturation
- Breathing issues
- Chest tightness
- Family history
- Other health indicators

### Target Variable

- `PULMONARY_DISEASE`
  - YES → Disease Present
  - NO → Disease Absent

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- XGBoost
- Matplotlib
- Seaborn
- Pickle

## 🤖 Machine Learning Models

The following models were trained and evaluated:

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost
- Support Vector Machine (SVM)
- Naive Bayes

## 📈 Results

| Model | Accuracy | F1 Score | ROC AUC |
|---------|----------|----------|----------|
| Random Forest | 93.7% | 0.9208 | 0.9927 |
| Decision Tree | 93.3% | 0.9155 | 0.9764 |
| XGBoost | 92.1% | 0.9001 | 0.9594 |
| Logistic Regression | 89.3% | 0.8674 | 0.9164 |
| SVM | 89.3% | 0.8674 | 0.9135 |
| Naive Bayes | 86.2% | 0.8333 | 0.8928 |

🏆 **Best Model:** Random Forest Classifier

## 🔍 Key Insights

The most influential features for prediction were:

1. Oxygen Saturation
2. Smoking Habits
3. Chest Tightness
4. Throat Discomfort
5. Breathing Difficulties

## 📂 Project Structure

```text
Pulmonary-Disease-Prediction/
│
├── data/
├── notebooks/
├── models/
├── src/
├── reports/
├── requirements.txt
├── README.md
└── LICENSE
