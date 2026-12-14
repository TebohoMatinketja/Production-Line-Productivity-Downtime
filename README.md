
# Production Line Productivity & Downtime Analysis

## Project Overview

This project analyses manufacturing production performance
and downtime to identify operational inefficiencies and
areas that may require improvement.

Python was used to perform data validation, calculate
production metrics and analyse downtime patterns.

## Tools Used

- Python
- Pandas
- Jupyter Notebook
- Excel
- Power BI

## Datasets

The cleaned datasets are stored in the Excel workbook:

Clean_Dataset_Manufacturing_Line_Productivity.xlsx

The workbook contains four sheets:

1. Clean_Line_Productivity
2. Clean_Products
3. Clean_Downtime_Factors
4. Clean_Dataset_Manufacturing_Lin

## Python Scripts

### data_validation.py

- Loads the four cleaned datasets.
- Checks missing values.
- Identifies duplicate records.
- Reviews column data types.
- Generates a consolidated data quality report.

### data_analysis.py

- Calculates production duration.
- Summarises production performance by product.
- Calculates total downtime minutes.
- Analyses downtime by factor.
- Analyses downtime associated with operator-error categories.
- Summarises downtime by product.

## Analysis Outputs

- Consolidated_Data_Quality_Report.xlsx
- Production_Downtime_Analysis.xlsx

## Key Analytical Areas

- Production batches by product.
- Average production duration.
- Total production duration.
- Downtime minutes by factor.
- Downtime events by factor.
- Operator-error category analysis.
- Downtime by product.

## How to Run

1. Install Python.
2. Install the required libraries:

   pip install pandas openpyxl

3. Place the cleaned Excel workbook in the project folder.
4. Run the validation script:

   python data_validation.py

5. Run the analysis script:

   python data_analysis.py

## Project Deliverables

1. Cleaned and transformed datasets.
2. SQL queries or Python scripts.
3. Power BI dashboard file.
4. Dashboard screenshots or PDF export.

