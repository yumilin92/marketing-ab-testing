# Marketing A/B Testing and Conversion Analysis

An e-commerce team ran an experiment (Control vs Variant_A) alongside campaigns on five channels. This project checks whether Variant_A should be rolled out, where users drop out of the purchase funnel, and which channels bring the revenue. Most of the work on the A/B test went into finding and fixing a group-assignment problem in the event data before reading the result.

## Data

[Marketing & E-Commerce Analytics Dataset](https://www.kaggle.com/datasets/geethasagarbonthu/marketing-and-e-commerce-analytics-dataset) (Kaggle, synthetic). Five tables:

| Table | Rows |
|---|---|
| Events (view, add_to_cart, purchase, click, bounce, with `experiment_group`) | 2,000,000 |
| Transactions | 103,127 |
| Customers | 100,000 |
| Products | 2,000 |
| Campaigns | 50 |

## Approach

- **Funnel:** unique customers at view → add_to_cart → purchase.
- **A/B test:** the metric is purchase conversion per user. H₀ says it is equal in both groups; the test is a two-sided chi-square on the 2×2 table, α = 0.05. The first pass counted almost every user in both groups (100,000 Control and 98,199 Variant_A out of 100,000 customers), because the group label is stored per event. I reassigned each user to one group (their last label) and reran the test.
- **Segments:** conversion by loyalty tier and device type.
- **Channels:** transactions joined to campaigns; revenue, transaction count and average order per channel.

## Results

**A/B test (one group per user)**

| Group | Users | Purchasers | Conversion |
|---|---|---|---|
| Control | 74,804 | 47,795 | 63.89% |
| Variant_A | 25,196 | 16,240 | 64.45% |

Difference +0.56 pp, chi-square 2.55, p = 0.11. Not significant, so the decision is not to roll out Variant_A. The first pass, with users counted in both groups, gave a 0.13 pp difference and p = 0.53.

![A/B test results](visuals/ab_test_results.png)

**Funnel:** view → cart 94.2%, cart → purchase 68.0%, view → purchase 64.0%. These rates are far above real e-commerce benchmarks because the data is synthetic.

**Channels**

| Channel | Revenue | Transactions | Avg order |
|---|---|---|---|
| Affiliate | €1,608K | 19,694 | €90.98 |
| Paid Search | €1,534K | 18,841 | €90.50 |
| Email | €1,358K | 16,741 | €89.86 |
| Display | €1,211K | 14,995 | €90.16 |
| Social | €973K | 11,901 | €90.76 |

Average order is about €90 on every channel, so revenue differences come from transaction volume. There is no spend data, so ROI cannot be computed.

![Campaign performance](visuals/campaign_performance.png)

## Limitations and next steps

- The data is synthetic, so the absolute conversion rates do not transfer to real traffic.
- The test result depends on the reassignment rule. Users switched groups between sessions, which a real experiment should prevent by fixing assignment per user. `.last()` picks the last label in row order, which is the most recent one only if events are stored in time order.
- The lift is reported without a confidence interval. Next: a 95% CI for the difference and a power check for the 75/25 split.
- The segment chart (`visuals/segment_analysis.png`) was computed before the fix. It divides purchase events by users and counts users under both labels, so it should not be read as segment-level conversion until it is redone.
- Channel budget decisions need cost per channel. CLV per channel and multi-touch attribution would be the next additions.

## How to run

Download the five CSVs from Kaggle into `data/` (not committed), then:

```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
jupyter notebook 01_ab_testing_analysis.ipynb
```

Python 3.12.

## Repository structure

```
01_ab_testing_analysis.ipynb   funnel, A/B test, segments, channels
visuals/                       charts saved by the notebook
```

## Author

Yulia Vovk · Tokyo · [Kaggle](https://kaggle.com/yuliavovk) · [GitHub](https://github.com/yumilin92)
