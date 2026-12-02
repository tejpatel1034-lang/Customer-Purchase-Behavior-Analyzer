<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=240&color=0:050816,45:1E3A8A,75:2563EB,100:7C3AED&text=CUSTOMER%20PURCHASE%20BEHAVIOR%20ANALYZER&fontColor=FFFFFF&fontSize=34&fontAlignY=38&animation=fadeIn&desc=End-to-End%20Data%20Preprocessing%20%26%20Feature%20Engineering&descSize=18&descAlignY=60&descColor=A5B4FC" alt="Customer Purchase Behavior Analyzer banner" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&color=00D4FF&center=true&vCenter=true&width=720&height=50&lines=Transforming+Raw+Data+into+Insights;Customer+Purchase+Analytics;Data+Cleaning+%26+Preprocessing;Feature+Engineering;Statistical+Analysis" alt="Animated typing text: Transforming Raw Data into Insights, Customer Purchase Analytics, Data Cleaning and Preprocessing, Feature Engineering, Statistical Analysis" />
</a>

<br/>

**Developed by Tej Patel**

<br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C8CBF?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

<br/>

![Category](https://img.shields.io/badge/Data%20Science-7C3AED?style=flat-square)
![Category](https://img.shields.io/badge/Data%20Analytics-2563EB?style=flat-square)
![Category](https://img.shields.io/badge/Data%20Preprocessing-0EA5E9?style=flat-square)
![Category](https://img.shields.io/badge/Feature%20Engineering-6366F1?style=flat-square)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Table of Contents

- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [Dataset Information](#dataset-information)
- [Technology Stack](#technology-stack)
- [Complete Project Workflow](#complete-project-workflow)
- [Technical Implementation](#technical-implementation)
  - [Step 01: Data Loading & Understanding](#step-01--data-loading--understanding)
  - [Step 02: Data Cleaning](#step-02--data-cleaning)
  - [Step 03: Outlier Handling](#step-03--outlier-handling)
  - [Step 04: Data Transformation](#step-04--data-transformation)
  - [Step 05: Feature Scaling](#step-05--feature-scaling)
  - [Step 06: Feature Construction](#step-06--feature-construction)
  - [Step 07: Final Dataset Preparation](#step-07--final-dataset-preparation)
  - [Step 08: Automated EDA (Bonus)](#step-08--bonus-automated-eda)
- [Mathematics Behind the Project](#mathematics-behind-the-project)
- [Data Visualization & Analytics](#data-visualization--analytics)
- [Key Features](#key-features)
- [Project Folder Structure](#project-folder-structure)
- [Installation & Execution](#installation--execution)
- [Results & Project Summary](#results--project-summary)
- [Business Applications](#business-applications)
- [Skills Demonstrated](#skills-demonstrated)
- [Author](#author)

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Project Overview

**Customer Purchase Behavior Analyzer** is an end-to-end data preprocessing and feature engineering project built in Python. It takes three raw sources in three different formats (customer records, sales transactions, and product inventory) and turns them into a single, clean, analysis-ready dataset that describes how each customer purchases.

### Why customer purchase behavior analysis matters

Purchase data records what customers actually do: what they buy, how often, how much they spend, and how recently they were active. Studying these patterns helps organizations understand customer value, identify engagement trends, and make better-informed decisions about products and marketing.

### Why data preprocessing is important

Raw data is rarely ready for analysis. Missing values, duplicates, inconsistent formats, invalid entries, and extreme outliers can distort statistics and mislead any model or report built on top of them. Preprocessing improves **data quality**, **consistency**, and **reliability**, and it is the foundation on which every later analytical step depends.

### From raw data to analysis-ready

| Stage | What happens |
|:--|:--|
| **Raw data** | Users (CSV), Sales (JSON), and Inventory (SQL) are loaded into Pandas DataFrames |
| **Preprocessing** | Missing values, duplicates, invalid values, dates, and outliers are handled |
| **Transformation** | Dates are decomposed, categories are encoded, skewed values are transformed, and numeric features are scaled |
| **Feature engineering** | Customer-level features such as spend, frequency, recency, and category expenditure are constructed |
| **Integration** | Processed datasets are merged into one final cleaned dataset |
| **Reporting** | An optional automated EDA report summarizes the final data |

### Business questions this workflow can help investigate

- Which customers spend the most, and which spend the least?
- How frequently does each customer purchase?
- How recently was each customer active?
- Which product categories drive the most expenditure per customer?
- How can customers be grouped into meaningful spending segments?

> **Note:** The workflow *prepares data* for these questions. It does not by itself answer them or prove any business outcome.

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Project Objectives

- [x] Load multiple data formats (CSV, JSON, SQL)
- [x] Understand datasets (shape, types, statistics, quality checks)
- [x] Clean missing and inconsistent values
- [x] Detect and handle outliers
- [x] Transform categorical and date features
- [x] Apply feature scaling
- [x] Construct customer-level features
- [x] Merge processed datasets
- [x] Generate the final cleaned dataset
- [x] Generate an automated EDA report *(optional bonus)*

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Dataset Information

The project uses three source datasets, each stored in a different format.

| Dataset | Format | Description |
|:--|:--:|:--|
| **Users** | CSV | Customer demographic and registration information |
| **Sales** | JSON | Customer transactions and purchase information |
| **Inventory** | SQL | Product details, category, price, and stock |

### Relationships

- `Users.user_id` → `Sales.user_id`
- `Inventory.product_id` → `Sales.product_id`

```mermaid
erDiagram
    USERS ||--o{ SALES : "user_id"
    INVENTORY ||--o{ SALES : "product_id"

    USERS {
        string user_id PK
        string demographic_and_registration_fields
    }
    SALES {
        string user_id FK
        string product_id FK
        string transaction_and_purchase_fields
    }
    INVENTORY {
        string product_id PK
        string category_price_and_stock_fields
    }
```

### Dataset Size

| Dataset | Records | Columns |
|:--|:--:|:--:|
| Users | `[to be filled]` | `[to be filled]` |
| Sales | `[to be filled]` | `[to be filled]` |
| Inventory | `[to be filled]` | `[to be filled]` |

> Replace the placeholders with the actual values from your notebook output (`df.shape`).

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Technology Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C8CBF?style=for-the-badge&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite%20%2F%20SQL-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter%20Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![YData Profiling](https://img.shields.io/badge/YData%20Profiling-6C3EE0?style=for-the-badge)

</div>

| Layer | Tools |
|:--|:--|
| Language | Python |
| Data manipulation | Pandas, NumPy |
| Statistics and imputation | SciPy, Scikit-learn |
| Visualization | Matplotlib, Seaborn |
| Data storage and querying | SQLite / SQL |
| Environment | Jupyter Notebook |
| Automated EDA | YData Profiling |

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Complete Project Workflow

```mermaid
flowchart LR
    RAW[("Raw Data<br/>Users CSV | Sales JSON | Inventory SQL")]

    subgraph PRE["Preprocessing"]
        direction TB
        S1["01 Data Loading<br/>and Understanding"]
        S2["02 Data Cleaning"]
        S3["03 Outlier Handling"]
        S1 --> S2 --> S3
    end

    subgraph FE["Feature Engineering"]
        direction TB
        S4["04 Data Transformation"]
        S5["05 Feature Scaling"]
        S6["06 Feature Construction"]
        S4 --> S5 --> S6
    end

    FINAL[("07 Final Dataset<br/>Preparation")]
    EDA["08 Automated EDA Report<br/>(Optional)"]

    RAW --> S1
    S3 --> S4
    S6 --> FINAL
    FINAL --> EDA

    classDef raw fill:#0B1020,stroke:#00D4FF,color:#E0F2FE,stroke-width:2px;
    classDef pre fill:#13224A,stroke:#2563EB,color:#DBEAFE;
    classDef fe fill:#2A1B5E,stroke:#7C3AED,color:#EDE9FE;
    classDef out fill:#0B1020,stroke:#A78BFA,color:#F5F3FF,stroke-width:2px;
    class RAW raw;
    class S1,S2,S3 pre;
    class S4,S5,S6 fe;
    class FINAL,EDA out;
```

| Step | Stage | Phase |
|:--:|:--|:--|
| 01 | Data Loading & Understanding | Preprocessing |
| 02 | Data Cleaning | Preprocessing |
| 03 | Outlier Handling | Preprocessing |
| 04 | Data Transformation | Feature Engineering |
| 05 | Feature Scaling | Feature Engineering |
| 06 | Feature Construction | Feature Engineering |
| 07 | Final Dataset Preparation | Final Dataset |
| 08 | Automated EDA Report *(optional)* | Reporting |

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Technical Implementation

> **About the code snippets:** The snippets below show the standard technique used in each step. Column names such as `amount`, `price`, `purchase_date`, `category`, and `gender` are **placeholders**. Adjust them to match the actual columns in your datasets and notebook.

---

### STEP 01 | Data Loading & Understanding

**Topics:** CSV loading, JSON loading, SQL extraction, dataset shape, data types, descriptive statistics, missing value checks, duplicate checks.

```python
import sqlite3
import pandas as pd

# CSV
users = pd.read_csv("data/raw/users.csv")

# JSON
sales = pd.read_json("data/raw/sales.json")

# SQL (load the .sql script into an in-memory SQLite database, then query it)
conn = sqlite3.connect(":memory:")
with open("data/raw/inventory.sql", "r", encoding="utf-8") as f:
    conn.executescript(f.read())
inventory = pd.read_sql_query("SELECT * FROM inventory;", conn)  # adjust table name
```

```python
# Understanding each dataset
for name, df in {"users": users, "sales": sales, "inventory": inventory}.items():
    print(f"--- {name} ---")
    print("Shape:", df.shape)
    print(df.dtypes)
    print(df.describe(include="all"))
    print("Missing values:\n", df.isna().sum())
    print("Duplicate rows:", df.duplicated().sum())
```

| Check | Method |
|:--|:--|
| Shape | `df.shape` |
| Data types | `df.dtypes`, `df.info()` |
| Descriptive statistics | `df.describe()` |
| Missing values | `df.isna().sum()` |
| Duplicates | `df.duplicated().sum()` |

---

### STEP 02 | Data Cleaning

**Topics:** missing value handling, mean imputation, mode imputation, KNN imputation (if implemented), duplicate removal, invalid values, date conversion, data consistency.

| Technique | Applied to | Purpose |
|:--|:--|:--|
| Mean imputation | Numeric columns | Fill gaps with the column mean |
| Mode imputation | Categorical columns | Fill gaps with the most frequent value |
| KNN imputation *(if implemented)* | Numeric columns | Estimate missing values from similar records |
| Duplicate removal | All datasets | Remove repeated records |
| Invalid value handling | Numeric columns | Flag or correct impossible values (for example, negative prices) |
| Date conversion | Date columns | Convert strings to `datetime` |
| Consistency fixes | Text columns | Standardize casing, whitespace, and labels |

```python
import pandas as pd
from sklearn.impute import KNNImputer

# Mean imputation (numeric)
sales["amount"] = sales["amount"].fillna(sales["amount"].mean())

# Mode imputation (categorical)
users["gender"] = users["gender"].fillna(users["gender"].mode()[0])

# KNN imputation (optional, if used in the notebook)
num_cols = ["age", "income"]  # placeholder columns
users[num_cols] = KNNImputer(n_neighbors=5).fit_transform(users[num_cols])

# Duplicates
sales = sales.drop_duplicates()

# Invalid values (example: non-positive amounts)
sales = sales[sales["amount"] > 0]

# Date conversion
sales["purchase_date"] = pd.to_datetime(sales["purchase_date"], errors="coerce")

# Consistency
inventory["category"] = inventory["category"].str.strip().str.title()
```

---

### STEP 03 | Outlier Handling

**Topics:** Z-score method, IQR method, boxplot visualization, winsorization, before vs after comparison.

**Z-score**

$$Z = \frac{X - \mu}{\sigma}$$

**Interquartile Range**

$$IQR = Q_3 - Q_1$$

$$\text{Lower Bound} = Q_1 - 1.5 \times IQR$$

$$\text{Upper Bound} = Q_3 + 1.5 \times IQR$$

```python
import numpy as np
from scipy import stats
from scipy.stats.mstats import winsorize

col = sales["amount"]

# Z-score method (|Z| > 3 is a common threshold)
z = np.abs(stats.zscore(col, nan_policy="omit"))
z_outliers = col[z > 3]

# IQR method
q1, q3 = col.quantile(0.25), col.quantile(0.75)
iqr = q3 - q1
lower, upper = q1 - 1.5 * iqr, q3 + 1.5 * iqr
iqr_outliers = col[(col < lower) | (col > upper)]

# Winsorization (cap the lowest and highest 5%)
sales["amount_winsorized"] = np.asarray(winsorize(col, limits=[0.05, 0.05]))
```

| Method | Idea | Handling |
|:--|:--|:--|
| Z-score | Distance from the mean in standard deviations | Detect extreme values |
| IQR | Distance beyond the quartile fences | Detect extreme values |
| Winsorization | Cap values at chosen percentiles | Reduce outlier influence without deleting rows |

The thresholds (`3` for Z-score, `1.5` for IQR, and the winsorization limits) are conventional defaults and can be tuned to the data.

---

### STEP 04 | Data Transformation

**Topics:** date feature extraction (day, month, year), label encoding, one-hot encoding, ordinal encoding, binning (Low / Medium / High spending groups), log transformation, square root transformation.

**Log transformation**

$$X' = \log(1 + X)$$

**Square root transformation**

$$X' = \sqrt{X}$$

```python
import numpy as np
import pandas as pd
from sklearn.preprocessing import LabelEncoder, OrdinalEncoder

# Date features
sales["day"] = sales["purchase_date"].dt.day
sales["month"] = sales["purchase_date"].dt.month
sales["year"] = sales["purchase_date"].dt.year

# Label encoding
users["gender_label"] = LabelEncoder().fit_transform(users["gender"])

# One-hot encoding
inventory = pd.get_dummies(inventory, columns=["category"], prefix="cat")

# Ordinal encoding (define the order explicitly)
order = [["Low", "Medium", "High"]]
users["tier_ordinal"] = OrdinalEncoder(categories=order).fit_transform(users[["tier"]])  # placeholder column

# Binning: Low / Medium / High customer spending groups (quantile-based)
customer_spend["spend_group"] = pd.qcut(
    customer_spend["total_spend"], q=3, labels=["Low", "Medium", "High"]
)

# Skew-reducing transformations
sales["amount_log"] = np.log1p(sales["amount"])
sales["amount_sqrt"] = np.sqrt(sales["amount"])
```

| Technique | Purpose |
|:--|:--|
| Date extraction | Expose day, month, and year as numeric features |
| Label encoding | Map categories to integers |
| One-hot encoding | Represent nominal categories as binary columns |
| Ordinal encoding | Preserve a meaningful category order |
| Binning | Group customers into Low / Medium / High spenders |
| Log transformation | Reduce right-skew (requires `X > -1`) |
| Square root transformation | Moderately reduce skew (requires `X >= 0`) |

---

### STEP 05 | Feature Scaling

**Topics:** StandardScaler, MinMaxScaler, before vs after statistical comparison.

**StandardScaler**

$$Z = \frac{X - \mu}{\sigma}$$

**MinMaxScaler**

$$X_{scaled} = \frac{X - X_{min}}{X_{max} - X_{min}}$$

```python
from sklearn.preprocessing import StandardScaler, MinMaxScaler

num_cols = ["amount", "price"]  # placeholder columns

standardized = StandardScaler().fit_transform(sales[num_cols])
normalized = MinMaxScaler().fit_transform(sales[num_cols])

# Before vs after comparison
print(sales[num_cols].describe())
print(pd.DataFrame(standardized, columns=num_cols).describe())
print(pd.DataFrame(normalized, columns=num_cols).describe())
```

| Scaler | Resulting scale | Typical use |
|:--|:--|:--|
| `StandardScaler` | Mean ≈ 0, standard deviation ≈ 1 | Algorithms sensitive to feature variance |
| `MinMaxScaler` | Range 0 to 1 | Bounded inputs, distance-based methods |

---

### STEP 06 | Feature Construction

Four customer-level features are engineered from the transaction data.

| # | Feature | Description |
|:--:|:--|:--|
| 1 | Average Monthly Spend per Customer | Typical monthly spending level |
| 2 | Frequency of Purchase | How often a customer transacts |
| 3 | Days Since Last Purchase | Recency of customer activity |
| 4 | Category-wise Total Expenditure | Spending split across product categories |

**Average Monthly Spend**

$$\text{Average Monthly Spend} = \frac{\text{Total Customer Spend}}{\text{Number of Active Months}}$$

**Purchase Frequency**

$$\text{Purchase Frequency} = \text{Count of Customer Transactions}$$

**Days Since Last Purchase**

$$\text{Days Since Last Purchase} = \text{Reference Date} - \text{Last Purchase Date}$$

**Category-wise Total Expenditure**

$$\text{Category Expenditure} = \sum \text{Purchase Amounts for Each Customer and Product Category}$$

```python
import pandas as pd

# Merge sales with inventory so each transaction has its category
txn = sales.merge(inventory[["product_id", "category"]], on="product_id", how="left")

# 1. Average monthly spend
txn["year_month"] = txn["purchase_date"].dt.to_period("M")
monthly = txn.groupby("user_id").agg(
    total_spend=("amount", "sum"),
    active_months=("year_month", "nunique"),
)
monthly["avg_monthly_spend"] = monthly["total_spend"] / monthly["active_months"]

# 2. Purchase frequency
frequency = txn.groupby("user_id").size().rename("purchase_frequency")

# 3. Days since last purchase
reference_date = txn["purchase_date"].max()  # or a fixed reference date
last_purchase = txn.groupby("user_id")["purchase_date"].max()
recency = (reference_date - last_purchase).dt.days.rename("days_since_last_purchase")

# 4. Category-wise total expenditure
category_spend = (
    txn.pivot_table(index="user_id", columns="category",
                    values="amount", aggfunc="sum", fill_value=0)
       .add_prefix("spend_")
)

customer_features = (
    monthly[["avg_monthly_spend"]]
    .join(frequency)
    .join(recency)
    .join(category_spend)
    .reset_index()
)
```

---

### STEP 07 | Final Dataset Preparation

**Topics:** merging Users, Sales, and Inventory; before vs after record comparison; feature count report; missing values comparison; outlier count comparison; export.

```python
final_df = (
    sales
    .merge(users, on="user_id", how="left")
    .merge(inventory, on="product_id", how="left")
    .merge(customer_features, on="user_id", how="left")
)

final_df.to_csv("data/processed/final_cleaned_dataset.csv", index=False)
```

| Report | What it compares |
|:--|:--|
| Record comparison | Original records vs cleaned records |
| Feature count | Original columns vs columns after engineering |
| Missing values | Total missing values before vs after cleaning |
| Outlier count | Outliers detected before vs after handling |

Actual figures are summarized in [Results & Project Summary](#results--project-summary).

---

### STEP 08 | Bonus: Automated EDA

**Topics:** YData Profiling, automated statistical analysis, missing value analysis, correlation analysis, variable distributions, HTML report generation.

```python
from ydata_profiling import ProfileReport

profile = ProfileReport(final_df, title="Customer Purchase Behavior: EDA Report", explorative=True)
profile.to_file("reports/eda_report.html")
```

| Report section | Insight |
|:--|:--|
| Overview | Row, column, and data type summary |
| Variables | Distribution and statistics for each column |
| Missing values | Pattern and count of missing data |
| Correlations | Relationships between numeric variables |
| Alerts | Automatically flagged data quality issues |

> This step is optional. The profiling report can be slow on very large datasets.

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Mathematics Behind the Project

Only the concepts used directly in this workflow are covered.

### 1. Arithmetic Mean

$$\mu = \frac{1}{n}\sum_{i=1}^{n} x_i$$

**In this project:** used for mean imputation and as the center in Z-score and standardization.

### 2. Variance

$$\sigma^2 = \frac{1}{n}\sum_{i=1}^{n}(x_i - \mu)^2$$

**In this project:** measures the spread of numeric features such as purchase amount and price.

### 3. Standard Deviation

$$\sigma = \sqrt{\frac{1}{n}\sum_{i=1}^{n}(x_i - \mu)^2}$$

**In this project:** the scale unit used in Z-score outlier detection and standardization.

### 4. Z-score

$$Z = \frac{X - \mu}{\sigma}$$

**In this project:** flags values far from the mean (commonly $|Z| > 3$) as potential outliers.

### 5. Interquartile Range

$$IQR = Q_3 - Q_1$$

$$[\,Q_1 - 1.5 \times IQR,\; Q_3 + 1.5 \times IQR\,]$$

**In this project:** defines the fences for the IQR outlier method and the whiskers of boxplots.

### 6. Min-Max Scaling

$$X_{scaled} = \frac{X - X_{min}}{X_{max} - X_{min}}$$

**In this project:** rescales features into the range 0 to 1 using `MinMaxScaler`.

### 7. Standardization

$$Z = \frac{X - \mu}{\sigma}$$

**In this project:** rescales features to zero mean and unit variance using `StandardScaler`.

### 8. Log Transformation

$$X' = \log(1 + X)$$

**In this project:** reduces right-skew in features such as purchase amount. The `1 +` term keeps zero values valid.

### 9. Square Root Transformation

$$X' = \sqrt{X}$$

**In this project:** a milder skew-reducing alternative to the log transform for non-negative data.

### 10. Quantile-based Binning

$$\text{bin}(x) = k \quad \text{if} \quad Q_{(k-1)/m} < x \le Q_{k/m}, \quad k = 1,\dots,m$$

**In this project:** with $m = 3$, customers are split into Low, Medium, and High spending groups of roughly equal size (`pd.qcut`).

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Data Visualization & Analytics

The charts below are **placeholders**. Run the notebook, save each figure to `outputs/visualizations/` using the exact filenames shown, and the previews will render automatically. No chart in this README represents actual results until you add the real images.

```python
# Save any notebook figure with a matching filename
import os
os.makedirs("outputs/visualizations", exist_ok=True)
plt.savefig("outputs/visualizations/sales_distribution.png", dpi=200, bbox_inches="tight")
```

### Distributions

| Sales Amount Distribution | Product Price Distribution |
|:--:|:--:|
| ![Sales distribution](outputs/visualizations/sales_distribution.png) | ![Price distribution](outputs/visualizations/price_distribution.png) |
| `sales_distribution.png` | `price_distribution.png` |

### Outlier Analysis

| Outlier Detection (Boxplots, Z-score, IQR boundaries) | Before vs After Winsorization |
|:--:|:--:|
| ![Outlier detection](outputs/visualizations/outlier_detection.png) | ![Winsorization comparison](outputs/visualizations/winsorization_comparison.png) |
| `outlier_detection.png` | `winsorization_comparison.png` |

### Transformation & Scaling

| Original vs Transformed Distribution | StandardScaler vs MinMaxScaler |
|:--:|:--:|
| ![Transformation comparison](outputs/visualizations/transformation_comparison.png) | ![Scaling comparison](outputs/visualizations/scaling_comparison.png) |
| `transformation_comparison.png` | `scaling_comparison.png` |

### Customer Insights

| Customer Spending Segmentation | Category-wise Expenditure |
|:--:|:--:|
| ![Spending segmentation](outputs/visualizations/spending_segmentation.png) | ![Category expenditure](outputs/visualizations/category_expenditure.png) |
| `spending_segmentation.png` | `category_expenditure.png` |

<details>
<summary><b>Visualization checklist</b></summary>

| Visualization | Filename | Added |
|:--|:--|:--:|
| Sales Amount Distribution | `sales_distribution.png` | [ ] |
| Product Price Distribution | `price_distribution.png` | [ ] |
| Outlier Detection (Boxplots, Z-score, IQR) | `outlier_detection.png` | [ ] |
| Before vs After Winsorization | `winsorization_comparison.png` | [ ] |
| Original vs Transformed Distribution | `transformation_comparison.png` | [ ] |
| StandardScaler vs MinMaxScaler | `scaling_comparison.png` | [ ] |
| Customer Spending Segmentation | `spending_segmentation.png` | [ ] |
| Category-wise Expenditure | `category_expenditure.png` | [ ] |

</details>

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Key Features

| | | |
|:--|:--|:--|
| **Multi-format Data Loading**<br/>CSV, JSON, and SQL sources in one workflow | **Data Quality Assessment**<br/>Shape, types, missing values, and duplicate checks | **Statistical Outlier Detection**<br/>Z-score and IQR methods with winsorization |
| **Advanced Data Transformation**<br/>Date extraction, encoding, binning, log and square root | **Feature Scaling**<br/>StandardScaler and MinMaxScaler with comparison | **Customer Feature Engineering**<br/>Spend, frequency, recency, and category expenditure |
| **Dataset Integration**<br/>Users, Sales, and Inventory merged into one table | **Automated EDA**<br/>YData Profiling HTML report *(optional)* | |

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Project Folder Structure

```text
Customer-Purchase-Behavior-Analyzer/
│
├── data/
│   ├── raw/
│   │   ├── users.csv
│   │   ├── sales.json
│   │   └── inventory.sql
│   └── processed/
│       └── final_cleaned_dataset.csv
│
├── notebooks/
│   └── main.ipynb
│
├── reports/
│   ├── summary_report.md          (optional)
│   └── eda_report.html            (optional)
│
├── src/                           (optional: modular scripts)
│   ├── data_loading.py
│   ├── data_cleaning.py
│   ├── outlier_handling.py
│   ├── data_transformation.py
│   ├── feature_scaling.py
│   └── feature_engineering.py
│
├── outputs/
│   └── visualizations/
│
├── README.md
├── requirements.txt
└── .gitignore
```

| Path | Purpose |
|:--|:--|
| `data/raw/` | Original, unmodified source datasets |
| `data/processed/` | Final cleaned and engineered dataset |
| `notebooks/main.ipynb` | Main end-to-end workflow notebook |
| `reports/summary_report.md` | Written project summary *(optional)* |
| `reports/eda_report.html` | Automated YData Profiling report *(optional, generated by Step 08)* |
| `src/` | Modular Python scripts for each stage *(optional)* |
| `outputs/visualizations/` | Saved charts used in this README |
| `requirements.txt` | Python dependencies |

> This tree is the intended layout. Confirm each file exists in your repository before publishing, and remove entries that do not apply.

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Installation & Execution

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/Customer-Purchase-Behavior-Analyzer.git
cd Customer-Purchase-Behavior-Analyzer
```

**2. Create and activate a virtual environment**

```bash
# macOS / Linux
python -m venv venv
source venv/bin/activate
```

```bash
# Windows (PowerShell)
python -m venv venv
venv\Scripts\Activate.ps1
```

**3. Install requirements**

```bash
pip install -r requirements.txt
```

<details>
<summary><b>Suggested requirements.txt</b></summary>

```text
pandas
numpy
scipy
scikit-learn
matplotlib
seaborn
ydata-profiling
jupyter
```

`sqlite3` is part of the Python standard library and does not need to be installed.

</details>

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Run the notebook**

Open `notebooks/main.ipynb` and choose **Kernel → Restart & Run All**.

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Results & Project Summary

> The values below are **placeholders**. Fill them in from your notebook output. No results have been assumed.

### Key Metrics

| Metric | Value |
|:--|:--:|
| Original Records | `[to be filled]` |
| Cleaned Records | `[to be filled]` |
| Features Created | `[to be filled]` |
| Final Dataset Rows | `[to be filled]` |
| Final Dataset Columns | `[to be filled]` |

### Before vs After

| Measure | Before | After |
|:--|:--:|:--:|
| Missing Values | `[to be filled]` | `[to be filled]` |
| Outliers | `[to be filled]` | `[to be filled]` |
| Duplicate Rows | `[to be filled]` | `[to be filled]` |

### Summary

The workflow loads three heterogeneous sources, cleans and standardizes them, treats outliers, transforms and scales features, constructs four customer-level features, and merges everything into a single analysis-ready dataset, with an optional automated EDA report.

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Business Applications

> These are **potential applications** of the engineered features. They are not proven business outcomes of this preprocessing project.

| Application | Supporting features |
|:--|:--|
| Customer segmentation | Average monthly spend, spending groups, purchase frequency |
| Purchase frequency analysis | Purchase frequency |
| Spending behavior analysis | Average monthly spend, transformed and scaled amounts |
| Customer engagement analysis | Purchase frequency, days since last purchase |
| Category-level expenditure analysis | Category-wise total expenditure |
| Recency-based customer analysis | Days since last purchase |
| Marketing strategy development | Combined insights from the segments above |

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Skills Demonstrated

| | | |
|:--|:--|:--|
| Python Programming | Data Manipulation | Data Cleaning |
| Exploratory Data Analysis | Statistics | Outlier Detection |
| Data Transformation | Feature Engineering | Feature Scaling |
| SQL | Data Visualization | Analytical Thinking |

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:2563EB,100:7C3AED" width="100%" alt=""/>

## Author

<div align="center">

### Tej Patel

**Project:** Customer Purchase Behavior Analyzer

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=3500&pause=1200&color=A78BFA&center=true&vCenter=true&width=520&lines=Turning+raw+data+into+clean%2C+usable+insight" alt="Closing tagline" />

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:7C3AED,55:2563EB,100:050816&section=footer" alt="" width="100%"/>

</div>
