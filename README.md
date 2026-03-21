# 📊 Marketing A/B Testing & Conversion Analysis

A comprehensive marketing analytics project covering conversion funnel 
analysis, A/B testing, and campaign performance evaluation using a 
multi-table e-commerce dataset (2M+ events, 100K customers).

---

## 🔍 Key Questions Answered

1. What does the conversion funnel look like — where do users drop off?
2. Does Variant_A drive significantly higher conversion than Control?
3. Which customer segments respond differently to the experiment?
4. Which marketing channels drive the most revenue?

---

## 📊 Key Findings

### A/B Test Result
| Group | Users | Purchasers | Conversion Rate |
|-------|-------|------------|----------------|
| Control | 74,804 | 47,795 | 63.89% |
| Variant_A | 25,196 | 16,240 | 64.45% |

**Result: NOT significant** (p=0.1102 > 0.05) — do not roll out Variant_A.

### Campaign Performance by Channel
| Channel | Revenue | Transactions | Avg Order |
|---------|---------|--------------|-----------|
| **Affiliate** | **€1,608K** | 19,694 | €90.98 |
| Paid Search | €1,534K | 18,841 | €90.50 |
| Email | €1,358K | 16,741 | €89.86 |
| Display | €1,211K | 14,995 | €90.16 |
| Social | €973K | 11,901 | €90.76 |

---

## 💡 Key Insights

1. **A/B test shows no significant lift** — Variant_A's 0.56% improvement 
   is within random variation range (p=0.11)
2. **Methodological lesson** — users appeared in multiple experiment groups 
   across sessions; group assignment integrity is critical in A/B testing
3. **Affiliate is the top channel** — highest revenue driven by transaction 
   volume, not order value
4. **Average order value is channel-agnostic** (~€90) — pricing works 
   uniformly regardless of acquisition channel
5. **Social media underperforms** — lowest ROI, budget reallocation recommended

---

## 🛠️ Methods Used

- **Conversion funnel analysis** — view → add_to_cart → purchase
- **Chi-Square test** — statistical significance of A/B test results
- **Segment analysis** — conversion by loyalty tier and device type
- **Multi-table joins** — combining events, customers, campaigns, transactions
- **Data quality checks** — correcting user group assignment methodology

---

## 📁 Repository Structure

```
marketing-ab-testing/
│
├── visuals/
│   ├── conversion_funnel.png      # funnel overview
│   ├── ab_test_results.png        # A/B test statistical results
│   ├── segment_analysis.png       # conversion by loyalty tier and device
│   └── campaign_performance.png   # revenue by marketing channel
│
├── 01_ab_testing_analysis.ipynb
└── README.md
```

---

## 🛠️ Tech Stack

- **Python 3.12**
- **pandas / numpy** — data manipulation and multi-table joins
- **matplotlib / seaborn** — visualization
- **scipy.stats** — Chi-Square test for statistical significance
- **jupyter** — interactive analysis

---

## 📦 Dataset

**Source:** [Kaggle — Marketing & E-Commerce Analytics Dataset](https://www.kaggle.com/datasets/geethasagarbonthu/marketing-and-e-commerce-analytics-dataset)  
**Size:** 5 tables | 2M+ events | 100K customers | 50 campaigns

---

## 🚀 Getting Started

```bash
git clone https://github.com/yumilin92/marketing-ab-testing.git
cd marketing-ab-testing

pip install pandas numpy matplotlib seaborn scipy jupyter

jupyter notebook
```

---

## 👤 Author

**Yulia Vovk**  
Economics background + Data Science  
📍 Tokyo, Japan  
🔗 [Kaggle](https://kaggle.com/yuliavovk) | [GitHub](https://github.com/yumilin92)
