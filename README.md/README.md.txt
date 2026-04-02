Customer Churn ELT Project

Project Overview
This project is an ELT (Extract, Load, Transform) pipeline for customer churn analysis. 
The goal is to create a clean, analytics-ready dataset for dashboards, reporting, and future ML models.

Project Structure
customer-churn-elt/
+-- data/
¦ +-- customer_churn_final.csv  Cleaned and processed dataset
+-- notebooks/
¦ +-- churn_feature_engineering.ipynb # Data cleaning & feature engineering steps
+-- README.md
+-- requirements.txt # Required Python libraries


Steps Performed
1. Data Cleaning
   - Handle missing values
   - Remove duplicates
   - Correct invalid numeric values (e.g., negative tenure)
2. Data Standardization
   - Standardize categorical fields (Gender, Contract, Churn)
   - Convert text fields to proper case
3. Feature Engineering
   - Age group, tenure group, new customer flag
   - Revenue & spending features
   - Contract behavior and risk/stability features
4. Final Dataset
   - customer_churn_final.csv is ready for analytics or ML

Usage
- Load the CSV in Python or SQL for analysis:
python
import pandas as pd
df = pd.read_csv('data/customer_churn_final.csv')
df.head()

Columns are clean, with flags and feature engineering done

Libraries
Pandas
Numpy
Matplotlib
Seaborn


