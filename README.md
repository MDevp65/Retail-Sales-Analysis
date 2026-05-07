# 🛒 Retail Sales — Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?style=flat&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13+-3776AB?style=flat&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-2ecc71?style=flat)

> A complete, production-ready Exploratory Data Analysis on a retail sales dataset covering data cleaning, outlier handling, feature engineering, and business insights — built with Python, Pandas, Seaborn, and Matplotlib.

---

## 📁 Repository Structure

```
📦 retail-sales-eda
 ┣ 📓 eda_retail_sales_FINAL.ipynb   ← Main analysis notebook
 ┣ 📊 retail_sales.csv               ← Dataset (1,825 rows × 6 columns)
 ┗ 📄 README.md                      ← You are here
```

---

## 📊 Dataset Overview

| Column | Type | Description |
|---|---|---|
| `Date` | string → datetime | Transaction date |
| `Category` | string | Product category (Electronics, Clothing, etc.) |
| `Sales` | float | Revenue per transaction |
| `Quantity` | float | Units sold |
| `Profit` | float | Profit per transaction |
| `Region` | string | Geographic region (North, South, East, West) |

- **Rows:** 1,825
- **Columns:** 6
- **Date Range:** January 2023 — December 2023

---

## 🔬 Analysis Sections

### 1. 📥 Loading & Quick Overview
- Import libraries and set visualization style
- Load dataset and inspect first rows

### 2. 🔍 Basic Dataset Information
- Shape, dtypes, missing values
- Summary statistics

### 3. 🧹 Handling Missing Values
- Detected fake NaN strings: `"NaN?"`, `"Null"`, `"Nan"`, `"null"`
- Imputed **categorical** columns (Category, Region) using **mode**
- Imputed **numeric** columns (Sales, Quantity) using **median**

### 4. 📦 Outlier Detection & Handling *(New Section)*
- Detected outliers using **IQR (Interquartile Range)** method
- Found **50 Sales outliers** (including 45 zero-value entries)
- Found **16 Profit outliers** (high-end values above $576)
- Applied **Winsorization (IQR Capping)** to handle outliers
- Visualized distributions before and after handling
- Quantity had no outliers ✅

### 5. 🔄 Data Cleaning & Feature Engineering
- Converted `Date` to datetime format
- Extracted: `Month`, `Quarter`, `DayOfWeek`, `MonthName`
- Ensured numeric columns are properly typed

### 6. 📈 Statistical Summary
- Descriptive statistics for all numeric columns
- Category-wise and Region-wise summary tables

### 7. 📅 Monthly Sales Trend Analysis
- Monthly aggregation of Sales, Profit, Quantity
- Line chart visualization of trends

### 8. 🏷️ Category Performance Analysis
- Sales and Profit comparison across 5 categories
- Bar chart with value labels

### 9. 🗺️ Regional Performance Analysis
- Sales distribution across North, South, East, West
- Pie chart visualization

### 10. 📆 Day of Week Analysis
- Average Sales and Profit by day
- Identifies best performing day of week

### 11. 🔗 Correlation Analysis
- Correlation matrix of numeric columns
- Seaborn heatmap visualization

### 12. 📊 4-Chart Dashboard
- Combined dashboard: Monthly Trend + Category + Region + Daily pattern

### 13. 💡 Key Insights & Recommendations
- Business findings and actionable recommendations
- Profit margin analysis by category

---

## 🔑 Key Findings

```
✦ Overall Profit Margin     : ~25.4%
✦ Sales Outliers Found      : 50 rows (45 zero-value entries)
✦ Profit Outliers Found     : 16 rows (high-end values)
✦ Missing Values Handled    : Category(4), Sales(2), Quantity(5), Region(5)
✦ Fake NaN Strings Cleaned  : "NaN?", "Null", "Nan" replaced properly
```

---

## 🛠️ Technologies Used

| Library | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, manipulation |
| `numpy` | Numerical operations |
| `matplotlib` | Base plotting |
| `seaborn` | Statistical visualizations |
| `datetime` | Date parsing and feature extraction |

---

## 🚀 How to Run

**1. Clone the repository:**
```bash
git clone https://github.com/MDevp65/retail-sales-eda.git
cd retail-sales-eda
```

**2. Install dependencies:**
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**3. Launch the notebook:**
```bash
jupyter notebook eda_retail_sales_FINAL.ipynb
```

---

## 📚 What I Learned

- Real-world data is **never clean** — fake NaN strings are common
- **Zero values** in Sales are outliers, not missing data — context matters
- **Winsorization is better than dropping** when dataset is small
- Feature engineering from dates unlocks powerful time-based analysis
- Always visualize **before AND after** any data transformation

---

## 🤝 Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Muhammad%20Muneeb-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/muneeb1115/)
[![GitHub](https://img.shields.io/badge/GitHub-MDevp65-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/MDevp65)

---

> *"Data is only as good as the cleaning you put into it."*
> — Muhammad Muneeb
