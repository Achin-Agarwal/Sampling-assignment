# 💳 Credit Card Fraud Detection Using Sampling Techniques and Machine Learning

## 📌 Project Overview

This project focuses on **credit card fraud detection** using machine learning techniques applied to a **highly imbalanced dataset**.  
Since fraudulent transactions are extremely rare compared to legitimate ones, the project emphasizes the importance of **sampling strategies** and evaluates how different **classification models** perform under these techniques.

The primary objective is to **identify the optimal combination of sampling method and machine learning model** that achieves the highest prediction accuracy.

---

## 🎯 Objectives

- Address severe **class imbalance** in credit card transaction data  
- Apply **SMOTE (Synthetic Minority Over-sampling Technique)** for data balancing  
- Implement and compare **five different sampling techniques**  
- Evaluate **five machine learning classifiers** across all sampling methods  
- Identify the **best sampling technique for each model**

---

## 📊 Dataset Information

- **Dataset:** Credit Card Transaction Dataset  
- **Total Records:** 772 transactions  
- **Features:**
  - 30 numerical features  
  - `V1`–`V28` (anonymized PCA-transformed features)  
  - `Time`, `Amount`  
- **Target Variable:**
  - `Class = 0` → Legitimate transaction  
  - `Class = 1` → Fraudulent transaction  

---

## ⚖️ Key Challenge → Class Imbalance

### 🔴 Original Dataset Distribution (Highly Imbalanced)

- Legitimate transactions (Class 0): **763 (98.8%)**
- Fraudulent transactions (Class 1): **9 (1.2%)**

Such extreme imbalance causes most machine learning models to **bias toward the majority class**, making fraud detection unreliable without proper preprocessing.

---

### 🟢 After SMOTE Oversampling (Balanced Dataset)

- Class 0: **763 (50%)**
- Class 1: **763 (50%)**
- **Total Samples:** 1,526

SMOTE generates **synthetic minority class samples**, ensuring balanced class representation without duplicating existing records.

---

## 🔄 Workflow Summary

### 1️⃣ Data Inspection and Preprocessing

- Loaded the credit card transaction dataset  
- Separated features (`X`) and target variable (`y`)  
- Visualized class imbalance using a **count plot**  
- Applied **SMOTE only on training data**  
- Generated a **balanced dataset** for fair model training  

---

### 2️⃣ Sampling Techniques Implemented

| Sampling Method     | Description                    | Implementation Details                     |
|---------------------|--------------------------------|--------------------------------------------|
| Random Sampling     | Random selection of records    | 80% selection without replacement          |
| Stratified Sampling | Preserves class distribution   | Maintains 50:50 class ratio                |
| Bootstrap Sampling  | Sampling with replacement      | Same size as original dataset              |
| Systematic Sampling | Selects every k-th record      | k = 2 (every second record)                |
| Cluster Sampling    | Samples grouped clusters       | Dataset divided into 3 clusters            |

Each technique generates a **new training subset** from the balanced dataset.

---

### 3️⃣ Machine Learning Models Used

- **Logistic Regression** (`max_iter = 1000`)
- **Decision Tree Classifier**
- **Random Forest Classifier** (`n_estimators = 50`)
- **Support Vector Machine (SVM)** with RBF kernel
- **Gaussian Naive Bayes**

All models are trained on **sampled training data** and evaluated on the **same test set** for fairness.

---

### 4️⃣ Experimental Design

- Created **5 independent random samples** (80% each)  
- Applied **all 5 sampling techniques** to each sample  
- Trained **5 machine learning models** on every sampled dataset  
- Used a **70–30 train–test split**

**Total Experiments Conducted:**


This ensures **robustness** and reduces randomness bias.

---

## 📈 Results Summary

### 🏆 Top Performing Configurations

| Rank | Configuration                                      | Accuracy |
|-----:|----------------------------------------------------|----------|
| 🥇 1 | Sample 1 · Stratified Sampling · Random Forest     | **99.73%** |
| 🥈 2 | Sample 2 · Random Sampling · Random Forest         | 99.46% |
| 🥈 2 | Sample 4 · Stratified Sampling · Random Forest     | 99.46% |
| 🥈 2 | Sample 4 · Bootstrap Sampling · Random Forest      | 99.46% |
| 🥉 3 | Sample 3 · Bootstrap Sampling · Random Forest      | 99.18% |

---

### ✅ Best Sampling Technique per Model

| Model               | Best Sampling Method | Accuracy |
|---------------------|----------------------|----------|
| Logistic Regression | Bootstrap Sampling   | 94.55% |
| Decision Tree       | Random Sampling      | 98.64% |
| Random Forest       | Stratified Sampling  | **99.73%** |
| SVM                 | Bootstrap Sampling   | 73.02% |
| Naive Bayes         | Stratified Sampling  | 88.56% |

---

### 7️⃣ Model Evaluation Metrics

For every model and sampling combination, the following metrics were computed:

- Accuracy Score  
- Confusion Matrix  
- Classification Report (Precision, Recall, F1-score)  

Confusion matrices highlight:
- True Positives (correct fraud detection)  
- False Positives (normal transactions flagged as fraud)  
- False Negatives (missed fraud cases)  

---

### 8️⃣ Results Comparison

- All results stored in a dictionary  
- Converted into a **sorted DataFrame**  
- Best sampling technique selected for each model based on accuracy  

---

## 🔍 Key Findings

- **Random Forest** consistently achieves the highest accuracy (**99.73%**)  
- **Stratified Sampling** produces the most stable and reliable results  
- **Bootstrap Sampling** improves performance of linear models  
- **SVM** underperforms and requires extensive tuning  
- Sampling impact varies depending on model architecture  

---

## 🧠 Learning Takeaways

- Imbalanced datasets can severely mislead ML models  
- Sampling is essential for fraud detection  
- No single model is universally best  
- Evaluation must go beyond accuracy  

---

## 📌 Conclusion

This project demonstrates how **sampling techniques combined with machine learning models** significantly enhance fraud detection performance and provides a structured approach to solving **real-world imbalanced classification problems**.

---

## 👤 Author

**Achin Agarwal**  
**Roll No:** 102316011  

**Domain:** Machine Learning | Data Science | Fraud Detection
