# Dynamic_retail_dashboard_-Excel-
Dynamic Retail Dashboard in Excel
# Dynamic Retail Sales Dashboard

## Project Overview

This project focuses on analyzing a global retail dataset using Microsoft Excel. The objective was to transform raw transactional data into meaningful business insights through data modeling, KPI analysis, and interactive dashboarding.

The dashboard helps stakeholders monitor sales performance, profitability, product performance, customer behavior, and regional trends. By integrating multiple datasets and creating dynamic visualizations, the project demonstrates core Business Analyst skills such as data preparation, reporting, KPI tracking, and decision support.

The project was developed as part of my Business Analytics learning journey and showcases practical applications of Excel for business intelligence and performance analysis.

---

## Dataset Description

The project uses three interconnected datasets:

### Orders
Contains transactional sales data including:
- Order Details
- Customer Information
- Product Information
- Sales
- Profit
- Quantity
- Discount
- Shipping Cost
- Market and Region

**Total Records:** 51,290

### Returns
Contains information about returned orders.

**Total Records:** 1,173

### People
Contains regional manager information mapped to different business regions.

**Total Records:** 13

---

## Data Ingestion

The dataset was imported into Microsoft Excel using Power Query. The raw data files were loaded through the **Get Data → From File** feature, enabling efficient data extraction and preparation for analysis.

Power Query was used to:
- Import multiple datasets (Orders, Returns, and People)
- Establish data connections
- Prepare the data for transformation and analysis
- Ensure a structured and scalable data model

This approach streamlined the data preparation process and created a reliable foundation for dashboard development.

---

## Data Cleaning & Transformation

Data preparation was performed using Power Query to improve data quality and ensure consistency before analysis.

### Cleaning Steps Performed

- Promoted the first row as column headers
- Verified and corrected data types for all columns
- Removed duplicate records to maintain data accuracy
- Reviewed the dataset structure for consistency across tables
- Prepared the data for further analysis and dashboard development

### Tools Used

- Microsoft Excel
- Power Query

---

## Data Modeling

The project follows a relational data model using three interconnected tables:

| Table | Purpose |
|---------|---------|
| Orders | Stores transactional sales and customer data |
| Returns | Tracks returned orders |
| People | Contains regional manager information |

### Relationships Created

- Orders ↔ Returns using **Order ID**
- Orders ↔ People using **Region**

The data was loaded into Excel's Data Model to enable efficient calculations, KPI creation, and interactive dashboard reporting.

---

## Key Performance Indicators (KPIs)

The dashboard tracks the following business metrics:

### Total Sales
Measures the overall revenue generated from all orders.

### Total Profit
Tracks the net profit earned across all transactions.

### Total Orders
Represents the total number of customer orders processed.

### Total Quantity Sold
Measures the total units sold across all product categories.

### Profitability (%)
Evaluates profitability by comparing profit against sales revenue.

### Return Rate
Analyzes the percentage of orders returned by customers to assess operational and product performance.

---

## Dashboard Visualizations

The dashboard includes multiple interactive visualizations to support business decision-making.

### KPI Cards
- Total Sales
- Total Profit
- Total Quantity Sold
- Number of Orders
- Profitability (%)

### Performance Analysis
- Category-wise Profit Distribution
- Segment-wise Profit Contribution
- Country-wise Profit Analysis
- Sales vs Profit Correlation Analysis

### Product Analysis
- Top 5 Sub-Categories by Profit
- Bottom 5 Sub-Categories by Profit

### Interactive Filters
Users can dynamically filter the dashboard by:
- Order Year
- Segment
- Market
- Region
- Ship Mode
- Category
- Sub-Category
- Customer ID
- Product ID

---

## Business Insights

The dashboard enables stakeholders to:

- Identify the most profitable product categories and sub-categories.
- Analyze profit contribution across customer segments.
- Evaluate regional and country-level business performance.
- Monitor profitability trends and overall sales performance.
- Detect underperforming product categories requiring strategic attention.
- Understand the relationship between sales volume and profitability.
- Track key business KPIs through interactive filtering and reporting.

---

## Tools & Technologies Used

| Tool | Purpose |
|--------|---------|
| Microsoft Excel | Dashboard Development |
| Power Query | Data Extraction & Transformation |
| Power Pivot | Data Modeling |
| Pivot Tables | Data Aggregation |
| Pivot Charts | Data Visualization |
| Slicers & Timelines | Interactive Filtering |
| GitHub | Project Version Control & Portfolio Hosting |

---

## Key Learnings

Through this project, I gained hands-on experience in:

- Data Cleaning and Preparation using Power Query
- Relational Data Modeling in Excel
- KPI Design and Performance Tracking
- Business Dashboard Development
- Data Visualization Best Practices
- Interactive Reporting with Slicers and Timelines
- Converting Raw Data into Actionable Business Insights
- Business Performance Analysis and Decision Support

---

## Dashboard Preview

![Dynamic Retail Dashboard](dashboard.png)

---

## About Me

Hi, I'm **Arihant Baliyan**, an aspiring Business Analyst passionate about data analytics, business intelligence, and data-driven decision-making.

I enjoy transforming raw business data into meaningful insights through data cleaning, analysis, visualization, and dashboard development. This project demonstrates my ability to work with large datasets, build interactive dashboards, and communicate actionable business insights.

### Skills
- Microsoft Excel
- Power Query
- Power Pivot
- SQL
- Python
- Data Analysis
- Dashboard Development
- Business Intelligence

