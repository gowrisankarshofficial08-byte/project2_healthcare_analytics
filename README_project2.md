# 🏥 Healthcare Predictive Analytics — Diabetes Detection

> **Internship Project | Data Science | Codec Technologies**

Predict the risk of diabetes in patients using clinical measurements, with a strong emphasis on ethical data handling and model explainability.

---

## 🎯 Objective

Build a classification model that assists clinicians in identifying patients at high risk of diabetes — using normalized medical records and interpretable machine learning.

---

## 📂 Dataset

| Detail | Info |
|---|---|
| **Name** | Pima Indians Diabetes Dataset |
| **Source** | [UCI / Kaggle](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database) |
| **Rows** | 768 patients |
| **Columns** | 8 clinical features + 1 target |
| **Target** | `Outcome` (1 = Diabetic, 0 = Non-Diabetic) |
| **Population** | Pima Indian women aged 21 and above |

> 💡 A synthetic version is built into the notebook so it runs without any download. Replace one line to use the real dataset.

---

## 🔬 Features

| Feature | Description |
|---|---|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure (mm Hg) |
| SkinThickness | Triceps skinfold thickness (mm) |
| Insulin | 2-hour serum insulin (mu U/ml) |
| BMI | Body mass index |
| DiabetesPedigreeFunction | Genetic diabetes risk score |
| Age | Age in years |

---

## 🛠 Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10 | Core language |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Visualisation |
| Scikit-learn | Preprocessing, models & evaluation |
| Jupyter Notebook | Development environment |

---

## 🧹 Data Preprocessing

- Replaced **physiologically impossible zero values** in Glucose, BMI, BloodPressure, SkinThickness, and Insulin with column medians
- Applied **StandardScaler** normalization for consistent feature ranges
- Used **stratified train/test split** (80/20) to preserve class balance

---

## 🤖 Models Used

| Model | Description |
|---|---|
| Logistic Regression | Interpretable baseline |
| Decision Tree | Rule-based classifier (max depth = 5) |
| Random Forest | Ensemble of 100 trees |
| Gradient Boosting | Sequential boosting classifier |

---

## 📊 Evaluation Metrics

| Metric | Why It Matters |
|---|---|
| **Accuracy** | Overall correctness |
| **Recall** | Catching actual diabetic patients — false negatives are dangerous |
| **Precision** | Avoiding unnecessary alarms |
| **F1-Score** | Balance of precision and recall |
| **ROC-AUC** | Discrimination ability |
| **CV-AUC** | 5-fold cross-validated AUC for robustness |

> 🏆 **Gradient Boosting** achieved the best ROC-AUC. **Recall** is prioritized in healthcare since missing a diabetic patient is more harmful than a false alarm.

---

## 📈 Visualisations Generated

- Feature distributions by diabetes outcome (8 histograms)
- Correlation heatmap across all features
- Performance metrics comparison (bar chart)
- ROC curves for all 4 models
- Confusion matrix for best model
- Feature importance charts (Random Forest + Gradient Boosting)

---

## 🔑 Key Findings

| Rank | Feature | Insight |
|---|---|---|
| 1 | **Glucose** | Strongest single predictor of diabetes |
| 2 | **BMI** | Higher BMI strongly linked to diabetes risk |
| 3 | **Age** | Risk increases significantly after age 40 |

---

## ⚖️ Ethical Considerations

| Area | Practice |
|---|---|
| **Anonymization** | No PII used — clinical measurements only |
| **Informed Consent** | UCI dataset collected with participant consent |
| **Bias Awareness** | Dataset limited to Pima Indian women 21+ — not universally generalizable |
| **Transparency** | Feature importance makes decisions explainable to clinicians |
| **Human Oversight** | Model supports, not replaces, clinical diagnosis |
| **Data Security** | Patient data must be encrypted (HIPAA / DPDP Act compliance) |

---

## 🚀 How to Run

```bash
# 1. Clone the repo
git clone https://github.com/gowrisankarshofficial08-byte/project2_healthcare_analytics.git
cd project2_healthcare_analytics

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn

# 3. Launch notebook
jupyter notebook project2_healthcare_analytics.ipynb
```

---

## 💡 Recommendations

- Use **recall** as the primary threshold metric — prioritize catching diabetic patients
- Collect more **diverse demographic data** to reduce population bias
- Integrate into a **clinical decision support tool** with adjustable risk thresholds
- Retrain the model periodically to prevent **model drift**

---

## 📁 File Structure

```
project2_healthcare_analytics/
├── project2_healthcare_analytics.ipynb   # Main notebook
└── README.md
```

---

## 👤 Author

**Gowrisankarsh**
Data Science Internship — Codec Technologies
📧 vaishali@codectechnologies.in
