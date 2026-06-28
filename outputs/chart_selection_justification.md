# Chart Selection Justification
## Executive Dashboard - Retail Sales Performance

---

## Chart 1: Sales Trend Over Time (Line Chart)

Question answered: How are total sales and profit changing month by month across 2024 and 2025?

Why this chart type: A line chart is the standard and most readable format for time series data. It shows direction, rate of change, and inflection points clearly. Leadership can immediately see peaks, troughs, and trends without any cognitive effort.

Fields used: Order Date on the X axis aggregated to Month, Sales and Profit as dual-axis lines, with Profit in a different colour to distinguish the two measures.

Design principle applied: Dual axis is used carefully here — both axes start at zero and the scales are labelled clearly to avoid misrepresenting the gap between sales and profit. Labels are shown at key data points only to avoid clutter.

Mistake avoided: A bar chart was considered but rejected because it is harder to read trend direction across 24 months. A stacked bar would have made profit comparison even harder to read.

---

## Chart 2: Regional Performance (Bar Chart)

Question answered: Which region generates the most sales and profit, and how do the regions compare?

Why this chart type: A horizontal bar chart is ideal for comparing a small number of named categories. With four regions, bars allow direct length comparison. A map was also considered but India's state-level data makes region-level mapping less precise without custom shape files.

Fields used: Region on the Y axis, Sales and Profit as side-by-side bars, sorted by Sales descending. Colour distinguishes Sales from Profit bars.

Design principle applied: Sorted from highest to lowest so the ranking is immediately apparent. Labels show the exact values to remove the need for users to read the axis carefully.

Mistake avoided: A pie chart was rejected because it cannot show two measures simultaneously and makes proportional comparison inaccurate for values that are close to each other.

---

## Chart 3: Category and Sub-Category Profitability (Bar Chart with Colour Encoding)

Question answered: Which categories and sub-categories are driving profit and which are draining it?

Why this chart type: A bar chart sorted by profit with colour encoding for profit margin communicates both the absolute profit figure and the efficiency of each sub-category simultaneously. This is more informative than a treemap for an executive audience because exact values are readable.

Fields used: Sub-Category on the Y axis, Profit on the X axis, Profit Margin as the colour field using a diverging colour scale from red through white to green. Category is used as a row grouper to maintain visual hierarchy.

Design principle applied: Diverging colour scale makes loss-making or low-margin items immediately visible in red without requiring the viewer to read numbers. Green indicates healthy margin and red indicates a problem.

Mistake avoided: A treemap was considered but rejected because it obscures exact values and makes comparison of similar-sized boxes difficult. The bar chart with colour is more precise and more readable for an executive presentation.

---

## Chart 4: Customer Segment Comparison (Grouped Bar Chart)

Question answered: How do the three customer segments compare on sales, profit, and average order value?

Why this chart type: A grouped bar chart allows direct comparison of multiple measures across three segments side by side. With only three segments, this layout is uncluttered and easy to read.

Fields used: Customer Segment on the X axis, Sales and Profit as grouped bars, Average Order Value shown as a reference line across each segment group.

Design principle applied: Consistent colour assignment across all sheets — the same colour is used for each segment throughout the entire dashboard so the viewer builds familiarity and does not have to re-learn the colour coding on each view.

Mistake avoided: A stacked bar chart was rejected because it makes it harder to compare profit across segments when the sales base is similar in size. Side-by-side bars make the comparison more direct.

---

## Chart 5: Discount vs Profit (Scatter Plot)

Question answered: What is the relationship between discount level and order profit?

Why this chart type: A scatter plot is the only chart type that directly shows the relationship between two continuous variables across all individual data points. The negative correlation between discount and profit is immediately visible as a downward slope.

Fields used: Discount on the X axis, Profit on the Y axis, each mark representing one order. Category is used as the colour dimension to show whether the discount-profit relationship varies by category.

Design principle applied: A reference line at Profit = 0 is added to clearly show which orders are loss-making. This makes the impact of high discounts actionable for a business audience.

Mistake avoided: A bar chart of average profit by discount band was considered but it would hide the spread of individual order values and make it less clear that loss-making orders exist at specific discount levels. The scatter plot shows both the trend and the outliers.

---

## Chart 6: Shipping Performance (Bar Chart with Reference Line)

Question answered: How do different shipping modes compare on delivery time and sales volume?

Why this chart type: A bar chart showing average delivery days by ship mode with a secondary label for sales volume answers both questions in one view. The bars represent delivery time and the label on each bar shows the associated revenue.

Fields used: Ship Mode on the Y axis, Average Delivery Days on the X axis, Sales as a label on each bar.

Design principle applied: Sorted from fastest to slowest delivery so the performance hierarchy is immediately readable. Colour is consistent with the ship mode colour used elsewhere in the dashboard.

Mistake avoided: A line chart was rejected because ship mode is a categorical dimension, not a continuous one. Connecting categorical bars with a line implies a trend that does not exist.

---

## Chart 7: Return Analysis (Highlight Table)

Question answered: Which category and segment combination has the highest return rate?

Why this chart type: A highlight table (also called a heat map) is the most efficient way to show a two-dimensional matrix of a single measure. With three categories and three segments, this creates a 3x3 grid that leadership can scan in seconds.

Fields used: Category on one axis, Customer Segment on the other axis, Return Rate as the colour-encoded measure using a light-to-dark red scale where darker red indicates higher return risk.

Design principle applied: A sequential red scale is used rather than diverging because there is no natural zero-return baseline to diverge from. Darker cells require action. The exact percentage is shown as a label inside each cell.

Mistake avoided: A bar chart for each category-segment combination would have required six separate bars and would be harder to read as a grid. The highlight table communicates the same information more compactly and more clearly.
