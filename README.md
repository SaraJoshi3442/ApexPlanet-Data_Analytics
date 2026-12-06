# ApexPlanet Data Analytics — Task 2

## Exploratory Data Analysis (EDA) & Business Intelligence

This project notebook covers:
1. Descriptive statistics and univariate analysis
2. SQL for seven business questions
3. Multivariate analysis and correlation
4. KPI data export for a static dashboard mock-up

## Dataset setup
The original dataset was not included in this project bundle. Add the internship dataset to:

`data/raw/ApexPlanet_DataAnalytics_Dataset.xlsx`

The notebook also supports a CSV file in `data/raw/`. If your file has a different name, update `DATA_PATH` in the first setup cell.

Expected columns (from the existing data-cleaning work):
`Order_ID, Order_Date, Customer_ID, Customer_Name, Age, Gender, City, Product, Category, Quantity, Unit_Price, Total_Sales`

## Run
Install dependencies:

```bash
pip install -r requirements.txt
```

Open `notebooks/Task_2_EDA_Business_Intelligence.ipynb` in Jupyter or Google Colab and run all cells in order. If running from Colab, upload the dataset and update `DATA_PATH` to its location.

## Outputs
- `apexplanet_eda.sqlite` — SQLite database with orders, customers and products tables
- `visualizations/` — histograms, bar charts, scatter plots and correlation heatmap
- `dashboard/dashboard_kpi_data.xlsx` — KPI and chart data for dashboard creation
- `reports/automated_insights.txt` — dataset-driven summary
- `sql/business_questions.sql` — seven business queries

## Important note
The notebook intentionally does not contain fabricated analysis results. Actual results are produced only after the real dataset is supplied and the notebook is executed.
