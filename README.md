# Madhav E-commerce Sales Dashboard

A Power BI dashboard tracking sales, profit, quantity, customers and payment modes.

![Dashboard](images/dashboard.png)

## Data model
The report uses fields from two tables: `Orders` (order date, customer, state) and `Details` (amount, profit, quantity, category, payment mode, AOV).

## Visuals
- KPI cards: Amount, Profit, Quantity, AOV
- Amount by State and by Customer
- Quantity by Category and by Payment Mode
- Profit by Month and by Sub-Category
- Slicers: Quarter and State

## Snapshot (State = Delhi)
| Metric | Value |
|---|---|
| Amount | 23K |
| Profit | 1,958 |
| Quantity | 290 |

- Clothing makes up 68% of quantity sold.
- COD is the leading payment mode by quantity (48%).
- Bookcases is the most profitable sub-category shown.
- February shows the highest profit of the months shown; December shows a loss.
- Madhav is the top customer shown by amount.

## Repository structure
```
├── dashboard/Madhav_dashboard.pbix  # Power BI report
├── dashboard/Madhav_dashboard.pdf   # Dashboard export
├── images/dashboard.png             # Preview image
└── README.md
```

## Tools
Power BI Desktop

## How to view
Open `dashboard/Madhav_dashboard.pbix` in Power BI Desktop, or view the PDF export.
