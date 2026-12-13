# Week 1.1 – Excel & Data Fundamentals: Sales Performance Analysis

## Project contents
- `Global_Superstore_Sales_Analysis.xlsx` – completed analysis workbook with cleaned source data, formula summary, descriptive statistics, category/year/region summaries, dashboard charts, and data-quality checks.
- `README.md` – project notes and methodology.

## Dataset
Global Superstore 2016 (`Orders`, `Returns`, `People`). The Orders sheet contains 51,290 transaction lines and 24 original columns.

## Analysis covered
- Total revenue and profit
- Sales by Category
- Yearly sales trends (2012–2015)
- Regional revenue breakdown
- Department proxy analysis (Category used as a clearly labelled proxy because the source has no Department field)
- SUM, AVERAGE, COUNT, Mean, Median, Mode, sample Variance and Standard Deviation
- Data quality checks and dashboard charts

## Data quality and limitations
- Product Name leading/trailing spaces were trimmed (16 affected rows in the source).
- No duplicate complete rows were found.
- Sales and Order Date have no missing values.
- 41,296 Postal Code values are blank and have been retained as blank; no values were fabricated.
- The supplied dataset has no `Department` column. The workbook labels Category as a Department Proxy; this must not be represented as actual department data. Ask the instructor for a department mapping if exact department-wise revenue is mandatory.
- The workbook contains formula-driven summaries and standard Excel charts, not native interactive PivotTable objects. The `Read Me` sheet includes the exact field layouts to create native PivotTables in Excel.

## How to use
Open `Global_Superstore_Sales_Analysis.xlsx` in Microsoft Excel. Start with the `Dashboard` and `Read Me` sheets. For native PivotTables, follow the instructions in `Read Me` and Microsoft Support: https://support.microsoft.com/en-us/excel/get-started/create-a-pivottable-to-analyze-worksheet-data
