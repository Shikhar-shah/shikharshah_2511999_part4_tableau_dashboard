# Part 4: Tableau Executive Dashboard and Data Storytelling

## Business Problem Summary

The retail leadership team needs an executive dashboard to monitor sales performance, profitability, customer segments, category performance, shipping performance, discount impact, and return patterns across 2024 and 2025. The dashboard must support business decision-making by identifying opportunities and risks, not simply display charts.

---

## Dataset Description

| Property | Value |
|---|---|
| File | data/dashboard_sales_data.xlsx |
| Total Records | 4,200 orders |
| Columns | 20 |
| Date Range | January 2024 to December 2025 |

### Columns in Dataset

| Column | Type | Description |
|---|---|---|
| order_id | Text | Unique order identifier |
| order_date | Date | Date order was placed |
| ship_date | Date | Date order was shipped |
| customer_id | Text | Unique customer identifier |
| customer_segment | Text | Home Office, Corporate, Consumer |
| region | Text | North, South, East, West |
| state | Text | Indian state |
| city | Text | City of delivery |
| category | Text | Furniture, Technology, Office Supplies |
| sub_category | Text | 13 sub-categories |
| product_name | Text | Product name |
| ship_mode | Text | Same Day, First Class, Second Class, Standard Class |
| sales | Number | Order revenue |
| quantity | Number | Units ordered |
| discount | Number | Discount as decimal (0 to 0.35) |
| profit | Number | Order profit |
| return_flag | Binary | 1 if returned, 0 if not |
| delivery_days | Number | Days from order to delivery |
| customer_rating | Number | Rating from 1 to 5 |
| campaign_channel | Text | Organic, Social, Referral, Paid, Email |

---

## Tableau Workbook Description

File: tableau/executive_dashboard.twbx

The workbook contains the following sheets and one executive dashboard:

| Sheet | Chart Type | Purpose |
|---|---|---|
| Sales Trend | Line chart | Monthly sales and profit over 24 months |
| Regional Performance | Bar chart | Sales and profit by region |
| Category Profitability | Bar chart with colour | Sub-category profit and margin |
| Customer Segment | Grouped bar chart | Sales, profit, AOV by segment |
| Shipping Performance | Bar chart | Delivery days and sales by ship mode |
| Discount vs Profit | Scatter plot | Relationship between discount and profit |
| Return Analysis | Highlight table | Return rate by category and segment |

---

## Calculated Fields Created

| Field Name | Formula | Purpose |
|---|---|---|
| Profit Margin | [Profit] / [Sales] | Efficiency of each sale |
| Cost | [Sales] - [Profit] | Derived cost per order |
| Average Order Value | SUM([Sales]) / COUNT([Order ID]) | Revenue per transaction |
| Return Rate | SUM([Return Flag]) / COUNT([Order ID]) | Proportion of orders returned |
| Shipping Delay Bucket | IF [Delivery Days] <= 2 THEN "1-2 Days" ELSEIF [Delivery Days] <= 5 THEN "3-5 Days" ELSEIF [Delivery Days] <= 7 THEN "6-7 Days" ELSE "8+ Days" END | Groups delivery into ranges |
| Profit per Order | SUM([Profit]) / COUNT([Order ID]) | Average profit per transaction |
| Discount Impact Flag | IF [Discount] > 0.3 THEN "High Discount" ELSEIF [Discount] > 0.1 THEN "Medium Discount" ELSE "Low or No Discount" END | Categorises discount level |

---

## Dashboard Components

The executive dashboard includes:

- Dashboard title: Retail Executive Dashboard - Sales Performance 2024-2025
- 7 chart views embedded in the dashboard
- 3 KPI cards showing Total Sales, Total Profit, and Overall Profit Margin
- Filters for Region, Category, Customer Segment, Date Range, and Ship Mode
- Filter actions so clicking a region in the bar chart filters all other charts

---

## Filters and Interactions

| Filter | Type | Effect |
|---|---|---|
| Region | Dropdown multi-select | Filters all views on dashboard |
| Category | Dropdown multi-select | Filters all views on dashboard |
| Customer Segment | Dropdown multi-select | Filters all views on dashboard |
| Date Range | Relative date slider | Filters all views to selected period |
| Ship Mode | Dropdown multi-select | Filters shipping and trend views |

Action: Clicking any bar in the Regional Performance chart acts as a filter and updates all other charts on the dashboard to show data for that region only.

---

## Key Business Insights

1. Technology drives 70.9% of revenue and 84.2% of profit. The business is heavily concentrated in one category.
2. South region leads with 64.7M in sales. West is weakest at 48.9M.
3. Furniture margin is only 6.9% despite being the second-largest category by revenue.
4. Tables sub-category has a 5.7% profit margin, the lowest of all sub-categories.
5. Discounts above 30% produce negative average profit of -1,601 per order.
6. Furniture return rate is 7.7%, more than double Technology at 3.0%.
7. Standard Class handles 56.6% of sales but averages 4.7 delivery days.
8. All three customer segments contribute nearly equally to revenue, showing healthy diversification.

---

## Dashboard Story Summary

The business is profitable overall at 15.3% margin but the profit is concentrated in Technology. Furniture is a strategic liability with low margins, high returns, and likely excessive discounting. South region is significantly outperforming other regions and the factors driving that performance should be identified and replicated. The most actionable intervention is a discount policy reform for Furniture that caps discounts at 25% without senior approval.

See outputs/dashboard_story.md for the full narrative.

---

## Assumptions and Limitations

- Cost is derived as Sales minus Profit. It reflects net cost rather than true cost of goods sold.
- Campaign channel has missing values for some orders. Channel-level analysis is directional only.
- Return flag is binary with no return reason, making it impossible to distinguish quality returns from expectation returns.
- The dataset covers 2024-2025 only. Longer history would improve trend and seasonality analysis.
- Customer lifetime value cannot be calculated as purchase history is not aggregated per customer.

---

## Screenshots Included

| File | Shows |
|---|---|
| screenshots/full_dashboard.png | Complete executive dashboard with all charts, KPIs, and filters |
| screenshots/sales_trend_view.png | Monthly sales and profit line chart for 2024-2025 |
| screenshots/regional_performance_view.png | Sales and profit by region bar chart |
| screenshots/category_profitability_view.png | Sub-category profitability with margin colour encoding |
| screenshots/filter_interaction_view.png | Dashboard with South region filter applied showing filtered state |
