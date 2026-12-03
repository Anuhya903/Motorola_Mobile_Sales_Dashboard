# Mobile Sales Analytics Dashboard – Power BI

![Dashboard](screenshots/dashboard_overview.png)

## Project Overview

**What I Achieved**

Designed and developed a fully interactive Power BI sales analytics dashboard for multi-brand mobile phone sales across 19 Indian cities.

**Measurable Impact**  
- Analysed 3,835 transactions generating **₹769 Million** in total sales  
- Covered **19,150 units** sold between Oct 2021 – Oct 2024  
- Delivered a single-pane-of-glass view that reduced manual reporting effort and enabled faster decision-making for sales, marketing and inventory teams  

**How I Achieved It**  
- Imported and cleaned a single transactional dataset (3,835 rows)
- Created calculated columns and DAX measures (Total Sales, Average Unit Price, etc.)
- Designed an interactive dashboard with KPI cards, interactive map, slicers, trend charts, and performance matrices  
- Applied best-practice visualisation principles for clear business storytelling  

## Business Context
This project was developed to demonstrate how raw mobile sales transaction data can be transformed into an interactive analytical dashboard.  
The objective was to create a single view that allows stakeholders to:

- Monitor overall sales performance
- Identify top-performing brands, models, and cities
- Understand customer payment preferences
- Track customer satisfaction levels
- Spot seasonal and daily trends

Instead of relying on static Excel reports, the dashboard enables self-service exploration and faster decision-making.

## Solution
An end-to-end Power BI dashboard built on 3,835 sales transactions covering 19 Indian cities (2021–2024). The dashboard answers the key business questions listed above through interactive visuals, slicers, and KPI cards.
  
## Key Metrics
- Total Sales: ₹769 Million
- Transactions: 3,835
- Units Sold: 19,150
- Average Unit Price: ≈ ₹40,167

## Features
- KPI cards for instant health check
- Interactive map of sales by city
- Brand, Model, Payment Method, City & Month slicers
- Sales trends, quantity by month, payment mix, customer ratings
- Brand performance matrix

## Key Insights Generated
### 1. Brand Performance
- Identified clear revenue leaders among five major brands.
- Apple generated the highest revenue at **₹161.6 Crore** (followed closely by Samsung ₹160.0 Cr and OnePlus ₹153.7 Cr). All five brands performed within a narrow band, showing a healthy, diversified portfolio.
- Created a matrix table and ranked brands by Total Sales, Units Sold and Transaction count using DAX measures.

### 2. Top Selling Models
- Pinpointed the highest revenue-generating handsets.  
- iPhone SE (₹59.6 Cr), OnePlus Nord (₹57.9 Cr) and Galaxy Note 20 (₹56.0 Cr) emerged as the clear top-3 models.  
- Built a clustered column chart limited to the top performers for executive focus, supported by full model ranking in the data model.

### 3. Geographic Concentration
- Revealed heavy concentration of sales in a few cities.  
- Delhi alone contributed approximately **₹204 Crore** — significantly higher than any other city. Mumbai ranked second. Many Tier-2 cities remained under-indexed.  
- Used an interactive map visual + city-level aggregation to surface geographic patterns that tables alone would hide.

### 4. Payment Method Mix
- Analysed customer payment behaviour.  
- UPI led with ~26.4% of transactions, followed by Debit Card (~24.7%), Credit Card (~24.7%) and Cash (~24.2%). Digital payments already dominate, but cash still holds a meaningful share.  
- Created a donut chart showing percentage contribution of each payment method and cross-filtered it with other visuals.

### 5. Customer Satisfaction
- Measured overall customer rating health.  
- 38.8% of customers gave a 5-star rating. However, ~22% still rated 1 or 2 stars — indicating room for improvement in experience or product quality.  
- Built a horizontal bar chart of rating distribution and calculated average rating by brand.

### 6. Seasonality & Trends
- Uncovered monthly and daily sales patterns.  
- Quantity sold showed clear peaks in certain months (March, July). Daily sales also varied meaningfully across the week.  
- Used a line chart for monthly quantity and an area chart for daily sales to make trends immediately visible.


## Business Recommendations (Actionable)

1. **Protect & Grow Premium Share**  
   Apple delivers the highest revenue. Focus on exclusive offers, trade-in programmes and accessories to protect ASP and increase basket size.

2. **Geographic Expansion**  
   Delhi and Mumbai dominate. Launch targeted campaigns and improve distribution in high-potential Tier-2 cities (Lucknow, Indore, Coimbatore, Patna, etc.) to reduce concentration risk.

3. **Accelerate Digital Payments**  
   UPI is already the largest channel. Introduce small incentives (cashback / EMI offers) to further shift remaining cash transactions to digital methods — improving working capital and reducing cash-handling costs.

4. **Inventory Optimisation**  
   Prioritise deep stock of the top 5–7 models (especially iPhone SE, OnePlus Nord, Galaxy Note 20). Apply ABC analysis for the long tail to avoid stockouts and dead inventory.

5. **Customer Experience Improvement**  
   Investigate the 22% low ratings (1–2 stars). Link low ratings to specific models, cities and payment channels. Implement closed-loop feedback and after-sales process improvements.

6. **Seasonal Planning**  
   Align marketing campaigns, inventory builds and staffing with historical peak months to maximise conversion during high-demand periods.

## Dashboard Components & Design Rationale

| Component | Visual Type | Purpose |
|-----------|-------------|---------|
| Top KPI Cards | Card visuals | Instant health check (Sales, Transactions, Quantity, ASP) |
| Slicers | Dropdown + List | Interactive filtering by Model, Payment, Brand, City & Month |
| Map | Filled / Bubble map | Geographic performance at a glance |
| Monthly Quantity | Line chart | Trend and seasonality |
| Sales by Model | Clustered column | Easy comparison of top models |
| Payment Method | Donut chart | Part-to-whole composition |
| Customer Ratings | Horizontal bar | Ordinal rating distribution |
| Sales by Day | Area chart | Magnitude of daily performance |
| Brand Matrix | Table | Precise ranking and multi-metric comparison |

## Tech Stack
- Power BI Desktop
- Excel (source data)
- DAX for measures

## How to Use
1. Open `Mobile_Sales_Dashboard.pbix` in Power BI Desktop
2. Use the slicers to filter the entire report
3. Hover on visuals for tooltips and cross-filtering

## Author
Vemu Lakshmi Anuhya
