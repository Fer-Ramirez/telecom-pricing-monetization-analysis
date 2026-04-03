# 📊 ConnectaTel — Pricing Analysis: Identifying Monetization Gaps in Customer Usage

## 🎯 Business Problem

ConnectaTel aims to optimize its mobile plans and pricing strategy. However, it is unclear whether current plans effectively capture customer value or align with actual usage behavior.

This project evaluates customer usage patterns to identify:

- Revenue leakage
- Misalignment between usage and pricing
- Opportunities for plan optimization

---

## 💡 Key Business Insights

- **No behavioral drivers of plan adoption**
Usage intensity and age do not explain Premium subscription behavior.
- **High-value users are not monetized**
High-usage customers generate more activity but are not more likely to upgrade.
- **No monetization mechanism exists**
Overage is virtually nonexistent:
    - Average ≈ **0.002 months**
    - Median / P75 = **0**
    - Maximum = **1 month**
- **Plans are overprovisioned**
Users rarely reach plan limits, eliminating upgrade pressure.

👉 **Conclusion:** The current pricing model is structurally misaligned with customer behavior and fails to capture value.

---

## 🧠 Analytical Approach

- Data cleaning with structural missingness (MCAR, MAR)
- Feature engineering (user-level aggregation, segmentation)
- Customer segmentation (usage & age groups)
- Cross-analysis (Usage × Plan × Age)
- Outlier detection and winsorization (99th percentile)
- Monetization analysis (overage as revenue proxy)

---

## 🛠 Tools & Skills Demonstrated

- Python (pandas, numpy, seaborn, matplotlib)
- Data cleaning & validation
- Exploratory Data Analysis (EDA)
- Customer segmentation
- Statistical reasoning
- Business insight generation

---

# 📁 Project Details

## 📂 Datasets Used

- **`plans.csv`**
Plan characteristics: price, included minutes, GB, overage costs
- **`users_latam.csv`**
User-level data: age, city, registration date, plan, churn
- **`usage.csv`**
Activity logs: calls (duration), messages (length), timestamps, event type

---

## 🔍 Analysis Workflow

1. **Data Exploration**
    - Structure, types, missing values, sentinel detection
2. **Data Cleaning & Validation**
    - Type conversion (categorical, datetime with UTC)
    - Sentinel replacement → `NaN`
    - Structural validation (`type` vs `duration/length`)
3. **Feature Engineering**
    - Aggregation to user-level metrics:
        - Total messages
        - Total calls
        - Total call minutes
    - Creation of:
        - Usage segments (Low, Medium, High)
        - Age groups (Young, Adult, Senior)
4. **Exploratory Data Analysis**
    - Statistical summaries
    - Histograms and boxplots
    - Outlier detection and treatment
5. **Segmentation & Behavioral Analysis**
    - Cross-segmentation (Age × Usage × Plan)
    - Identification of behavioral drivers
6. **Monetization Analysis**
    - Plan adoption vs usage
    - Overage behavior evaluation
7. **Insights & Recommendations**
    - Business interpretation
    - Pricing strategy recommendations

---

## ▶️ How to Run the Notebook

### Option 1: Google Colab (Recommended)

1. Upload the `.ipynb` file to Google Colab
2. Upload datasets (`plans.csv`, `users_latam.csv`, `usage.csv`)
3. Adjust file paths if needed
4. Run all cells sequentially

---

### Option 2: Local Environment

```
git clone <your-repo-link>
cd <repo-name>
pip install pandas numpy matplotlib seaborn
jupyter notebook
```

---

## 🔁 Reproducibility Guide

To reproduce the analysis:

1. Place all datasets in the working directory
2. Run the notebook **from top to bottom** (order is required)
3. Validate intermediate steps:
    - `.info()` and `.describe()` outputs
    - Data consistency checks
4. Ensure `user_profile` dataset is created before visualizations
5. Execute segmentation and overage analysis to replicate final insights

---

## 🎯 Final Takeaway

This project demonstrates that **data-driven pricing strategies must align with real customer behavior**. When usage does not translate into monetization, even well-segmented customers fail to generate differentiated value—highlighting the importance of designing pricing systems that create meaningful behavioral incentives.
