# Optimizing Cafe Revenue through Precision Analytics

A Business Data Management (BDM) capstone project that analyses 13 months of sales data from a small B2C coffee shop to find out why revenue swings so much from month to month and why a handful of products carry the business.

**Author:** Hari Pratap Maurya (Roll No. 22f3001353)
**Program:** IITM Online BS Degree Program, Indian Institute of Technology Madras
**Tools:** Microsoft Excel (pivot tables, charts, ABC and time-series analysis), Python (pandas, Matplotlib, Seaborn) in Google Colab

---

## Table of Contents

- [Overview](#overview)
- [Business Problems](#business-problems)
- [Dataset](#dataset)
- [Repository Structure](#repository-structure)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Reproducing the Analysis](#reproducing-the-analysis)
- [Limitations](#limitations)
- [Disclaimer](#disclaimer)

---

## Overview

The cafe is open daily from 6 AM to 11 PM and sells eight drinks: Latte, Americano with Milk, Cappuccino, Americano, Hot Chocolate, Cocoa, Cortado and Espresso. Between **March 2024 and March 2025** it recorded **3,547 transactions** worth **₹112,245.58**.

Two things stood out in the pre-analysis:

1. Revenue is very uneven. October 2024 and February 2025 are sharp peaks, with deep troughs in other months, which makes inventory and fixed-cost planning hard.
2. Four products bring in about 75% of revenue, while Cortado and Espresso together contribute under 10%.

This project quantifies both problems and turns the results into practical recommendations for the shop owner.

## Business Problems

| # | Problem | Question |
|---|---------|----------|
| 1 | **Improving sales effectiveness** | What drives the monthly revenue fluctuation, and how can it be smoothed out? |
| 2 | **Product performance gap** | How can the imbalance between top sellers and under-performing products be reduced? |

## Dataset

- **Source:** Kaggle, *Coffee Store Sales Data* (secondary data) – [add Kaggle link here]
- **Size:** 3,547 rows after cleaning, 1 Mar 2024 to 23 Mar 2025
- **Granularity:** one row per transaction

| Column | Description |
|--------|-------------|
| `hour_of_day` | Hour the order was placed (6–22 in this data) |
| `cash_type` | Payment method (cash / card) |
| `money` | Amount paid per transaction (₹) |
| `coffee_name` | Drink ordered |
| `Time_of_Day` | Morning / Afternoon / Night |
| `Weekday`, `Weekdaysort` | Day name and numeric order (Mon = 1 … Sun = 7) |
| `Month_name`, `Monthsort` | Month name and numeric order (Jan = 1 … Dec = 12) |
| `Date`, `Time` | Transaction date and time |

**Descriptive statistics:** average transaction value ₹31.65, minimum ₹18.12, maximum ₹38.70, standard deviation ₹4.88.

## Repository Structure

```
.
├── 22f3001353-_Proposal.pdf        # Project proposal (problem statement, approach, timeline)
├── 22f3001353_Final_report.pdf     # Final report (methods, results, recommendations)
├── BDM_ppt.pptx                    # Final presentation (10 slides)
├── Coffe_sales.xlsx                # Cleaned data + all pivot tables and charts
└── README.md
```

**Inside `Coffe_sales.xlsx`:**

| Sheet | Contents |
|-------|----------|
| `Coffe_sales` | Cleaned transaction-level data |
| `Revenue vs month and vs item` | Revenue by month and by product |
| `Pie chart` | Quantity sold per product |
| `ABC analysis` | Cumulative revenue share and A/B/C class (formula-driven) |
| `Monthly item revenue contribute` | Month × product revenue matrix (stacked column chart) |
| `Growth Rate Analysis` | Month-on-month revenue growth % |
| `Peak time`, `Sheet1` | Revenue by time of day and by hour |

## Methodology

1. **Data collection and cleaning:** downloaded from Kaggle; null checks, unique values and descriptive statistics done in Python (Google Colab).
2. **Exploratory analysis:** totals, averages, order counts and percentage shares by product, weekday, hour and month.
3. **Time-series analysis (Excel):** monthly revenue, month-on-month growth rate, product-wise monthly contribution and a month × product heatmap to spot seasonality and declining products.
4. **ABC / Pareto analysis (Excel):** products ranked by revenue and classed by cumulative share.
   - **A:** up to 80% of cumulative revenue
   - **B:** 80% to 95%
   - **C:** above 95%
5. **Peak analysis:** revenue and order volume by hour of day to inform staffing and stock.
6. **Visualisation:** line, bar, pie, stacked column, Pareto chart and heatmap.

## Key Findings

### Revenue

| Metric | Value |
|--------|-------|
| Total revenue | ₹112,245.58 |
| Total orders | 3,547 |
| Average transaction value | ₹31.65 |
| Average monthly revenue | ≈ ₹8,634 |
| Average daily revenue | ≈ ₹283 |
| Highest month | Oct 2024: ₹13,891 |
| Second highest | Feb 2025: ₹13,215 |
| Lowest month | Apr 2024: ₹5,720 |
| Biggest rise / fall (MoM) | Feb 2025: +106.5% / Nov 2024: −38.2% |

### Product performance (ABC analysis)

| Product | Revenue (₹) | Share of revenue | Orders | Class |
|---------|------------:|-----------------:|-------:|:-----:|
| Latte | 26,875 | 23.9% | 757 | A |
| Americano with Milk | 24,751 | 22.1% | 809 | A |
| Cappuccino | 17,439 | 15.5% | 486 | A |
| Americano | 14,650 | 13.1% | 564 | A |
| Hot Chocolate | 9,933 | 8.8% | 276 | B |
| Cocoa | 8,521 | 7.6% | 239 | B |
| Cortado | 7,385 | 6.6% | 287 | C |
| Espresso | 2,690 | 2.4% | 129 | C |

- Latte earns the most revenue, while Americano with Milk sells the most units.
- The four Class A products generate **74.6%** of revenue, so the shop depends heavily on a few drinks.
- Milk-based drinks dominate demand; black coffee (Espresso) is a niche.
- Cortado sells more units than Hot Chocolate and Cocoa but earns less revenue.

### Peak hours

| Hour | Revenue (₹) |
|------|------------:|
| 10 AM | 10,199 |
| 4 PM | 9,032 |
| 11 AM | 8,453 |

These three hours together bring in roughly ₹28k and about 900 cups.

## Recommendations

1. **Protect Class A products:** keep Latte, Americano with Milk, Cappuccino and Americano in stock all year and promote them consistently.
2. **Lift Class B products:** use combo offers (for example, Hot Chocolate or Cocoa with a snack) to move them up.
3. **Rework Class C products:** try pricing changes, buy-1-get-1 offers or combos for Cortado and Espresso, and review whether both need to stay on the menu.
4. **Smooth the revenue cycle:** run discounts and promotions in weak months (July, November, January) so growth stops dipping negative.
5. **Staff to demand:** add staff in the 9–11 AM, 3–4 PM and 6–8 PM windows, and use part-time or flexible staff off-peak; cross-train staff to cover multiple roles.
6. **Capture customer data:** collect basic customer details at ordering to send offers, identify repeat customers and track monthly spend.

## Reproducing the Analysis

**In Excel:** open `Coffe_sales.xlsx`. Every analysis sheet is built from pivot tables over the `Coffe_sales` sheet; the ABC classification uses a cumulative-percentage formula.

**In Python** (headline numbers and ABC table):

```python
import pandas as pd

df = pd.read_excel("Coffe_sales.xlsx", sheet_name="Coffe_sales")

print(df.shape, df["money"].sum().round(2), df["money"].mean().round(2))

# ABC analysis
abc = (df.groupby("coffee_name")
         .agg(revenue=("money", "sum"), orders=("money", "size"))
         .sort_values("revenue", ascending=False))
abc["cum_pct"] = abc["revenue"].cumsum() / abc["revenue"].sum()
abc["class"] = abc["cum_pct"].apply(lambda x: "A" if x <= 0.80 else "B" if x <= 0.95 else "C")
print(abc.round(4))

# Monthly revenue and month-on-month growth
monthly = df.set_index("Date")["money"].resample("MS").sum()
print(monthly.round(2))
print((monthly.pct_change() * 100).round(2))
```

Requires `pandas` and `openpyxl`.

## Limitations

- Single cafe, a single dataset and only 13 months, so there is just one October and one February to learn from; seasonality cannot be confirmed from this.
- The data ends on **23 March 2025**, so March 2025 is a partial month. Its −24.4% growth figure is partly an artefact of that and should be read with caution.
- Reasons given for the October and February spikes (festive season, weather, promotions) are hypotheses; the dataset has no promotion, weather or footfall data to test them.
- Revenue is per transaction; there is no customer ID, so repeat-customer behaviour cannot be measured.

## Disclaimer

This is an academic project built on a public Kaggle dataset. The recommendations are specific to this project and are not endorsed by IIT Madras.

---

*Questions or feedback? Open an issue or reach out via GitHub.*
