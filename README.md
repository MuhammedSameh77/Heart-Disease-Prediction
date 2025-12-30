# Heart Disease Prediction Using Machine Learning & Statistical Analysis 🫀

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Jupyter](https://img.shields.io/badge/Tool-Jupyter_Notebook-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview
This project aims to build an automated **Data Science Pipeline** to predict the presence of heart disease in patients. By utilizing the **UCI Heart Disease Dataset**, we applied advanced statistical analysis and machine learning algorithms to assist medical professionals in early diagnosis.

This work was submitted for the **Mathematics for Data Science (AID311)** course at **E-JUST University**.

## 👨‍🎓 Author
**Muhammed Sameh Saber Tawfik** ID: `320230041`  
Department: Artificial Intelligence and Data Science

---

## 🛠️ Methodology Pipeline
The project follows a rigorous data science workflow:

1.  **Data Preprocessing:** - Handling missing values (Median/Mode imputation).
    - Encoding categorical variables.
2.  **Statistical Analysis (Feature Selection):**
    - **ANOVA Test:** To analyze variance in numerical features (e.g., Cholesterol vs. Age).
    - **Chi-Square Test:** To measure dependency between categorical features (e.g., Chest Pain Type).
3.  **Dimensionality Reduction:**
    - Comparison between **PCA** (Unsupervised) and **LDA** (Supervised).
    - **Result:** LDA showed superior class separability.
4.  **Modeling:**
    - Implementation of Rule-based, Probabilistic, and Linear models.

---

## 📊 Experimental Results

We evaluated 6 different models using **10-Fold Cross-Validation**. The **Decision Tree** model achieved the highest performance due to its ability to capture non-linear relationships.

| Model | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Decision Tree (Proposed)** | **85.00%** | **0.84** | **0.86** | **0.85** |
| LDA | 82.00% | 0.81 | 0.82 | 0.82 |
| Logistic Regression | 82.00% | 0.81 | 0.82 | 0.82 |
| Bayesian Network | 80.00% | 0.79 | 0.78 | 0.78 |
| K-Nearest Neighbors | 82.00% | 0.81 | 0.80 | 0.80 |
| Naive Bayes | 78.00% | 0.77 | 0.76 | 0.76 |

---

## 📂 Project Structure
- `Phase2.ipynb`: The main Jupyter Notebook containing code for preprocessing, stats, and modeling.
- `Report.pdf`: Comprehensive documentation of the project.
- `heart_disease_uci.csv`: The dataset used for training and testing.
- `Cover Sheet.pdf`: Official project submission cover.

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/MuhammedSameh77/Heart-Disease-Prediction.git](https://github.com/MuhammedSameh77/Heart-Disease-Prediction.git)
