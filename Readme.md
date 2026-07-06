# 🛍️ Customer Segmentation using PCA and K-Means Clustering

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview

This project was developed as part of **DecodeLabs Data Science Project 3 – Unsupervised Learning (Customer Segmentation)**.

The goal of this project is to identify hidden customer groups from an unlabeled dataset by applying:

* Data Preprocessing
* Feature Engineering
* Principal Component Analysis (PCA)
* K-Means Clustering
* Customer Persona Generation

The discovered customer segments can help businesses create targeted marketing campaigns and improve customer retention.

---

# 📂 Dataset Information

| Feature | Value                      |
| ------- | -------------------------- |
| Dataset | customer_segmentation.csv  |
| Rows    | 2240                       |
| Columns | 29                         |
| Type    | Marketing Campaign Dataset |

The dataset contains:

* Customer demographics
* Income information
* Spending behavior
* Purchase history
* Campaign responses
* Family information

---

# 🎯 Problem Statement

Businesses have thousands of customers with different purchasing behaviors and preferences.

Treating every customer in the same way leads to:

* Ineffective marketing campaigns
* Lower customer retention
* Reduced sales performance

This project aims to discover hidden customer groups and transform them into actionable business insights.

---

# ⚙️ Project Workflow

```text
Customer Dataset
       │
       ▼
Data Cleaning
       │
       ▼
Missing Value Handling
       │
       ▼
Feature Engineering
       │
       ▼
Feature Scaling
       │
       ▼
Principal Component Analysis (PCA)
       │
       ▼
Elbow Method
       │
       ▼
Silhouette Score
       │
       ▼
K-Means Clustering
       │
       ▼
Customer Personas
```

---

# 🧹 Data Preprocessing

## Missing Values

The dataset contained missing values in the **Income** column.

### Solution

* Applied Median Imputation.
* Preserved data distribution.
* Prevented information loss.

---

# 🏗️ Feature Engineering

The following new features were created:

| New Feature    | Description                                      |
| -------------- | ------------------------------------------------ |
| Age            | Customer Age                                     |
| TotalSpending  | Total amount spent across all product categories |
| Children       | Total number of children in the household        |
| TotalPurchases | Total purchases made by the customer             |

---

# 🗑️ Data Cleaning

The following columns were removed:

* ID
* Dt_Customer
* Year_Birth
* Z_CostContact
* Z_Revenue

Reason:

* Unique identifiers do not contribute to clustering.
* Constant columns provide no useful information.
* Removing unnecessary columns improves clustering performance.

---

# 📏 Feature Scaling

Since K-Means is a distance-based algorithm, all features were standardized using:

* StandardScaler

Benefits:

* Prevents large-value features from dominating clustering.
* Improves distance calculations.
* Produces better cluster separation.

---

# 📉 Principal Component Analysis (PCA)

PCA was applied to reduce high-dimensional data into two dimensions.

## Why PCA?

✅ Reduces dimensionality

✅ Removes noise

✅ Improves visualization

✅ Reduces computational complexity

---

# 📊 Finding the Optimal Number of Clusters

## Elbow Method

Used to identify the optimal number of clusters by analyzing:

* WCSS (Within Cluster Sum of Squares)

---

## Silhouette Score

Used to validate clustering quality.

A higher score indicates:

* Better cluster separation
* Better cluster compactness

---

# 🤖 K-Means Clustering

The final clustering model was trained using:

* K-Means Algorithm
* Optimal number of clusters selected from:

  * Elbow Method
  * Silhouette Score

---

# 👥 Customer Personas

### Cluster 0 – Premium Customers

* High income
* High spending
* Frequent purchases

### Cluster 1 – Budget Customers

* Low income
* Low spending
* Price sensitive customers

### Cluster 2 – Loyal Customers

* Frequent buyers
* High engagement
* Repeat customers

### Cluster 3 – Family Customers

* Moderate spending
* Customers with children

---

# 📈 Results

The project successfully identified meaningful customer groups with different purchasing behaviors and demographic characteristics.

The generated clusters can help businesses:

✅ Improve targeted marketing

✅ Increase customer retention

✅ Design personalized campaigns

✅ Understand customer purchasing patterns

---

# 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* PCA
* K-Means Clustering

---

# 🚀 Future Improvements

* Hierarchical Clustering
* DBSCAN
* Streamlit Dashboard
* 3D PCA Visualization
* Customer Recommendation System


#  Installation

```bash
pip install -r requirements.txt
```

# Run Notebook

```bash
jupyter notebook
```

Open:

```text
Project3_Customer_Segmentation.ipynb
```

---

# 👨‍💻 Author

**Muhammad Shoaib**

AI Engineer | Data Science Enthusiast | Machine Learning Developer

🔗 GitHub: https://github.com/mshoaib76
