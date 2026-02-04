# Real Estate Sales Analysis: Customer Behavior & Revenue Trends (2004–2010)
## 📌 Project Overview
This project analyzes real estate transaction data across multiple buildings and international markets. By merging property inventory with customer demographics, the analysis identifies key drivers of sales, regional performance, and high-value customer segments.

The core objective was to transform "messy" real-world data into a structured format suitable for a Star Schema to drive business intelligence.

### 📊 Business Insights & Key Visualizations
1. Revenue Trends & Market Peak
Analysis reveals that 2007 represented the historical revenue peak, followed by a sharp decline in 2009, aligning with the global financial crisis.

	![Line](/images/total_revenue_per_year_in_M_line_chart.png)

2. The "Power Buyer" Demographic
Customers aged 36–42 are the most active buyers. This segment represents the highest density of purchases, suggesting a primary target for future marketing campaigns.

	![Histogram](/images/age_distribution_histogram.png)

3. Regional Dominance (Pareto Analysis)
The USA dominates sales volume. By applying a Pareto analysis to US states, we identified the "Vital Few" regions that drive 80% of the total domestic revenue.

	![pareto](/images/US_segmentation_by_state_pareto_diagram.png)

4. Building Performance & Financing:
Building 2 is the top performer in terms of volume. However, correlation analysis shows that Building 2 also has the highest percentage of mortgage-backed purchases, indicating higher sensitivity to interest rate changes.

	![Stacked area](/images/total_sales_per_year_per_building_stacked_area_chart.png)

### 🛠 Technical Workflow & Features
<details> <summary><b>Data Cleaning (Python & Pandas)</b></summary>

Regex Sanitization: Efficiently cleaned currency strings (e.g., $1,200.00) into float types using a single-pass regex pattern r'[\$,]'.

Error Mitigation: Handled Excel #NUM! errors and Unicode artifacts (like \ufeffcustomerid) to ensure data integrity.

Normalization: Standardized categorical entries (source, purpose, status) using string stripping and case normalization.

</details>

<details> <summary><b>Feature Engineering & Logic</b></summary>

Calculated Age: Developed a vectorized age calculation by determining the delta between date_sale and birth_date.

Data Binning: Used pd.cut to create 10-bin intervals for both Age and Price, allowing for granular frequency distribution analysis.

Boolean Transformation: Converted 'Mortgage' and 'Status' strings into binary integers (1/0) for faster statistical aggregation and correlation mapping.

</details>

<details> <summary><b>Relational Mapping & Schema</b></summary>

Join Strategy: Performed a Left Join between the Properties (Fact) and Customers (Dimension) tables. This was critical to maintaining visibility on unsold inventory (where CustomerID is Null).

Correlation Heatmaps: Leveraged Seaborn to visualize the weak negative correlation between property price and buyer age.

</details>

### 🐍 Tools & Libraries
- Python (Pandas, NumPy): Data manipulation and cleansing.

- Matplotlib & Seaborn: Statistical data visualization.

How to Use
Clone the repository.
- Ensure customers.csv and properties.csv are in the project folder.

- Open real_estate.ipynb in Jupyter Notebook or VS Code to view the full pipeline.