# dunnhumby-customer-analytics
Retail Customer Analytics using Python – RFM Segmentation, Churn Analysis, Campaign Effectiveness, Product Affinity and Customer Retention using Dunnhumby data.
# Retail Customer Analytics & Marketing Effectiveness
### Dunnhumby – The Complete Journey Dataset

## 1. Project Overview

This project explores retail transaction data to understand customer purchasing behaviour, customer segments, retention patterns, campaign effectiveness and product associations.

Using Python and data analytics techniques, the project examines how customers contribute to revenue, identifies valuable and potentially inactive customer groups, evaluates campaign performance and discovers products frequently purchased together.

The objective is to turn transactional data into actionable business insights that can support customer retention, marketing optimisation and retail decision-making.

## 2. Business Objectives

The project focuses on the following business questions:

- What are the overall sales and purchasing patterns?
- Which customer segments contribute the most revenue?
- Which customers may be at risk of becoming inactive?
- How does customer purchasing activity change across observation periods?
- Which marketing campaigns demonstrate positive or negative lift?
- Which products are frequently purchased together?
- How do spending patterns differ across demographic groups?
- Is household spending statistically different across income groups?

## 3. Dataset

**Dataset:** Dunnhumby – The Complete Journey

The dataset contains retail transaction records and supporting information about products, households, demographics, campaigns and coupons.

### Source tables

The analysis uses eight CSV files:

- `transaction_data.csv`
- `product.csv`
- `hh_demographic.csv`
- `campaign_desc.csv`
- `campaign_table.csv`
- `causal_data.csv`
- `coupon.csv`
- `coupon_redempt.csv`

Raw dataset files are not included in this GitHub repository.

## 4. Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Google Colab
- Git and GitHub

## 5. Data Preparation & Cleaning

The initial transaction dataset contained **2,595,732 rows and 12 columns**.

Data preparation included:

- Inspecting data types and dataset structure.
- Optimising transaction column data types.
- Checking missing values and duplicate records.
- Identifying zero and negative sales values.
- Identifying zero and negative quantities.
- Removing invalid transaction records.
- Handling missing and blank product descriptions.
- Merging transaction data with product and household demographic information.
- Validating the merged dataset to ensure no duplicate-row inflation.

### Data quality results

| Metric | Result |
|---|---:|
| Original transaction rows | 2,595,732 |
| Rows removed | 18,917 |
| Valid transaction rows | 2,576,815 |
| Exact duplicate transaction rows | 0 |
| Missing values in transaction data | 0 |
| Unique households | 2,500 |
| Households with demographic information | 801 |

Rows containing zero or negative sales values and/or zero or negative quantities were removed. These records were not automatically classified as customer returns.

Missing or blank product descriptions were replaced with `UNKNOWN`.

The final merged dataset contained **2,576,815 rows and 25 columns**. A validation check confirmed that the merge did not increase the transaction row count.

Transaction memory usage was reduced from approximately **237.6 MB to 163.4 MB**, a reduction of approximately **31.2%**.

## 6. Exploratory Data Analysis

The business overview provides an understanding of the overall retail dataset.

### Key business metrics

| Metric | Result |
|---|---:|
| Total households | 2,500 |
| Total baskets | 275,539 |
| Total valid transactions | 2,576,815 |
| Total sales value | Approximately 8.06 million |
| Average basket value | Approximately 29.24 |
| Average baskets per household | Approximately 110.22 |

*Sales values are reported in the dataset's original sales-value units.*

### Department contribution

The leading departments by revenue contribution include:

| Department | Revenue Share |
|---|---:|
| Grocery | 50.81% |
| Drug GM | 13.10% |
| Produce | 6.92% |
| Meat | 6.81% |
| Kiosk-Gas | 6.75% |
| Meat-Pckgd | 5.12% |
| Deli | 3.24% |
| Pastry | 1.51% |

**Key insight:** Grocery contributes approximately half of total sales, making it the largest department in the dataset.

## 7. Customer Segmentation – RFM Analysis

RFM analysis was performed to understand customer behaviour using three metrics:

- **Recency:** How recently a household made a purchase.
- **Frequency:** Number of unique baskets purchased.
- **Monetary:** Total household spending.

Households were scored using quintile-based rankings and assigned to five customer segments.

### Customer segment results

| Customer Segment | Households | Revenue | Average Spend | Revenue Share |
|---|---:|---:|---:|---:|
| Champions | 636 | 3.918M | 6,159.82 | 48.62% |
| Loyal | 517 | 1.978M | 3,825.92 | 24.55% |
| At Risk | 347 | 1.144M | 3,297.81 | 14.20% |
| Needs Attention | 816 | 0.800M | 979.80 | 9.92% |
| New / Promising | 184 | 0.218M | 1,184.45 | 2.70% |

### Key insights

- Champions represent 636 households and contribute 48.62% of total revenue.
- Loyal customers contribute another 24.55% of revenue.
- Together, Champions and Loyal customers contribute approximately 73.17% of revenue.
- The top 20% of households contribute approximately 53.05% of total revenue.
- Needs Attention is the largest segment by household count, with 816 households.

**Business implication:** Retaining high-value customers should be a priority, while targeted engagement can help improve purchasing activity among customers who need attention.

![Revenue by Customer Segment](outputs/figures/segment_revenue.png)

## 8. Customer Churn Analysis

Customer churn was defined as a household having **13 or more weeks of inactivity** since its last recorded purchase.

### Overall churn rate

**6.96%**

### Churn by customer segment

| Customer Segment | Churn Rate |
|---|---:|
| Needs Attention | 17.77% |
| At Risk | 8.36% |
| Other segments | 0% |

### Key insights

- Needs Attention has the highest observed churn rate.
- At Risk customers also require monitoring.
- The other segments have zero observed churn under the applied segment and churn definitions.

**Business implication:** Retention campaigns and personalised engagement should prioritise customers in the Needs Attention and At Risk segments.

*Note: This is a descriptive inactivity-based churn measure, not an independent predictive churn model. The RFM segment definitions also influence the observed segment-level churn patterns.*

![Churn Rate by Customer Segment](outputs/figures/churn_by_segment.png)

## 9. Customer Retention Analysis

Customer purchasing activity was examined across **26 consecutive four-week observation periods**.

Households were grouped according to their first observed purchase period in the available dataset.

### First observed purchase cohort sizes

| Observation Period | Households |
|---|---:|
| Period 0 | 447 |
| Period 1 | 521 |
| Period 2 | 616 |
| Period 3 | 681 |
| Period 4 | 223 |

These five cohorts account for 2,488 of the 2,500 households. The remaining 12 households first appear in later observation periods.

### Retention findings

- Active households increase from 447 in Period 0 to approximately 2,000 in the subsequent observation periods.
- Across much of the observation window, active household counts remain broadly between 1,959 and 2,052.
- The retention heatmap shows approximately 77%–83% retention across the main observed cohort-period combinations.
- The final observation period has fewer active households and may represent an incomplete period.

### Business interpretation

The relatively stable retention pattern suggests that a substantial proportion of observed households continue purchasing across subsequent periods.

This indicates an opportunity to strengthen repeat purchasing through loyalty programmes, personalised offers and targeted customer engagement.

**Important interpretation:** These are first observed purchase cohorts, not confirmed customer acquisition cohorts. The first recorded purchase in this dataset does not necessarily represent the date a customer joined the retailer. Therefore, the retention results should be interpreted as purchasing continuity within the available observation window rather than proof of long-term customer loyalty.

![Customer Retention Heatmap](outputs/figures/retention_heatmap.png)

## 10. Marketing Campaign Effectiveness

Campaign effectiveness was evaluated by comparing household spending between targeted and control groups.

Campaign lift per household was calculated to understand the difference in spending between the two groups.

To improve the reliability of campaign comparisons, campaigns with fewer than 30 targeted households were excluded from the displayed campaign analysis.

### Campaign coverage

| Metric | Result |
|---|---:|
| Total campaigns | 30 |
| Campaigns displayed | 25 |
| Campaigns excluded | 5 |

**Excluded campaigns:** 1, 3, 15, 27 and 28.

Each excluded campaign had fewer than 30 targeted households.

Campaign 1 showed positive lift but was still excluded because its targeted household count did not meet the minimum threshold.

### Campaign performance

Among the 25 displayed campaigns:

- 12 recorded positive lift.
- 13 recorded negative lift.

| Metric | Campaign | Lift per Household | Targeted Households |
|---|---:|---:|---:|
| Highest positive lift | 20 | +58.28 | 244 |
| Lowest lift | 24 | -98.81 | 100 |
| Large targeted campaign example | 18 | +14.94 | 1,133 |

### Key insights

- Campaign 20 recorded the highest positive lift per household.
- Campaign 24 recorded the lowest lift per household among the displayed campaigns.
- Campaign 18 demonstrated positive lift while reaching 1,133 targeted households.
- Campaign performance varied considerably, with both positive and negative results.

**Business implication:** Campaigns with positive lift can be investigated for potential replication, while campaigns with negative lift may require changes to targeting, offers or campaign design.

*Note: Campaign lift is descriptive and does not establish causality. Targeting was not treated as a randomised experiment, and the minimum 30-household threshold is a practical filtering rule rather than a statistical guarantee.*

![Campaign Lift Analysis](outputs/figures/campaign_lift.png)

## 11. Product Affinity Analysis

Market basket analysis was performed to identify products frequently purchased together.

The analysis focused on the **50 most frequently occurring commodities**.

### Basket coverage

| Metric | Result |
|---|---:|
| Total unique baskets in the dataset | 275,539 |
| Unique baskets included in affinity analysis | 200,000 |
| Commodities selected | 50 |
| Minimum support threshold | 0.5% |

The 200,000 baskets represent unique baskets containing at least one of the selected 50 commodities.

This is a filtered subset based on commodity frequency, not a random sample of the original baskets.

### Strongest product association

**Dry Noodles/Pasta → Pasta Sauce**

| Metric | Result |
|---|---:|
| Support | 2.71% |
| Confidence | 45.97% |
| Lift | 9.34 |

### Metric interpretation

- **Support:** The proportion of analysed baskets containing both products.
- **Confidence:** The proportion of baskets containing Dry Noodles/Pasta that also contain Pasta Sauce.
- **Lift:** How much more frequently the products occur together compared with the expected frequency if they were independent.

### Business implication

The association suggests an opportunity for product bundling, cross-selling and targeted recommendations.

*Note: Product associations do not establish that purchasing one product causes customers to purchase another. Lift should also be interpreted alongside support and confidence.*

![Top Product Associations](outputs/figures/top10_product_pairs.png)

## 12. Demographic Analysis

Demographic analysis examined household spending patterns using the available age and income information.

The demographic dataset contains information for **801 households**, compared with 2,500 households in the complete transaction dataset.

### Income observations

| Income Group | Average Household Spend |
|---|---:|
| 250K+ | 10,789.90 |
| 15–24K | 4,097.12 |

The 250K+ income group recorded the highest average spending, while the 15–24K group recorded the lowest among the income groups examined.

### Age observations

| Age Group | Average Household Spend |
|---|---:|
| 35–44 | 6,402.81 |
| 65+ | 4,241.03 |

The 35–44 age group recorded the highest average spending, while the 65+ group recorded the lowest.

### Key insight

Household spending differs across demographic groups, although the relationship is not necessarily linear across income categories.

*Note: Spending represents cumulative household spending over the available observation period, not monthly spending. Demographic findings apply only to households with available demographic information.*

## 13. Statistical Analysis – Income and Household Spending

A Kruskal–Wallis H test was conducted to examine whether household spending distributions differ across income groups.

The test was performed using household-level cumulative spending rather than individual transaction records.

Smaller income categories were combined into a single 175K+ group to avoid comparisons based on very small group sizes.

### Hypothesis

- **Null hypothesis (H₀):** Household spending distributions are the same across income groups.
- **Alternative hypothesis (H₁):** At least one income group has a different household spending distribution.

### Test results

| Metric | Result |
|---|---:|
| Test | Kruskal–Wallis H test |
| H-statistic | 58.40 |
| p-value | 2.73 × 10⁻⁹ |
| Significance level | 0.05 |

### Interpretation

The p-value is considerably smaller than the 0.05 significance level.

Therefore, the null hypothesis is rejected.

There is statistically significant evidence that household spending distributions differ across the income groups examined.

**Important:** The test identifies an overall difference but does not establish which specific income groups differ. Pairwise post-hoc testing would be required for that. The result also does not establish a causal relationship between income and spending.

## 14. Key Business Recommendations

Based on the analysis, the following actions could be considered:

1. **Protect high-value customers:** Focus retention efforts on Champions and Loyal customers, who contribute approximately 73.17% of revenue.
2. **Re-engage inactive customers:** Prioritise Needs Attention and At Risk households through targeted offers and personalised communication.
3. **Improve repeat purchasing:** Use loyalty initiatives and relevant promotions to encourage consistent purchasing behaviour.
4. **Optimise marketing campaigns:** Investigate campaigns with positive lift and review the targeting and offer strategies of campaigns with negative lift.
5. **Use product associations:** Explore cross-selling and product bundling opportunities using the identified product relationships.
6. **Apply demographic insights carefully:** Use spending differences to inform customer understanding while considering the limited demographic coverage.

## 15. Project Limitations

- The analysis covers only the data available in the Dunnhumby dataset.
- The `DAY` column is a sequential day counter, not a calendar date. Therefore, calendar-month and festival-based conclusions are not made.
- Demographic information is available for only 801 of the 2,500 households.
- The churn measure is based on observed inactivity and is not a predictive model.
- First observed purchase cohorts should not be interpreted as actual customer acquisition cohorts.
- The final retention observation period may be incomplete.
- Campaign lift is descriptive and does not establish causal effectiveness.
- Product affinity analysis covers a frequency-filtered subset of 200,000 baskets.
- The Kruskal–Wallis test identifies overall differences but does not identify specific differing income groups without further pairwise testing.

## 16. Project Structure

```text
dunnhumby-customer-analytics/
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
│       ├── top10_department_revenue.png
│       ├── top10_product_pairs.png
│       └── retention_heatmap.png
│
├── .gitignore
└── README.md
```

Raw and processed datasets are excluded from the GitHub repository.

## 17. Conclusion

This project demonstrates how retail transaction data can be used to understand customer behaviour, evaluate marketing performance and identify opportunities for business improvement.

Through data cleaning, exploratory analysis, RFM segmentation, churn analysis, retention analysis, campaign evaluation, product affinity analysis and statistical testing, the project provides a structured view of customer purchasing patterns.

The findings highlight the importance of retaining high-value customers, re-engaging inactive households, improving campaign performance and using product associations to support cross-selling opportunities.

Overall, the project demonstrates practical data analytics skills, including data preparation, analysis, visualisation, statistical interpretation and business-focused insight generation.