# Business Insights - Executive Dashboard
## Retail Leadership Team | Sales Performance Analysis 2024-2025

---

## Calculated Fields Created in Tableau

The following calculated fields were created in the Tableau workbook:

1. Profit Margin: [Profit] / [Sales] — shows what percentage of each sale becomes profit
2. Cost: [Sales] - [Profit] — derives cost since it is not directly in the dataset
3. Average Order Value: SUM([Sales]) / COUNT([Order ID]) — average revenue per transaction
4. Return Rate: SUM([Return Flag]) / COUNT([Order ID]) — proportion of orders returned
5. Shipping Delay Bucket: IF [Delivery Days] <= 2 THEN "1-2 Days" ELSEIF [Delivery Days] <= 5 THEN "3-5 Days" ELSEIF [Delivery Days] <= 7 THEN "6-7 Days" ELSE "8+ Days" END — groups delivery times into meaningful ranges for performance analysis
6. Profit per Order: SUM([Profit]) / COUNT([Order ID]) — average profitability per transaction
7. Discount Impact Flag: IF [Discount] > 0.3 THEN "High Discount" ELSEIF [Discount] > 0.1 THEN "Medium Discount" ELSE "Low or No Discount" END

---

## Business Insight 1 - Sales Trend

Observation: Total sales across 2024 and 2025 reached approximately 217 million with consistent monthly performance averaging around 9 million per month. There is no strong seasonal spike visible across the two-year window.

Data Evidence: Monthly sales ranged from approximately 8 million to 10.8 million. The highest month recorded was August 2025 at 10.86 million. September 2025 showed a dip to 8 million before recovering in October.

Business Interpretation: Sales are stable but not growing strongly. The dip in September may indicate a seasonal slowdown or a gap in campaign activity.

Recommended Action: Investigate campaign activity in September. Consider targeted promotions or seasonal campaigns to lift the September trough. Monitor whether the Q4 recovery is sustained.

---

## Business Insight 2 - Regional Performance

Observation: South region leads all regions in both total sales and total profit, while West is the weakest performer.

Data Evidence:
- South: Sales 64.7M, Profit 10.0M
- North: Sales 54.6M, Profit 8.3M
- East: Sales 48.9M, Profit 7.6M
- West: Sales 48.9M, Profit 7.4M

Business Interpretation: South generates 29.8% of total revenue and 30% of total profit, making it the most productive region. West and East are nearly equal in volume but both trail significantly behind South and North.

Recommended Action: Understand what is driving South region performance — whether it is product mix, sales team effectiveness, or customer density — and replicate those conditions in West and East.

---

## Business Insight 3 - Category Profitability

Observation: Technology dominates sales and profit by a large margin. Furniture generates significant revenue but very low profit margin. Office Supplies is small in both volume and profit.

Data Evidence:
- Technology: Sales 153.9M, Profit 28.0M, Margin approximately 18.2%
- Furniture: Sales 51.6M, Profit 3.6M, Margin approximately 6.9%
- Office Supplies: Sales 11.5M, Profit 1.7M, Margin approximately 14.8%

Business Interpretation: Technology carries the business. Furniture has a profitability problem — it generates 23.8% of revenue but only 10.7% of profit. This suggests pricing or discount issues in Furniture.

Recommended Action: Review discount policies and cost structures in the Furniture category. Consider whether low-margin Furniture sub-categories like Tables and Chairs should be repriced or deprioritised.

---

## Business Insight 4 - Sub-Category Profitability

Observation: Copiers, Accessories, and Phones are the top three sub-categories by profit. Tables and Chairs are the weakest Furniture performers relative to their sales volume.

Data Evidence:
- Copiers: Sales 40.6M, Profit 7.3M
- Accessories: Sales 39.2M, Profit 7.2M
- Phones: Sales 38.4M, Profit 7.1M
- Tables: Sales 12.9M, Profit 0.73M — margin of only 5.7%
- Chairs: Sales 12.8M, Profit 1.06M — margin of only 8.2%

Business Interpretation: The Technology sub-categories generate healthy margins consistently. Tables in particular are selling in volume but barely generating profit, suggesting deep discounting or high cost of goods.

Recommended Action: Pull discount distribution data for Tables and Chairs. If high discounts are driving volume at the cost of margin, set a discount floor or review supplier costs.

---

## Business Insight 5 - Customer Segment Behavior

Observation: All three customer segments perform very similarly in both revenue and profit, which is unusual and worth investigating.

Data Evidence:
- Home Office: Sales 74.5M, Profit 11.6M
- Consumer: Sales 71.9M, Profit 11.0M
- Corporate: Sales 70.6M, Profit 10.7M

Business Interpretation: The near-equal distribution across segments suggests either the customer base is well-diversified or segment-level targeting is not yet creating differentiation. Home Office leads slightly which may reflect a post-2020 trend of home-based purchasing.

Recommended Action: Analyse average order value and purchase frequency by segment rather than just total revenue. Corporate clients may buy less frequently but at higher order values, which changes the acquisition cost equation.

---

## Business Insight 6 - Discount Impact on Profit

Observation: Profit drops significantly as discount increases. Orders with discounts above 30% produce negative average profit.

Data Evidence:
- Discount 0-10%: Average profit per order approximately 10,010
- Discount 10-20%: Average profit per order approximately 6,336
- Discount 20-30%: Average profit per order approximately 3,181
- Discount 30-40%: Average profit per order approximately -1,601

Business Interpretation: Every 10 percentage points of additional discount reduces average order profit by approximately 30-50%. Orders above 30% discount are loss-making on average. This is a significant profit leak.

Recommended Action: Implement a discount approval policy requiring manager sign-off for any discount above 25%. Review the mix of orders at the 30-35% discount band to understand which products or salespeople are driving these.

---

## Business Insight 7 - Shipping and Delivery Performance

Observation: Standard Class accounts for the majority of sales volume but has the highest average delivery time. Same Day has the fastest delivery but the lowest sales volume. First Class delivers quickly and handles meaningful revenue.

Data Evidence:
- Standard Class: Avg delivery 4.7 days, Sales 122.8M (56.6% of total)
- Second Class: Avg delivery 2.7 days, Sales 47.7M
- First Class: Avg delivery 1.8 days, Sales 31.9M
- Same Day: Avg delivery 0.4 days, Sales 14.6M

Business Interpretation: Most customers are choosing Standard Class likely because of price, but the 4.7-day average may be affecting satisfaction, particularly for time-sensitive orders. Customer rating data should be cross-referenced with ship mode.

Recommended Action: Analyse customer rating by ship mode. If Standard Class shows lower ratings, consider whether a small subsidy on Second Class for high-value orders would improve retention without significant cost impact.

---

## Business Insight 8 - Return Patterns

Observation: Furniture has a return rate of 7.7%, which is more than double the Technology return rate of 3.0%. Office Supplies returns at 3.7%.

Data Evidence:
- Furniture return rate: 7.7%
- Office Supplies return rate: 3.7%
- Technology return rate: 3.0%
- Overall return rate: 4.5% across 191 returned orders from 4,200 total

Business Interpretation: Furniture's high return rate combined with its already low profit margin makes it the highest-risk category. Returns in Furniture are likely eroding whatever thin margin remains after discounts.

Recommended Action: Investigate the reasons for Furniture returns — whether they are product quality issues, delivery damage, or expectation mismatch. Introduce pre-purchase product detail improvements such as dimensions and assembly requirements to reduce expectation-driven returns.
