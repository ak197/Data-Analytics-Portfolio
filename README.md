# Bookstore Sales Analytics | SQL + Python + Power BI

**Analyzed 1,500+ bookstore transactions to find revenue drivers and inventory risks**

Completed: May 28, 2026 | Last Updated: July 31, 2026  
Tools: `SQL - SQLite` | `Python - Built-in, Matplotlib` | `Power BI` | `DAX`  
Domain: Publishing & Retail Analytics | *As a former Author, I analyzed what drives book sales*

### Business Problem
Identify revenue drivers and inventory optimization opportunities. 
Goal: Find which Category, City, and Book caused the most revenue change and detect MoM sales drops using `LAG()` logic.

### Key Insights & Results
1. **Top Revenue Driver**: Self-Help genre drives 37% of total revenue
2. **#1 Book**: Atomic Habits with ~3.1K revenue
3. **Anomaly Detected**: Using SQL `LAG()` window function, flagged Atomic Habits with a 65.35% MoM sales drop from Feb to Mar 2024
4. **Trend**: Overall revenue peaked in Jan 2024, dropped 25% by April, slight recovery in June

### Key Visualizations

![Monthly Revenue Trend](monthly_trend.png)
*Line chart: Monthly revenue trend showing peak in Jan and 65% drop in Q1*

![Top 10 Books by Revenue](top10_books.png)
*Bar chart: Top 10 books by revenue - Atomic Habits leads*

![Revenue by Genre - Power BI Dashboard](Bookstore_Dashboard_May2026.png)
*Power BI: Self-Help 4.4K, Fantasy 2.2K, Finance 2.1K. MoM drop: 4.96%*

### Business Impact & Recommendations
Based on findings, I recommend:
1. **Inventory Focus**: Stock more Self-Help, Fantasy, and Finance titles - top 3 genres = 58% revenue
2. **Q1 Campaign**: Run promotions during Feb-Mar to prevent the 65% drop period
3. **Target Top Book**: Create bundles/marketing around Atomic Habits to stabilize sales

### My Approach - 2 Versions

#### Version 1: SQL + Power BI | May 2026
1. **SQL ETL**: 7 queries using JOINs, aggregations, window functions, and date functions
2. **Power BI**: Interactive dashboard with DAX measures for revenue tracking and MoM % change
3. **Key Files**: `SQL_All_Queries_28May.sql`, `Bookstore_Dashboard_May2026.pbix`

#### Version 2: Pure Python ETL | Apr 2026 - No Pandas, No SQL
Why this version? Built to understand JOIN and ETL logic at the fundamental level using `split(',')` and dicts.
- Loaded 3 CSVs: `sales.csv`, `customers.csv`, `books.csv`
- Used Python dictionaries for JOINs
- Manual aggregation logic to find top genres and books
- Generated 2 visualizations using Matplotlib

### Technical Skills Demonstrated
- **SQL**: JOINs, GROUP BY, CTEs, Window Functions `LAG()`, Date functions, Case statements
- **DAX**: Calculated Measures, MoM calculations, KPIs
- **Python**: ETL from scratch, data cleaning, Matplotlib for visualization
- **Power BI**: Data modeling, Interactive dashboard, Card visuals, Bar/Donut/Line charts

### Project Files
| File | Description |
| --- | --- |
| `SQL_All_Queries_28May.sql` | All 7 SQL queries including LAG analysis |
| `sales_drops_report.csv` | Output: Books with >20% sales drop |
| `bookstore_*.py` | Python scripts for ETL and analysis |
| `matplotlib_analysis.ipynb` | Jupyter notebook with 2 charts |
| `monthly_trend.png` | Line chart: Monthly revenue trend |
| `top10_books.png` | Bar chart: Top 10 books by revenue |
| `Bookstore_Dashboard_May2026.pbix` | Interactive Power BI Dashboard |
| `Ankita_Kundu_DataAnalyst.pdf` | Resume |

### Learnings
This was my first portfolio project. I started with basic SQL and joins, and progressed to advanced window functions and DAX. 
Building both SQL and Python versions helped me understand data transformation at every level.

### Next Steps
**Portfolio Complete**: 
1. Bookstore Sales Analytics 
2. HR Employee Attrition Analysis 
3. Food Delivery Delay Analysis

**Coming up**: Project 4 - E-commerce ML Project with K-Means + Linear Regression
