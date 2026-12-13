# Credit Card Spend Analysis (India)

An exploratory analysis of about 26,000 credit card transactions across Indian cities, written as a Jupyter notebook with pandas, matplotlib and seaborn. It answers simple business questions: which cities, card types and expense categories bring in the most spend, and how spending changes over time.

## Contents

| File | Description |
|---|---|
| `Credit_Card_Spend_Analysis.ipynb` | The analysis notebook |
| `Credit card transactions - India - Simple.csv` | The dataset the notebook reads (add this file next to the notebook) |
| `credit_card_stakeholder_report.html` | A non-technical summary of the findings, built from the notebook's charts |

## Dataset

26,052 rows. Dates run from late September 2013 to mid-May 2015.

| Column | Meaning |
|---|---|
| `City` | City of the transaction (the notebook trims the country suffix, so `Delhi, India` becomes `Delhi`) |
| `Date` | Transaction date, text such as `29-Oct-14`, converted to a date |
| `Card Type` | Silver, Signature, Platinum or Gold |
| `Exp Type` | Food, Fuel, Bills, Entertainment, Grocery or Travel |
| `Gender` | `F` or `M`, relabelled Female and Male |
| `Amount` | Transaction amount (assumed to be in rupees) |

There are no missing values in any column.

## Setup

Requires Python 3.9 or newer.

```bash
pip install pandas matplotlib seaborn calplot jupyter
jupyter notebook Credit_Card_Spend_Analysis.ipynb
```

Place the CSV in the same folder as the notebook, then run the cells from top to bottom.

## What the notebook does

1. **Clean:** trims city names, parses dates, relabels gender, and checks for missing values.
2. **Cities:** ranks the top 10 and bottom 10 cities by total spend.
3. **Card types:** compares total spend per card, and the strongest city and card pairings.
4. **Gender:** compares each group's share of total spend.
5. **Expense types:** counts transactions per category and compares amounts.
6. **Time:** plots monthly spend, monthly card usage and a daily calendar heatmap.
7. **Outliers:** flags unusual amounts using the IQR rule and plots amount distributions.

## Key findings

- Four cities (Greater Mumbai, Bengaluru, Ahmedabad, Delhi) account for about 56% of total spend. Total spend in the data is about ₹407 crore.
- Card types are close: Silver leads, and all four tiers are within about 8% of each other.
- Women account for about 54% of total spend.
- Food, Fuel, Bills, Entertainment and Grocery each make up 18–21% of transactions. Travel is about 3%.
- Bills is the only category with very large payments (up to nearly ₹10 lakh, against about ₹3 lakh in the others). The 229 outliers (under 1% of rows) come from it.

## Known issues

- **Monthly chart is misleading.** It groups by month name, so months sort alphabetically and the same month from different years is merged. June to September appear in only one year of data, which makes them look like a drop. Group by `Month_Year` instead.
- **Expense share by spend is not computed.** The expense pie chart counts transactions. Use `groupby('Exp Type')['Amount'].sum()` to see share of spend.
- **Dates are parsed more than once.** The later `pd.to_datetime(..., errors='coerce')` is redundant and could silently hide bad dates.
- **Seaborn warning is hidden.** The first bar plot uses `palette` without `hue`, and the warning is silenced.
- **No conclusions section** in the notebook itself.

## Notes

- Amounts are assumed to be in Indian rupees. Confirm against the data source.
- 1 crore = 10 million; 1 lakh = 100,000.
