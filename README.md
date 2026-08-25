# 📊 Customer Churn Analysis, Data Cleaning & Categorical Encoding

## 📌 Project Overview

This project focuses on analyzing customer data, cleaning the dataset, handling missing values, performing statistical analysis, visualizing important customer patterns, and converting categorical data into numerical format for Machine Learning.

The project was developed using **Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn**.

---

## 🎯 Project Objectives

The main objectives of this project are:

* Understand the structure of customer data
* Identify missing values
* Analyze numerical and categorical features
* Handle missing values using statistical techniques
* Detect and verify duplicate records
* Perform statistical analysis
* Analyze customer churn
* Create meaningful visualizations
* Encode categorical variables
* Prepare data for Machine Learning
* Split data into training and testing sets
* Export cleaned and encoded datasets

---

## 🗂️ Dataset Information

The project uses a customer dataset containing **20 customer records and 14 original features**.

Important features include:

* `Customer_ID`
* `Age`
* `Gender`
* `City`
* `Membership`
* `Contract`
* `Internet_Service`
* `Payment_Method`
* `Monthly_Charges`
* `Annual_Income`
* `Tenure_Months`
* `Support_Tickets`
* `Satisfaction`
* `Churn`

---

## 🛠️ Technologies & Libraries

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical and statistical calculations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **Scikit-learn** – Data preprocessing and encoding
* **Google Colab / Jupyter Notebook**

---

## 🔍 Project Workflow

### 1. Data Loading & Exploration

The dataset was created and loaded into a Pandas DataFrame.

Basic exploratory operations were performed using:

* `shape`
* `columns`
* `dtypes`
* `head()`
* `tail()`
* `info()`
* `describe()`

---

### 2. Missing Value Analysis

Missing values were identified using:

```python
df.isnull().sum()
```

Missing-value percentages were also calculated to understand the extent of missing data.

---

### 3. Statistical Analysis

The project calculates:

* Mean
* Median
* Mode
* Minimum
* Maximum
* Standard Deviation

These calculations were performed for important numerical features such as:

* Age
* Monthly Charges
* Annual Income
* Tenure
* Support Tickets

---

### 4. Data Filtering & Grouping

Customer records were analyzed using:

* Conditional filtering
* Multiple conditions
* Sorting
* `groupby()`
* Aggregation functions

Examples include:

* Customers above a certain age
* Customers with high monthly charges
* City-wise average charges
* Membership-wise statistics
* Churn-wise statistics

---

### 5. Feature Engineering

Additional useful features were created.

#### Estimated Annual Charges

```python
Estimated_Annual_Charges = Monthly_Charges * 12
```

#### Tenure Category

Customers were categorized into:

* New
* Regular
* Loyal
* Very Loyal

based on their tenure in months.

---

### 6. Duplicate Checking

Duplicate records were checked using:

```python
df.duplicated().sum()
```

The dataset was also processed using:

```python
df.drop_duplicates()
```

---

## 🧹 Data Cleaning

A separate cleaned copy of the dataset was created.

### Numerical Missing Values

Missing numerical values were replaced using the **median**.

Numerical columns include:

* Age
* Monthly Charges
* Annual Income
* Tenure Months
* Support Tickets

### Categorical Missing Values

Missing categorical values were replaced using the **most frequent value (mode)**.

Categorical columns include:

* Gender
* City
* Membership
* Contract
* Internet Service
* Payment Method
* Satisfaction

---

## 🤖 SimpleImputer

Scikit-learn's `SimpleImputer` was also implemented.

Two strategies were used:

* `median` for numerical columns
* `most_frequent` for categorical columns

This demonstrates a Machine Learning-friendly approach to handling missing data.

---

## 📈 Data Visualization

Several visualizations were created to understand customer behavior.

### Visualizations include:

* Customer Churn Distribution
* Membership Distribution
* Annual Income Distribution
* Age Distribution
* Mean and Median comparison

These visualizations make the dataset easier to understand and help identify patterns.

---

## 🔢 Categorical Encoding

Different encoding techniques were implemented.

### 1. Label Encoding

The `Churn` column was converted into numerical values.

### 2. Manual Mapping

Customer satisfaction was mapped as:

```text
Low → 0
Medium → 1
High → 2
```

### 3. Ordinal Encoding

Membership levels were encoded according to their order:

```text
Bronze → 0
Silver → 1
Gold → 2
```

### 4. One-Hot Encoding

One-hot encoding was applied to categorical features such as:

* Gender
* City
* Contract
* Internet Service
* Payment Method

Both Pandas `get_dummies()` and Scikit-learn's `OneHotEncoder` were explored.

---

## 🤖 Machine Learning Preparation

The dataset was prepared for potential Machine Learning use.

The target variable was:

```python
Churn_Encoded
```

The feature dataset `X` and target `y` were separated.

The data was then divided into:

* **80% Training Data**
* **20% Testing Data**

using `train_test_split()`.

---

## 📊 Project Results

Some important findings from the dataset:

* **Total Customers:** 20
* **Churned Customers:** 8
* **Active Customers:** 12
* **Average Age:** 35.24 years
* **Average Monthly Charges:** 4115
* **Average Annual Income:** 630500
* **Most Common City:** Lahore
* **Most Common Membership:** Gold

---

## 💾 Output Files

The project generates two processed datasets:

### Cleaned Dataset

```text
Customer_Churn_Cleaned.csv
```

Contains cleaned customer data after missing-value treatment.

### Encoded Dataset

```text
Customer_Churn_Encoded.csv
```

Contains categorical features converted into numerical representation.

---

## 📁 Project Structure

```text
Customer-Churn-Analysis/
│
├── Customer_churn_Analysis_Data_Cleaning_and_Categorical_Encoding.ipynb
├── Customer_Churn_Cleaned.csv
├── Customer_Churn_Encoded.csv
└── README.md
```

---

## 💡 Key Learnings

Through this project, I learned how to:

* Explore datasets using Pandas
* Perform data cleaning
* Handle missing values
* Detect duplicate records
* Calculate statistical measures
* Perform feature engineering
* Analyze customer churn
* Create data visualizations
* Encode categorical variables
* Use Scikit-learn preprocessing techniques
* Prepare datasets for Machine Learning
* Export processed datasets as CSV files

---

## 🚀 Future Improvements

This project can be further improved by:

* Building a Customer Churn Prediction model
* Applying Logistic Regression
* Applying Decision Tree and Random Forest
* Comparing Machine Learning models
* Evaluating models using accuracy, precision, recall and F1-score
* Creating an interactive dashboard
* Using a larger real-world customer dataset

---

## 👩‍💻 Author

**Neha**

BS Computer Science Student

### Skills Demonstrated

`Python` `Pandas` `NumPy` `Data Cleaning` `Data Analysis` `Data Visualization` `Scikit-learn` `Feature Engineering` `Categorical Encoding` `Machine Learning`

---

## ⭐ Project Summary

This project demonstrates an end-to-end **data preprocessing and exploratory analysis workflow** for customer churn data. It covers the important steps required to transform raw customer data into a clean and Machine Learning-ready dataset.


