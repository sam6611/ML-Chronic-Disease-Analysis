# 🧠 ML Chronic Disease Analysis

This project focuses on analyzing the **U.S. Chronic Disease Indicators** dataset using machine learning techniques.  
The work covers data exploration, preprocessing, supervised and unsupervised modeling, and performance evaluation to gain practical insights from real-world healthcare data.

---

## 📌 Objectives
- Explore and understand patterns within chronic disease data
- Address missing values and prepare data for modeling
- Apply supervised and unsupervised machine learning techniques
- Evaluate and compare model performance using suitable metrics

---

## 🗂 Dataset
- **Source:** U.S. Chronic Disease Indicators  
- **Sample Size:** 80,000 records (sampled for efficient processing)  
- **Data Type:** Numerical and categorical features  

---

## 🔍 Exploratory Data Analysis (EDA)

### Feature Distribution Analysis
The following visualization shows the distribution of key numerical features, helping identify skewness, spread, and overall data behavior.

<img width="1233" height="634" alt="feature_distributions" src="https://github.com/user-attachments/assets/cda93104-9c21-4bf9-a27e-50673c4973b1" />

---

### Boxplot Analysis
Boxplots are used to examine feature ranges and detect potential outliers across numerical variables.

<img width="1209" height="575" alt="boxplots_all_features" src="https://github.com/user-attachments/assets/15088685-4f6c-4a21-aeab-9f107b22033c" />

---

### Correlation Analysis
This correlation matrix highlights relationships between numerical features and helps identify dependencies within the dataset.

<img width="822" height="707" alt="correlation_matrix" src="https://github.com/user-attachments/assets/1c62a754-919f-4530-aa8c-d9ed99218d8f" />

---

## 🛠 Data Preprocessing

### Missing Value Analysis
An overview of missing values across features, used to guide appropriate imputation strategies and improve data quality.

<img width="1203" height="530" alt="missing_values_analysis" src="https://github.com/user-attachments/assets/85655214-b419-41dd-87c3-271ad5cc7cb7" />

---

## 🎯 Target Variable Analysis

The target variable distribution and associated outliers are analyzed to understand variability and skewness before applying supervised learning models.

<img width="1202" height="427" alt="target_distribution_outliers" src="https://github.com/user-attachments/assets/3da43edc-4930-4b91-88f5-cac675a07cc0" />

---

## 🤖 Models Implemented

### Supervised Learning
- Linear Regression  
- Random Forest Regressor  

### Unsupervised Learning
- K-Means Clustering  
- Hierarchical Clustering  

---

## 🔎 Unsupervised Learning Visualization

### Hierarchical Clustering (Dendrogram)
The dendrogram illustrates how data points are grouped hierarchically, providing insight into natural cluster formation without predefined labels.

<img width="801" height="403" alt="hierarchical_dendrogram" src="https://github.com/user-attachments/assets/c8ba0185-df00-48c3-a31b-32a7940b7e64" />

---

## 📊 Model Evaluation

Model performance is compared using relevant evaluation metrics, including **R² Score** for supervised learning and **Silhouette Score** for clustering.

<img width="801" height="481" alt="model_performance_comparison" src="https://github.com/user-attachments/assets/3891ca4e-eb14-431b-99aa-b2234e081c18" />

---

## 🏆 Conclusion
- Random Forest Regressor produced the strongest results among supervised models.
- Clustering techniques revealed meaningful groupings in the data, with K-Means showing slightly better separation.
- Careful preprocessing and exploratory analysis played a key role in improving model reliability and interpretability.

---

## 🚀 How to Run the Project
```bash
pip install -r requirements.txt
jupyter notebook
