# 💳 Financial Transaction Data Cleaning

> **Transforming 15,900 messy financial records into analysis-ready data using Python**

---

## 📊 Project Overview

**Challenge:** Raw transaction data with multiple date formats, mixed currencies, and thousands of missing values.  
**Solution:** Systematic data cleaning pipeline using statistical methods and validation rules.  
**Result:** 14,000 high-quality records ready for business analysis.

![alt text](dataset_pic.png)

---

## 🎯 The Problem

```
15,900 transactions  →  Chaos
├── 3 date formats (YYYY-MM-DD, MM/DD/YYYY, DD-MM-YY)
├── 3 currencies (USD, INR, CNY)
├── 5,953 missing values 
├── 900 duplicates (5.66%)
└── Invalid data (negative amounts, future dates)
```

---

## ✨ The Solution

### **1. Currency Standardization**
```python
Rs.5000, ¥1000, $500  →  $5000, $1000, $500
```
- Regex pattern matching for symbol extraction
- Real-time conversion rates applied
- Single currency baseline (USD)

### **2. Date Normalization**
```python
Input:  2023-01-15, 01/15/2023, 15-01-23
Output: 2023-01-15 (ISO 8601)
```
- Custom regex parser
- Format detection & conversion
- Chronological validation

### **3. Intelligent Null Handling**
| Data Type | Strategy | Why? |
|-----------|----------|------|
| Dates | Backward fill | Preserves chronology |
| Numbers | Median | Outlier-resistant |
| Categories | Mode | Most frequent value |

### **4. Data Validation Rules**
```python
❌ Negative amounts  →  Converted to positive
❌ Future dates      →  Removed  
❌ Extreme outliers  →  Removed
```

---

## 📈 Results

### **Data Quality Transformation**

| Metric | Before | After | Impact |
|--------|--------|-------|--------|
| Missing Values | 5,953 | 0 | ✅ 100% filled |
| Duplicates | 900 | 0 | ✅ 100% removed |
| Date Formats | 3 types | ISO 8601 | ✅ Standardized |
| Currencies | 3 types | USD | ✅ Unified |
| Total Rows | 15,900 | 14,000 | ✅ 88% retained |

---

### **Business Insights Unlocked**

```
💰 Financial Health
   Total Income:    $76.9M
   Total Expenses:  $71.7M
   Net Balance:     +$5.1M

📊 Transaction Patterns
   Avg Transaction:     $10,791
   Top Payment Method:  Card (29.3%)
   Busiest Location:    Pune (398 transactions)
```

---

## 🛠️ Technical Stack

```python
pandas      # Data manipulation
numpy       # Numerical operations
re          # Regex pattern matching
statistics  # Median, mode calculations
```

---

## 💡 Key Takeaways

> **"Clean data beats fancy algorithms"**

1. **Statistical methods work** → Median/mode outperform random guessing
2. **Validation is critical** → Caught 80% of errors automatically  
3. **Quality > Quantity** → Better to have 14K clean rows than 15.9K messy ones

---

## 📁 Project Structure

```
📦 transaction-cleaning/
├── 📄 raw_data.csv          # Original dataset
├── 📄 cleaned_data.csv      # Final output
├── 📓 cleaning_pipeline.ipynb   # Full workflow
└── 📄 README.md             # You are here
```

---

## 💪 Skills Demonstrated

- Data quality assessment
- Regex pattern matching
- Statistical imputation methods
- Outlier detection & removal
- Data validation frameworks
- Pandas optimization techniques

---

## 📬 Contact

**Open for data analyst opportunities**  
*Specialized in data cleaning, validation, analysis and quality assurance*

---

<div align="center">

**[View Code](https://github.com/SamandarMirzayev/Data-Cleaning-and-Processing/blob/main/cleaning_pipeline.ipynb) • [Download Data](https://raw.githubusercontent.com/SamandarMirzayev/Data-Cleaning-and-Processing/refs/heads/main/raw_data.csv) • [LinkedIn](www.linkedin.com/in/samandar-mirzayev)**

Made with 🐍 Python & ☕ Coffee

</div>