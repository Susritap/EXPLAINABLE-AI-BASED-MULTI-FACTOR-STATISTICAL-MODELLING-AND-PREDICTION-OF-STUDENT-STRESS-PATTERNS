# 🎓 Student Stress Prediction System  
## 📊 Explainable AI-Based Multi-Factor Statistical Modelling

This project focuses on predicting student stress levels using machine learning and explainable AI techniques. It analyzes multiple factors such as psychological, physiological, academic, environmental, and social conditions to classify stress into **Low, Moderate, or High**.

---

## 🚀 Overview

Students experience stress due to various factors like anxiety, poor sleep, academic pressure, and social issues.  
This project builds a **data-driven system** that:

- Predicts student stress levels  
- Identifies key factors causing stress  
- Provides explainable insights using SHAP  
- Ensures model reliability using statistical validation  

---

## 📁 Dataset

- **Dataset Size:** 1100 students  
- **Features:** 20 input features + 1 target  
- **Target Variable:** Stress Level (Low / Moderate / High)  

### Feature Categories:
- **Psychological:** Anxiety, depression, self-esteem  
- **Physiological:** Blood pressure, sleep quality, headache  
- **Environmental:** Noise, safety, living conditions  
- **Academic:** Study load, performance, career concerns  
- **Social:** Peer pressure, social support, bullying  

---

## 🔍 Project Workflow

1. Data Collection & Cleaning  
2. Exploratory Data Analysis (EDA)  
3. Feature Engineering (Domain Scores)  
4. Train-Test Split (80/20)  
5. Model Training  
6. Model Evaluation  
7. Statistical Validation (ANOVA, Cohen’s Kappa)  
8. Model Explainability using SHAP  

---

## 🤖 Models Used

- Logistic Regression  
- Random Forest  
- Gradient Boosting ⭐ (Best Model)  
- XGBoost  

---

## 📈 Model Performance

| Model               | Accuracy |
|--------------------|---------|
| Gradient Boosting  | **89.1%** |
| Logistic Regression| 88.6% |
| Random Forest      | 88.6% |
| XGBoost            | 87.3% |

- All models achieved **>87% accuracy**
- ROC-AUC scores: **0.98 – 0.99 (Excellent performance)**

---

## 📊 Statistical Validation

### ✅ ANOVA Test
- F = 1.22  
- p = 0.3005 (> 0.05)  
➡️ Predictions are stable and consistent  

### ✅ Cohen’s Kappa
- κ = 0.83  
➡️ Strong agreement and high reliability  

---

## 🔎 Explainable AI (SHAP)

SHAP was used to:
- Identify important features  
- Explain individual predictions  
- Improve model transparency  

### Key Influencing Factors:
- Blood Pressure  
- Extracurricular Activities  
- Social Score  
- Academic Performance  
- Anxiety Level  

---

## 📌 Key Insights

- Psychological factors have the strongest impact on stress  
- Poor sleep, headaches, and breathing issues increase stress  
- High peer pressure increases stress, while social support reduces it  
- Early-stage students (low experience) show higher stress  
- Academic load and career concerns contribute significantly  

---

## 💡 Conclusion

- Gradient Boosting is the best-performing model (~89% accuracy)  
- The model is **stable, reliable, and explainable**  
- SHAP helps understand why predictions are made  
- The system can effectively identify stressed students  

---

## 🌐 Deployment Possibilities

- Web or mobile application  
- Integration with college portals  
- Mental health monitoring systems  
- Real-time stress prediction tool  

---

## 🛠️ Technologies Used

- Python  
- Pandas, NumPy  
- Scikit-learn  
- XGBoost  
- SHAP  
- Matplotlib, Seaborn  
