# Task Summary — Data Cleaning (Skillytix Task 01)

**Dataset:** Customer Personality Analysis (synthetic_customers.csv)  
**Rows:** 100,000 | **Columns:** 20

## Cleaning steps performed
1. **Column names:** standardized to lowercase with underscores.  
2. **Text columns standardized:** gender, city, country, favorite_category, device_type — trimmed and title-cased.  
3. **Date conversion:** first_purchase_date, last_purchase_date converted to datetime (YYYY-MM-DD).  
4. **Boolean fields:** subscription, marketing_opt_in converted to boolean.  
5. **Duplicates:** checked and removed (none found).  
6. **Data types validated:** ensured numeric columns remain numeric (income, credit_score, total_spent, avg_order_value).  
7. **Outlier inspection:** descriptive statistics reviewed for income, credit_score, total_spent, avg_order_value.

## Files produced
- `cleaned_customers.csv` — cleaned dataset ready for analysis.
- `Customer_Personality_Cleaning.ipynb` — notebook with code, explanations, and results.
