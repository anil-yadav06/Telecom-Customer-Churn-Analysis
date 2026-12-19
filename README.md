# 📊 Telecom Customer Churn Analysis

## 📌 Overview

This project performs an in-depth Exploratory Data Analysis (EDA) on a Telecom Customer Churn dataset to identify the customer segments with different observed churn rates.

Customer churn is a major challenge for telecom companies. Understanding why customers leave helps businesses improve customer retention strategies and reduce revenue loss.

This project analyzes customer demographics, contract types, payment methods, tenure, internet services, and additional service subscriptions to uncover churn patterns and generate actionable business insights.

---

## 🎯 Objectives

- Analyze customer churn behavior.
- Identify customer segments with higher observed churn rates.
- Perform data cleaning and preprocessing.
- Create meaningful visualizations.
- Generate business insights for customer retention.
- Prepare the dataset for future machine learning applications.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Run the notebook

1. Clone the repository and open a terminal in the project folder.
2. With Python 3.11 or newer, run `python -m pip install -r requirements.txt`.
3. Run `jupyter notebook TCA.ipynb`, then **Run All**. The notebook reads the committed `Customerchurn.csv`; no manual upload or Colab setup is needed.

## 📂 Dataset Features

The dataset contains information such as:

- Gender
- Senior Citizen Status
- Partner
- Dependents
- Tenure
- Phone Service
- Multiple Lines
- Internet Service
- Online Security
- Online Backup
- Device Protection
- Tech Support
- Streaming TV
- Streaming Movies
- Contract Type
- Payment Method
- Monthly Charges
- Total Charges
- Churn Status

---

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

- Converted `TotalCharges` to numeric format.
- Handled missing values using median imputation.
- Converted Senior Citizen values into readable categories.
- Created Tenure Groups for better analysis.

---

## 📈 Exploratory Data Analysis

### Churn Distribution
Analyzed the overall distribution of churned and retained customers.

### Monthly Charges vs Churn
Compared monthly charges by churn status.

### Contract Type Analysis
Compared churn across:
- Month-to-Month
- One Year
- Two Year contracts

### Payment Method Analysis
Analyzed churn patterns among:
- Electronic Check
- Mailed Check
- Bank Transfer (Automatic)
- Credit Card (Automatic)

### Tenure Analysis
Investigated customer churn across different tenure periods.

### Internet Service Analysis
Compared churn among:
- DSL
- Fiber Optic
- No Internet Service

### Service Usage Analysis
Analyzed:
- Phone Service
- Multiple Lines
- Online Security
- Online Backup
- Device Protection
- Tech Support
- Streaming TV
- Streaming Movies

### Correlation Analysis
Generated heatmaps to understand relationships among numerical features.

---

# 📷 Project Screenshots

## Churn Distribution

![Churn Distribution](images/churn_distribution.png)

---

## Monthly Charges vs Churn

![Monthly Charges vs Churn](images/monthly_charges_vs_churn.png)

---

## Contract Type Analysis

![Contract Analysis](images/contract_analysis.png)

---

## Payment Method Analysis

![Payment Method Analysis](images/payment_method_analysis.png)

---

## Payment Method Churn Percentage

![Payment Method Churn](images/payment_method_churn.png)

---

## Tenure Distribution Analysis

![Tenure Analysis](images/tenure_analysis.png)

---

## Churn Percentage by Tenure Group

![Tenure Group Churn](images/tenure_group_churn.png)

---

## Services vs Churn Dashboard

![Services vs Churn](images/services_vs_churn.png)

---

## 🔍 Key Business Insights

### Contract Type
- Month-to-Month customers show the highest churn rate.
- Customers with longer contracts are significantly more likely to stay.

### Payment Method
- Electronic Check users have the highest churn percentage.
- Automatic payment methods show lower churn.

### Internet Service
- Fiber Optic customers exhibit the highest churn.
- DSL users are comparatively more loyal.

### Tenure
- Customers with shorter tenure are more likely to churn.
- Churn decreases as customer tenure increases.

### Monthly Charges
- Higher monthly charges are associated with increased churn probability.

### Additional Services
Customers without:
- Online Security
- Online Backup
- Device Protection
- Tech Support

show significantly higher churn rates.

---

## 📁 Project Structure

```text
Telecom-Customer-Churn-Analysis/
│
├── images/
│   ├── churn_distribution.png
│   ├── monthly_charges_vs_churn.png
│   ├── contract_analysis.png
│   ├── payment_method_analysis.png
│   ├── payment_method_churn.png
│   ├── tenure_analysis.png
│   ├── tenure_group_churn.png
│   └── services_vs_churn.png
│
├── Customerchurn.csv
├── TCA.ipynb
├── requirements.txt
└── README.md
```

---

## 🚀 Future Enhancements

- Logistic Regression Model
- Random Forest Classifier
- XGBoost Model
- Feature Importance Analysis
- Customer Churn Prediction Dashboard
- Streamlit Deployment
- Power BI Dashboard

---

## 📊 Results

The analysis identified differences in observed churn rates across:

- Contract Type
- Payment Method
- Internet Service Type
- Customer Tenure
- Additional Support Services

These descriptive findings can help prioritize follow-up research. They do not establish what causes churn.

---

## 👨‍💻 Author

### Anil Durgesh Yadav

B.Tech Artificial Intelligence & Data Science  
Mumbai University

### Skills

- Python
- SQL
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Data Analysis
- Machine Learning

---

## ⭐ If you found this project useful, consider giving it a star!

This project demonstrates practical skills in:
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Business Insight Generation
- Telecom Domain Analytics
