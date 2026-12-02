# dunnhumby-customer-analytics
Retail Customer Analytics using Python – RFM Segmentation, Churn Analysis, Campaign Effectiveness, Product Affinity and Customer Retention using Dunnhumby data.
# 🛒 Retail Customer Analytics & Marketing Effectiveness

### Customer Segmentation | Churn Analysis | Campaign Effectiveness | Product Affinity

## 📌 Project Overview

This project analyzes grocery retail transaction data from the **Dunnhumby – The Complete Journey** dataset to understand customer purchasing behaviour, identify high-value customers, detect customers at risk of leaving, and evaluate marketing campaign effectiveness.

The objective is to transform raw retail data into actionable business insights that can help retailers improve customer retention, increase revenue, and optimize marketing strategies.

## 🎯 Business Objectives

- Identify the most valuable customer segments using RFM analysis.
- Understand customer purchasing patterns and spending behaviour.
- Identify customers at risk of churn.
- Analyze customer retention across purchasing periods.
- Evaluate marketing campaign performance and coupon redemption.
- Discover frequently purchased product combinations.
- Explore customer spending patterns across demographic groups.
- Provide data-driven business recommendations.

## 📂 Dataset

**Source:** [Dunnhumby – The Complete Journey (Kaggle)](https://www.kaggle.com/datasets/frtgnn/dunnhumby-the-complete-journey)

The dataset contains approximately 2.6 million transaction records and information from 2,500 households.

It consists of eight CSV files:

- `transaction_data.csv`
- `product.csv`
- `hh_demographic.csv`
- `campaign_desc.csv`
- `campaign_table.csv`
- `causal_data.csv`
- `coupon.csv`
- `coupon_redempt.csv`

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab
- Git & GitHub

## 🔍 Analysis Performed

### 1. Data Cleaning & Preparation
- Inspected all eight datasets.
- Checked missing values and duplicate records.
- Identified zero and negative sales or quantity records.
- Filtered genuine sales transactions for analysis.
- Optimized data types to reduce memory usage.
- Standardized product labels.
- Merged transaction, product, and demographic information.

### 2. Business Performance Analysis
Calculated key business metrics:
- Total households
- Total baskets
- Total revenue
- Average basket value
- Average baskets per household
- Revenue contribution by department

### 3. RFM Customer Segmentation

Applied Recency, Frequency and Monetary analysis to classify customers into:

- Champions
- Loyal
- At Risk
- New / Promising
- Needs Attention

### 4. Churn & Retention Analysis

- Calculated customer inactivity using a 13-week threshold.
- Identified customer segments with higher churn rates.
- Analyzed active households across four-week periods.
- Built a customer cohort retention analysis.

### 5. Campaign & Coupon Effectiveness

- Compared spending before and after campaign periods.
- Calculated campaign lift per targeted household.
- Analyzed coupon redemption rates.
- Identified campaigns with stronger and weaker observed performance.

### 6. Product Affinity Analysis

Used product association and lift analysis to identify products frequently purchased together and potential cross-selling opportunities.

### 7. Demographic Analysis

Compared average household spending across available income and age groups.

## 📊 Key Business Findings

| Metric | Finding |
|---|---:|
| Total Households | 2,500 |
| Total Baskets | 275,539 |
| Total Revenue | 8.06 Million |
| Average Basket Value | 29.24 |
| Champions Revenue Share | 48.62% |
| Loyal Customer Revenue Share | 24.55% |
| Top 20% Customer Revenue Contribution | 53.05% |
| Overall Churn Rate | 6.96% |
| Needs Attention Churn Rate | 17.77% |
| Highest Positive Campaign Lift | +58.28 per household |
| Highest Coupon Redemption Rate | 18.89% |
| Highest Product Pair Lift | 9.34 |

### Important Insights

**1. High-value customers drive revenue**

The top 20% of households contribute approximately 53.05% of total revenue. Champions alone contribute 48.62%.

**2. Customer retention needs attention**

The Needs Attention segment has the highest churn rate at 17.77%, followed by At Risk customers at 8.36%.

**3. Campaign performance varies**

Campaign 20 recorded the highest positive observed lift of approximately 58.28 per targeted household. Campaign 15 recorded a negative lift of approximately 363.57, although its sample included only 17 targeted households.

**4. Coupon redemption varies by campaign**

Campaign 18 recorded the highest coupon redemption rate at 18.89%.

**5. Product combinations create cross-selling opportunities**

Dry Noodles/Pasta and Pasta Sauce recorded the highest product-pair lift of approximately 9.34.

**6. Grocery dominates department revenue**

The Grocery department contributes approximately 50.81% of total department revenue.

## 📈 Visualizations

### 1. Revenue by Customer Segment

![Revenue by Customer Segment](outputs/figures/segment_revenue.png)

### 2. Active Households per 4-Week Period

![Active Households](outputs/figures/active_households.png)

### 3. Campaign Lift Analysis

![Campaign Lift](outputs/figures/campaign_lift.png)

### 4. Churn Rate by Customer Segment

![Churn by Segment](outputs/figures/churn_by_segment.png)

### 5. Top 10 Departments by Share of Revenue

![Department Revenue](outputs/figures/top10_department_revenue.png)

### 6. Top 10 Product Pairs by Lift

![Product Affinity](outputs/figures/top10_product_pairs.png)

### 7. Customer Retention Heatmap

![Customer Retention](outputs/figures/retention_heatmap.png)

## 💡 Business Recommendations

Based on the analysis, the following strategies could help improve retail business performance:

**1. Strengthen Customer Loyalty**

Introduce loyalty rewards and exclusive benefits for Champions to retain high-value customers.

**2. Implement Targeted Retention Campaigns**

Prioritize Needs Attention and At Risk customers through personalized offers and timely win-back campaigns.

**3. Optimize Marketing Campaigns**

Study successful campaigns such as Campaign 20 and investigate underperforming campaigns before allocating additional marketing budgets.

**4. Introduce Product Bundling**

Use product affinity insights to create bundle offers for frequently purchased combinations, particularly Dry Noodles/Pasta and Pasta Sauce.

## ⚠️ Limitations & Data Considerations

- Demographic information is available for only 801 of the 2,500 households.
- Marketing campaigns were not randomly assigned; observed campaign lift does not establish causation.
- The DAY column represents a sequential counter rather than actual calendar dates.
- The final observation period may be incomplete.
- Some product descriptions are missing and were standardized as `UNKNOWN`.
- Small campaign and cohort samples require cautious interpretation.

## 📁 Project Structure

```text
dunnhumby-customer-analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── 01_analysis.ipynb
│
├── outputs/
│   └── figures/
│       ├── segment_revenue.png
│       ├── active_households.png
│       ├── campaign_lift.png
│       ├── churn_by_segment.png
│       ├── department_revenue_share.png
│       ├── top10_department_revenue.png
│       ├── top10_product_pairs.png
│       └── retention_heatmap.png
│
├── .gitignore
├── requirements.txt
└── README.md
```

## 🚀 How to Explore the Project

1. Clone or download this repository.
2. Open `notebooks/01_analysis.ipynb` in Google Colab or Jupyter Notebook.
3. Download the original dataset from the Kaggle source linked above.
4. Upload the eight CSV files when running the notebook in Google Colab.
5. Execute the notebook cells sequentially to reproduce the analysis and visualizations.

## 👩‍💻 Author

**Bhavya R.**

Aspiring Data Analyst | Python | SQL | Power BI | Data Analytics

---

*This project demonstrates practical data analytics skills, including data cleaning, exploratory data analysis, customer segmentation, retention analysis, marketing effectiveness, and business insight generation.*
