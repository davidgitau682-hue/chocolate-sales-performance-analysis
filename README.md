# Chocolate Sales Performance Analysis (2023–2024)

A data analysis project exploring chocolate sales performance — revenue by
product and country, top salespeople, order status breakdown, and monthly
sales trends. Built in two tools to demonstrate both a coding and a BI
approach to the same business problem.

## Business Questions Answered
1. Which products generate the most revenue?
2. Which countries perform best?
3. Who are the top salespeople?
4. What is the order status breakdown?
5. How are monthly sales trending?

## Key Performance Indicators (KPIs)
- Total Revenue: 27.99M
- Average Order Value: 5.60K
- Number of Salespeople: 25
- Number of Countries: 6

## Project Structure
| File | Description |
|---|---|
| `Chocolate_Sales_Performance_Analysis_2023_2024.ipynb` | Full analysis notebook — charts, KPIs, and written business insights (Python/pandas) |
| `sample-chocolate-sales-data.xlsx` | Source data used by the notebook |
| `powerbi/Chocolate_Sales_Dashboard.pbix` | Interactive Power BI dashboard on the same dataset |
| `powerbi/dashboard_screenshot.png` | Preview image of the dashboard |

## Power BI Dashboard

![Chocolate Sales Dashboard](powerbi/dashboard_screenshot.png)

Interactive dashboard with filters by Country, Product, and Sales Person.
Includes KPI cards, revenue by country, order status distribution, monthly
sales trend, top salespeople, and top products by revenue.

## Tools Used
- Python — pandas, matplotlib
- Power BI — DAX measures, interactive filtering, dashboard design

## Key Findings
- The UK and USA lead in revenue, with a clear drop-off after the top 3 countries.
- A small set of products (Orange Choco, Drinking Cocoa, 99% Dark & Pure) drive the majority of revenue.
- The top 3 salespeople each bring in noticeably more than the rest of the team — worth studying what they do differently.
- 82.8% of orders are successfully delivered; cancellations sit around 8.7%, worth investigating further.
- Monthly sales fluctuate across 2023–2024, pointing to seasonal or campaign-driven patterns.

## How to Run
**Notebook:**
```bash
pip install pandas matplotlib openpyxl
jupyter notebook Chocolate_Sales_Performance_Analysis_2023_2024.ipynb
```

**Power BI:**
Open `powerbi/Chocolate_Sales_Dashboard.pbix` in Power BI Desktop (free download from powerbi.microsoft.com).

---
*A separate Excel-based project (property portfolio analysis) is maintained in its own repository.*
