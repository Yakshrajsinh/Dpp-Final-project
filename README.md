# 🛒 Customer Purchase Propensity

### Data Cleaning & Feature Engineering Pipeline

---

## 📌 Project Overview

This project focuses on building a **complete data preprocessing and feature engineering pipeline** for an e-commerce dataset.

The goal is to prepare raw data from multiple sources for a **Machine Learning model** that predicts whether a customer will make a purchase (**binary classification problem**).

> ⚠️ Note: This project focuses only on **data preprocessing**, not model training.

---

## 🎯 Objectives

* Clean and preprocess raw data from multiple sources
* Handle missing values using different techniques
* Detect and treat outliers
* Perform feature engineering
* Encode and scale data for ML readiness
* Export a final clean dataset

---

## 🧠 Problem Framing

* **Type:** Supervised Learning
* **Problem:** Binary Classification
* **Target Variable:** `purchased`

  * `1` → Customer made a purchase
  * `0` → No purchase

---

## 📂 Data Sources

The project uses multiple real-world-like data formats:

* 📄 `customers_10000.csv` → Customer demographics
* 📄 `transactions_10000.json` → Transaction records
* 🗄️ `products_10000.db` → Product details (SQLite)
* 🌐 API → https://dummyjson.com/users

---

## 🔄 Data Pipeline Workflow

### 1️⃣ Data Loading

* Loaded CSV, JSON, SQL, and API data
* Created safe working copies to preserve raw data

---

### 2️⃣ Data Merging

* Merged datasets using:

  * `customer_id`
  * `product_id`
* Cleaned inconsistent product IDs before merging

---

### 3️⃣ Exploratory Data Analysis (EDA)

#### 📊 Univariate Analysis

* Histograms for numerical features
* Skewness detection

#### 🔗 Bivariate Analysis

* Correlation heatmap
* Income vs Purchase comparison

#### 🔍 Multivariate Analysis

* Pairplots for feature relationships

---

### 4️⃣ Handling Missing Values

Implemented multiple techniques:

* Mean Imputation (numeric)
* Mode Imputation (categorical)
* KNN Imputation (multivariate)
* Random Sample Imputation
* Complete Case Analysis (comparison)

---

### 5️⃣ Outlier Handling

* Removed unrealistic values (e.g., age < 18 or > 80)
* Applied **IQR method** for income

---

### 6️⃣ Feature Engineering

Created new features:

* `days_since_last_purchase`
* `total_purchases`
* `purchase_per_day`
* `frequent_buyer`

---

### 7️⃣ Encoding

* Label Encoding → `gender`
* One-Hot Encoding → `payment_mode`

---

### 8️⃣ Feature Scaling

* Applied **StandardScaler** on:

  * income
  * age
  * amount

---

### 9️⃣ Target Variable

Created:

```
purchased = 1 (if transaction exists)
purchased = 0 (otherwise)
```

---

### 🔟 Final Output

* Clean dataset exported as:

```
processed_customer_data.csv
```

---

## 🛠️ Tech Stack

* **Python**
* **Pandas, NumPy**
* **Matplotlib, Seaborn**
* **Scikit-learn**
* **SQLite**
* **REST API**

---

## 📊 Key Challenges & Solutions

| Problem                  | Solution                            |
| ------------------------ | ----------------------------------- |
| Inconsistent Product IDs | Cleaned using string operations     |
| Missing Values           | Used multiple imputation techniques |
| Outliers in Age & Income | Applied IQR filtering               |
| Mixed Data Sources       | Unified using merge operations      |
| Data Type Issues         | Converted and standardized types    |

---

## 📈 Final Dataset Features

* Cleaned numerical features
* Encoded categorical features
* Engineered features
* Scaled values
* Target variable (`purchased`)

👉 Fully ready for Machine Learning

---

## 📁 Project Structure

```
📦 Customer-Purchase-Propensity
 ┣ 📜 DataPreprocessing.ipynb
 ┣ 📜 processed_customer_data.csv
 ┣ 📜 README.md
 ┗ 📂 data/
     ┣ customers_10000.csv
     ┣ transactions_10000.json
     ┗ products_10000.db
```

---

## 🚀 How to Run

1. Clone the repository
2. Install dependencies:

```
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Run the notebook:

```
DataPreprocessing.ipynb
```

---

## 💯 Resume Highlight

> Built an end-to-end data preprocessing pipeline for customer purchase prediction using multiple data sources, including CSV, JSON, SQL, and API data, applying advanced imputation, feature engineering, and transformation techniques.

---

## 📌 Future Improvements

* Add ML model (Logistic Regression / Random Forest)
* Deploy as API
* Build Power BI dashboard
* Automate pipeline using pipelines (sklearn)

---

## 🙌 Author

**Yakshraj Gohil**
Aspiring Data Analyst | MERN Stack Developer

---

## ⭐ If you found this useful, give it a star!
