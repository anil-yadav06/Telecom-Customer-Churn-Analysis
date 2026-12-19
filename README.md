# 📊 Telecom Customer Churn Analysis

## 📌 Overview

This exploratory data analysis compares observed churn rates across **7,043 telecom customers**. In the dataset, **1,869 customers churned (26.54%)**. The notebook examines how churn varies by tenure, contract, payment method, internet service, and support subscriptions.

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

With Python 3.11 or newer, run these commands:

```bash
git clone https://github.com/anil-yadav06/Telecom-Customer-Churn-Analysis.git
cd Telecom-Customer-Churn-Analysis
python -m pip install -r requirements.txt
jupyter notebook TCA.ipynb
```

In Jupyter, choose **Run All**. The [notebook](TCA.ipynb) reads the included [dataset](Customerchurn.csv) from the project folder; no manual upload or Colab setup is required.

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

Tenure bands include both listed endpoints. The churn rate is the number who churned divided by the number of customers in the same band.

| Tenure (months) | Customers | Churned | Churn rate |
| --- | ---: | ---: | ---: |
| 0–12 | 2,186 | 1,037 | 47.44% |
| 13–24 | 1,024 | 294 | 28.71% |
| 25–48 | 1,594 | 325 | 20.39% |
| 49–72 | 2,239 | 213 | 9.51% |
| **Total** | **7,043** | **1,869** | **26.54%** |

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

## 📷 Project Screenshots

### Churn Distribution

![Churn Distribution](images/churn_distribution.png)

---

### Monthly Charges vs Churn

![Monthly Charges vs Churn](images/monthly_charges_vs_churn.png)

---

### Contract Type Analysis

![Contract Analysis](images/contract_analysis.png)

---

### Payment Method Analysis

![Payment Method Analysis](images/payment_method_analysis.png)

---

### Payment Method Churn Percentage

![Payment Method Churn](images/payment_method_churn.png)

---

### Tenure Distribution Analysis

![Tenure Analysis](images/tenure_analysis.png)

---

### Churn Percentage by Tenure Group

![Tenure Group Churn](images/tenure_group_churn.png)

---

### Services vs Churn Dashboard

![Services vs Churn](images/services_vs_churn.png)

---

## 🔍 Key Business Insights

- **Contract:** Month-to-month customers had the highest observed churn rate (42.71%), compared with 11.27% for one-year contracts and 2.83% for two-year contracts.
- **Payment:** Electronic check customers had the highest observed churn rate (45.29%). Rates were lower for both automatic payment methods.
- **Internet service:** Fiber optic customers had a higher observed churn rate (41.89%) than DSL customers (18.96%).
- **Tenure:** Customers at 0–12 months had a 47.44% churn rate, compared with 9.51% for those at 49–72 months.
- **Support services:** Among customers with internet service, those without tech support had a higher observed churn rate (41.64%) than those with it (15.17%).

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

B.E. in Artificial Intelligence & Data Science, University of Mumbai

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
