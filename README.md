# Customer Sales ETL and Analytics — Power Query (Excel) 

An ETL and analytics project built in Excel using Power Query. Raw, messy Danish customer sales data was extracted, cleaned, transformed, and loaded into a structured format, then analyzed through a multi-visual Excel dashboard covering revenue, product performance, regional trends, and payment methods.  

The dataset covers 15,180 Danish customer records with intentional quality issues including inconsistent casing, mixed gender values, blank fields, inconsistent country spellings, and non-standardized categorical values — all resolved through Power Query transformations before any analysis was performed.

--- 

## ETL Process — Power Query

![ETL Process](Images/etl_snippet.png)

The raw CSV (`Danish_Messy_Customer_Sales_Data.csv`) contained multiple data quality issues across its columns. Here is what was identified and fixed in Power Query:

### Data Quality Issues Fixed

| Column | Issue Found | Fix Applied |
|--------|-------------|-------------|
| `Gender` | Mixed values: "F", "female", "Other", blank | Standardized to Female / Male / Unknown |
| `Country` | Inconsistent: "Denmark", "Denmarks", "Den", "Dannish", "Blankk" | Standardized to "Denmark" |
| `Department` | Mixed casing: "HR", "hr", "sales", "marketing" | Proper case applied |
| `Acquisition_Channel` | "Not Specified", blank, inconsistent | Standardized |
| `Customer_Status` | "ACTIVE", "active", "Active" mixed casing | Standardized to proper case |
| `Join_Date` | Showing as `########` (column too narrow) | Formatted correctly as date |
| `Salary` | Inconsistent formatting | Cleaned and typed as number |
| `Blank cells` | Various columns had missing values | Filled or flagged appropriately |

---

## Summary Dashboard

![Summary Dashboard](Images/dashboard_preview.png)

The final Excel dashboard answered five key business questions about Danish customer sales performance 

### KPI Summary

| Metric | Value |
|--------|-------|
| Total Records | 15,000 |
| Total Revenue | 7,715,238,197 (≈ 7.7B) |
| Top Revenue City | Køge |
| Total Units Sold | 98,005 |

---

## Pivot Chart Insights

### 1. City Revenue Performance
![Which Cities Generate The Most Revenue?](Images/pivot_charts_1.png)

Køge leads all cities with roughly 406.5M in revenue, followed closely by Helsingør (399.7M) and Esbjerg (397.8M). The gap between first and tenth place (Roskilde, 388.4M) is under 5%, showing a evenly distributed revenue base rather than dependence on a single city. Total revenue across the top 10 cities is approximately 3.94B.

### 2. Top Customer Segments
![Top 3 Customer Segments](Images/pivot_charts_2.png)

The Consumer segment dominates with about 2.13B in revenue, nearly half of the 4.46B total across the top three segments. Corporate (1.17B) and SMB (1.15B) contribute almost equally, making Consumer the clear priority for growth and retention strategies. The top-city view (Køge, 406.5M) is included alongside as a reference point.

### 3. Regional Revenue Performance
![Revenue Performance Across Regions](Images/pivot_charts_3.png)

Central Denmark Region is the top performer at approximately 2.68B, followed by the Region of Southern Denmark (1.91B) and the Capital Region (1.57B). North Denmark Region contributes the least at about 381M, indicating the greatest room for market expansion. Together, the five regions account for roughly 7.72B in total revenue.

### 4. Revenue by Payment Method
![Which payment method contributes the most revenue?](Images/pivot_charts_4.png)

MobilePay is the standout payment method at approximately 1.73B, nearly double any other option. Card, Not Specified, Bank Transfer, and Online Payment each fall in a narrow 851M to 879M range. This highlights MobilePay's central role in customer checkout behavior and suggests it should remain a priority for payment integration.

### 5. Product Revenue Performance
![Product Revenue Performance](Images/pivot_charts_5.png)

Printer leads product revenue at roughly 735.5M, with Smartphone (718.8M) and Headset (715.1M) close behind. The top seven products sit within a tight 706M to 735M band, while Tablet, Laptop, Keyboard, and Power Bank trail slightly, with Power Bank lowest at 671.3M. Overall product revenue totals about 7.72B, showing a balanced portfolio with no single product overly dominant.

---

## Raw Data vs Cleaned Data 

### Raw Data (Before Cleaning)
![Raw Data](Images/raw_data.png)

The raw dataset came with **15,180 records** and **26+ columns** covering customer demographics, salary, department, acquisition channel, purchase history, revenue, payment method, and complaint status — all heavily polluted with inconsistencies.  

#### Data Cleaning & Transformation (Power Query)

##### 1. Data Preparation Workflow (Steps 1 to 22)
![Power Query Applied Steps - Part 1](Images/pq_applied_steps_1.png)

The cleaning process begins by loading the source data, promoting the first row to headers, and assigning appropriate data types. Duplicate records are then removed, and text fields are trimmed twice to eliminate leading and trailing spaces that cause silent mismatches. The first round of Replace Value steps corrects inconsistent entries, and Capitalize Each Word standardizes text casing. Data types are re-applied afterward to keep column formats consistent.

##### 2. Standardization & Final Refinement (Steps 23 to 43)
![Power Query Applied Steps - Part 2](Images/pq_applied_steps_2.png)

The second half continues the cleanup with additional Replace Value steps, mainly on categorical fields such as city, region, payment method, and product names. Capitalize Each Word is applied repeatedly as new columns are cleaned, and data types are re-confirmed along the way. The result is a consistent, analysis-ready dataset, which is why the pivot tables and charts above group cleanly without duplicate or misspelled categories.

### Cleaned Data (After Cleaning)
![Cleaned Data](Images/cleaned_data.png)

After running all Power Query steps, every column reached **100% Valid, 0% Error, 0% Empty** as confirmed by the Power Query column quality indicators. The dataset was fully standardized and ready for dashboard analysis.  

---

## Data Quality Log

![Data Quality Log](Images/data_quality_log.png)

I documented every data quality issue found and the action taken to fix it:

| Issue No. | Data Quality Issue | Cleaning Action |
|-----------|--------------------|-----------------|
| 1 | Duplicate Records | Identified and removed duplicate records |
| 2 | Inconsistent Country Values | Fixed country names and variations |
| 3 | Errors in Gender Column | Assigned appropriate gender names |
| 4 | Invalid Age | Fixed invalid age issues |
| 5 | Missing Values in Several Columns | Filled realistic values for missing cells |
| 6 | Different Values for Same Departments | Standardized the department names |
| 7 | Unrealistic Salary | Used the median for fixing the salary issues |
| 8 | Inconsistent Channel Names | Fixed the channel names |
| 9 | Missing Customer Status | Replaced "Unknown" word to fix the issue |
| 10 | Inconsistent Values in Lead Source Column | Filled missing values in that column |
| 11 | Inconsistent Payment Status | Fixed the inconsistency of that column |
| 12 | Incorrect Data Types | Corrected the incorrect data types of several columns |

**Tool used:** Power Query | **Starting records:** 15,180 → **Final records after deduplication:** 15,000

---

##  Data Quality Assessment & Cleaning Log

As part of the Power Query ETL workflow, I performed data quality checks and addressed 12 major data quality issues, including duplicate records, inconsistent values, missing data, invalid ages, unrealistic salaries, and incorrect data types.

The log below summarizes the identified data quality issues and the corresponding cleaning actions performed during the data transformation process.

---

## Workbook Structure

This project is organized across multiple sheets:

| Sheet | Purpose |
|-------|---------|
| Raw_Data | Connected source from the CSV file |
| Cleaned_Data | Transformed output after all Power Query steps |
| Data_Quality_Log | Documentation of the transformation actions performed in Power Query |
| Pivot_Tables | Created summary tables from Cleaned_Data using Pivot Tables |
| Summary_Dashboard | Final analytics view with charts and KPI cards |

---

## Tools & Features Used

| Feature | Purpose |
|---------|---------|
| Power Query (ETL) | Extract, clean, and transform raw CSV data |
| Data Type Conversion | Correcting dates, numbers, and text fields |
| Value Standardization | Fixing inconsistent gender, country, status values |
| Proper Case / Trim | Resolving mixed casing and whitespace issues |
| Pivot Tables | Aggregating cleaned data for dashboard visuals |
| Bar Charts | Revenue by region, product, city, payment method |
| Donut Chart | Customer segment distribution |
| KPI Cards | Summary metrics at the top of the dashboard |
| Excel Table Formatting | Structured, filterable data layout |

---

## Files in This Repository

| File | Description |
|------|-------------|
| `danish_messy_customer_sales_data.csv` | Raw source data with intentional quality issues |
| `Customer_Sales_ETL_and_Analytics.xlsx` | Full workbook — Power Query ETL + cleaned data + dashboard |
| `raw_data.png` | Screenshot of the raw messy data before cleaning |
| `cleaned_data.png` | Screenshot of the cleaned data after Power Query |
| `dashboard.png` | Screenshot of the final analytics dashboard |
| `pivot_charts_1.png` | Screenshot of the first pivot chart |
| `pivot_charts_2.png` | Screenshot of the second pivot chart |
| `pivot_charts_3.png` | Screenshot of the third pivot chart |
| `pivot_charts_4.png` | Screenshot of the fourth pivot chart |
| `pivot_charts_5.png` | Screenshot of the fifth pivot chart |
| `pq_applied_steps_1.png` | Screenshot of the applied steps first half |
| `pq_applied_steps_2.png` | Screenshot of the applied steps second half |
| `etl_snippet.png` | Screenshot of the ETL Snippet |
| `data_quality_log.png` | Screenshot of the Data Quality Log |

---

## Key Learnings

- How to connect Excel to an external CSV file using Power Query and build a repeatable, refresh-ready ETL pipeline
- Identifying and resolving real-world data quality issues: inconsistent casing, mixed categorical values, blank fields, and non-standardized free-text entries
- Understanding that cleaning decisions (what counts as "Unknown" vs. blank vs. invalid) require analytical judgment, not just formula application
- Building a dashboard that answers specific business questions rather than just displaying every available column
- Structuring a multi-sheet workbook so raw data, cleaned data, and analysis stay clearly separated

---

## License

This project is open source and available under the [MIT License](LICENSE).

---

> *This is a self-driven project created for learning and portfolio purposes.*
