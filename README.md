# ApexPlanet Data Analytics – Data Immersion & Wrangling

## Project Overview

This project was completed as part of the ApexPlanet Data Analytics Internship. The objective was to understand, assess, clean, and prepare a raw sales dataset for further analysis.

The project focuses on data quality, data cleaning, and transformation using Python and Pandas.

## Dataset Information

The dataset contains sales transaction records with information about orders, customers, products, quantities, prices, and sales.

- **Number of records:** 1,000
- **Original columns:** 12
- **Data type:** Structured sales data

## Tools and Technologies

- Python
- Pandas
- NumPy
- Google Colab
- Microsoft Excel

## Project Workflow

### 1. Data Access and Familiarization
- Loaded the dataset using Pandas.
- Examined the structure, column names, and data types.
- Created a data dictionary describing the variables and their business relevance.

### 2. Data Quality Assessment
- Checked for missing values.
- Identified duplicate records.
- Examined repeated order IDs.
- Reviewed inconsistent formatting.
- Checked numerical values and potential outliers.

### 3. Data Cleaning and Transformation
- Handled missing values in the Age and City columns.
- Standardized text fields by removing extra spaces.
- Converted the Order_Date column to a datetime format.
- Flagged repeated order IDs for review.
- Identified potential sales outliers using the IQR method.
- Created additional date-based features such as order year and month.

### 4. Validation
- Checked the cleaned dataset for remaining missing values.
- Verified sales calculations using Quantity and Unit_Price.
- Reviewed the transformed dataset for consistency.

## Project Files

| File | Description |
|---|---|
| `apexplanet_data_cleaning.py` | Python script for data cleaning and transformation |
| `ApexPlanet_Cleaned_Dataset.csv` | Cleaned and transformed dataset |
| `ApexPlanet_Data_Dictionary.csv` | Data dictionary |
| `ApexPlanet_DataAnalytics_Dataset.xlsx` | Original dataset |

## Key Data Quality Decisions

- Missing Age values were handled using the median.
- Missing City values were labelled as `Unknown`.
- Repeated order IDs were not automatically deleted because they may represent multiple transaction records.
- Potential sales outliers were flagged rather than removed to preserve potentially meaningful business information.

## Outcome

The project produced a cleaned and structured dataset suitable for further exploratory data analysis and business insights.

This project demonstrates foundational skills in data profiling, data quality assessment, cleaning, transformation, and documentation.