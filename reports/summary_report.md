# Customer Purchase Behavior Analyzer

## Data Preprocessing Summary Report

### 1. Project Overview

This project prepares customer, sales, and inventory data for customer
purchase behavior analysis. The workflow includes data loading, data
understanding, data cleaning, outlier handling, data transformation,
feature scaling, and feature construction.

### 2. Datasets Used

  -----------------------------------------------------------------------------
  Dataset         Source Format           Original Records    Original Features
  --------------- ------------------- -------------------- --------------------
  Users           CSV (`users.csv`)         \[Enter actual       \[Enter actual
                                                   value\]              value\]

  Sales           JSON (`sales.json`)       \[Enter actual       \[Enter actual
                                                   value\]              value\]

  Inventory       SQL                       \[Enter actual       \[Enter actual
                  (`inventory.sql`)                value\]              value\]
  -----------------------------------------------------------------------------

### 3. Preprocessing Workflow

  -----------------------------------------------------------------------
  Step                    Process                 Work Performed
  ----------------------- ----------------------- -----------------------
  1                       Data Loading &          Loaded Users, Sales,
                          Understanding           and Inventory datasets;
                                                  inspected structure,
                                                  data types, summary
                                                  statistics, missing
                                                  values, and duplicates.

  2                       Data Cleaning           Checked and handled
                                                  missing values,
                                                  duplicates,
                                                  inconsistent values,
                                                  invalid dates, and
                                                  invalid numerical
                                                  values where required.

  3                       Outlier Handling        Detected numerical
                                                  outliers using Z-score
                                                  and IQR methods.
                                                  Applied Winsorization
                                                  where appropriate.

  4                       Data Transformation     Extracted day, month,
                                                  and year from date
                                                  columns; applied Label,
                                                  One-Hot, and Ordinal
                                                  Encoding; performed
                                                  binning; and applied
                                                  log and square-root
                                                  transformations.

  5                       Feature Scaling         Applied StandardScaler
                                                  and MinMaxScaler to
                                                  selected numerical
                                                  features and compared
                                                  summary statistics.

  6                       Feature Construction    Created average monthly
                                                  spend per customer,
                                                  purchase frequency,
                                                  days since last
                                                  purchase, and
                                                  category-wise total
                                                  expenditure.

  7                       Final Dataset           Merged cleaned and
                          Preparation             engineered datasets and
                                                  generated preprocessing
                                                  summary reports.

  8                       Bonus: Automated EDA    Generated an automated
                                                  EDA report using YData
                                                  Profiling, if
                                                  completed.
  -----------------------------------------------------------------------

### 4. Cleaning Summary

  Dataset       Records Before Cleaning   Records After Cleaning
  ----------- ------------------------- ------------------------
  Users          \[Enter actual value\]   \[Enter actual value\]
  Sales          \[Enter actual value\]   \[Enter actual value\]
  Inventory      \[Enter actual value\]   \[Enter actual value\]

### 5. Feature Construction Summary

The following features were created:

1.  **Average Monthly Spend per Customer** -- average spending per
    active month for each customer.
2.  **Purchase Frequency** -- number of purchase transactions made by
    each customer.
3.  **Days Since Last Purchase** -- days between a customer's latest
    purchase date and the reference date used in the analysis.
4.  **Category-wise Total Expenditure** -- total expenditure by each
    customer for each product category.

**Number of newly created features:** \[Enter verified count. Count
actual new columns; do not count one-hot encoded columns as one
feature.\]

### 6. Missing Values Summary

  -----------------------------------------------------------------------
  Dataset                 Missing Values Before      Missing Values After
                                       Cleaning                  Cleaning
  ------------------- ------------------------- -------------------------
  Users                  \[Enter actual value\]    \[Enter actual value\]

  Sales                  \[Enter actual value\]    \[Enter actual value\]

  Inventory              \[Enter actual value\]    \[Enter actual value\]
  -----------------------------------------------------------------------

### 7. Outlier Summary

Outlier counts were compared using the IQR method on the Sales `amount`
column.

  Stage                                Outlier Count
  ------------------------- ------------------------
  Before Outlier Handling     \[Enter actual value\]
  After Outlier Handling      \[Enter actual value\]

*Note: Values outside IQR limits are statistical outliers; they are not
automatically data errors.*

### 8. Feature Scaling Summary

-   **StandardScaler:** standardized selected numerical features to
    approximately zero mean and unit variance.
-   **MinMaxScaler:** transformed selected numerical features to the
    range 0 to 1.
-   Summary statistics were compared before and after scaling.

### 9. Final Output Files

  --------------------------------------------------------------------------------
  File                                         Description
  -------------------------------------------- -----------------------------------
  `data/processed/final_cleaned_dataset.csv`   Final merged and prepared dataset.

  `reports/eda_report.html`                    Automated EDA report generated
                                               using YData Profiling, if
                                               completed.

  `reports/summary_report.md`                  This project summary report.
  --------------------------------------------------------------------------------

### 10. Conclusion

This project follows a structured data preprocessing workflow to prepare
customer, sales, and inventory data for analysis. The datasets were
cleaned, transformed, and enriched with customer purchase behavior
features. Feature scaling was also performed and compared using summary
statistics.

The final merged dataset is saved as `final_cleaned_dataset.csv`. Fill
all numerical placeholders using the actual outputs generated by the
notebook.

------------------------------------------------------------------------

**Project:** Customer Purchase Behavior Analyzer\
**Report Type:** Data Preprocessing Summary\
**Status:** \[Completed / In Progress\]
