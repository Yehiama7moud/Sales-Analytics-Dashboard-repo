# Sales Analytics Dashboard

An interactive **Power BI** executive dashboard for an e-commerce / retail business. It monitors the key business metrics, tracks performance over time, and supports decisions across sales, operations, customers, and product categories.

## Pages

| # | Page | What it shows |
|---|------|---------------|
| 1 | Welcome | Landing page with navigation menu |
| 2 | Executive Summary | Revenue, profit, margin %, AOV, order count vs. LY and target; country performance; KPIs over/under target; sales by region and category; revenue trend; sales map |
| 3 | KPI & Revenue | Strategic KPI table (actual vs. LY vs. target), revenue by sub-category, ordered vs. delivered amount |
| 4 | Geography & Promotions | Share of each country within its continent; active promotions per month (2011–2014) |
| 5 | Operations | Orders, delivered orders, avg. unit price, avg. lead time, orders vs. target, orders due |
| 6 | Products | Top 10 products, revenue by category/sub-category, sales by brand |
| 7 | Stores & Customers | Store performance table, top stores by revenue, customer segmentation, revenue map |

## Screenshots

![Welcome](screenshots/01-welcome.png)
![Executive Summary](screenshots/02-executive-summary.png)
![KPI & Revenue](screenshots/03-kpi-and-revenue.png)
![Geography & Promotions](screenshots/04-geography-and-promotions.png)
![Operations](screenshots/05-operations.png)
![Products](screenshots/06-products.png)
![Stores & Customers](screenshots/07-stores-and-customers.png)

## Repository structure

```
.
├── report/        # Power BI file (Sales_Analysis.pbix)
├── screenshots/   # Dashboard page previews
├── demo/          # Project walkthrough video
├── .gitattributes # Git LFS tracking for large files
└── README.md
```

## How to use

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Clone the repo with Git LFS installed:
   ```bash
   git lfs install
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
3. Open `report/Sales_Analysis.pbix` in Power BI Desktop.

## Tools

- Microsoft Power BI (DAX, Power Query, data modeling)

## Author

<your name> — [LinkedIn](https://linkedin.com/in/<your-handle>)
