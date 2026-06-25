# 🎗️ Breast Cancer Prediction using Machine Learning

> Predicting malignant vs benign breast tumors using clinical cell nuclei measurements.
> End-to-end data science project with EDA, preprocessing, and 4 ML models compared.

---

## 📊 Results

| Model | Accuracy | AUC Score |
|---|---|---|
| Logistic Regression | 94.74% | 0.9921 |
| Random Forest | 94.74% | 0.9888 |
| **XGBoost** ⭐ | **96.49%** | **0.9897** |
| SVM | 95.61% | 0.9911 |

🏆 **Best Model: XGBoost with 96.49% accuracy**

---

## 📁 Project Structure

- data/ — Dataset files
- notebooks/01_eda.ipynb — Exploratory Data Analysis
- notebooks/02_preprocessing.ipynb — Preprocessing & Feature Selection
- notebooks/03_modeling.ipynb — Model Building & Comparison
- visuals/ — Saved charts
- requirements.txt

---

## 🔍 Dataset

- **Source:** Wisconsin Breast Cancer Dataset (sklearn)
- **Samples:** 569 patients
- **Features:** 30 numerical features from cell nuclei measurements
- **Target:** Malignant (0) vs Benign (1)
- **Class split:** 37.3% Malignant | 62.7% Benign

---

## 🔬 Project Workflow

### 1️⃣ Exploratory Data Analysis
- Class distribution analysis
- Feature distribution plots
- Correlation heatmap
- Boxplots by class

### 2️⃣ Preprocessing
- 80/20 stratified train/test split
- Standard scaling (mean=0, std=1)
- Feature selection — reduced from 30 to top 10 features

### 3️⃣ Top 10 Features Selected

| Rank | Feature | F-Score |
|---|---|---|
| 1 | worst concave points | 795.22 |
| 2 | worst perimeter | 719.60 |
| 3 | mean concave points | 703.36 |
| 4 | worst radius | 687.43 |
| 5 | mean perimeter | 565.49 |

### 4️⃣ Models Built and Compared
- Logistic Regression
- Random Forest
- XGBoost ⭐ (Best)
- Support Vector Machine (SVM)

---

## 🛠️ Tech Stack

- Python 3.13
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn

---

## 🚀 How to Run

1. Clone the repo
2. Run pip install -r requirements.txt
3. Open Jupyter Notebook
4. Run notebooks in order: 01 → 02 → 03

---

## ⚠️ Disclaimer

This project is for educational purposes only and should NOT be used for real medical diagnosis.

---

## 👤 Author

**Ronak Kashyap** | [GitHub](https://github.com/barcaboi17)
