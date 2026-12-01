# E-Commerce Sales Analytics Pipeline

A Python-based data analytics project that generates, cleans, analyzes, and visualizes 10,000 synthetic e-commerce order records. The pipeline spans from data generation through insightful reporting and an interactive web dashboard.

## Pipeline Overview

**Data Generation** (`generate_10k_data.py`): Creates a synthetic e-commerce dataset of 10,000 orders with fields including customer information, product details, pricing, timestamps, and satisfaction metrics.

**Data Cleaning** (`scripts/data_cleaning.py`): Uses a `DataCleaner` class to handle missing values, remove duplicates, fix data types, remove IQR-based outliers, and engineer derived features (customer segments, shipping speed, revenue metrics).

**Data Analysis** (`scripts/analysis_functions.py`): Uses a `SalesAnalyzer` class to compute basic statistics, category performance, monthly trends, customer segments, top products, location performance, payment method analysis, daily patterns, discount impact, and a 30-day revenue forecast via moving average.

**Visualization** (`scripts/visualization.py`): Uses a `SalesVisualizer` class to generate 11 high-resolution charts (PNG) including revenue trends, category distribution, top products, monthly sales, customer segments, location revenue, payment methods, satisfaction distribution, discount impact, daily patterns, and a correlation heatmap.

**Interactive Dashboard** (`web_dashboard/index.html`): A standalone HTML dashboard with filtered views and additional insights, built with Chart.js, Font Awesome, and Google Fonts.

## Tech Stack

- Python 3.x
- Pandas – data manipulation and analysis
- NumPy – numerical computing
- Matplotlib – static visualizations
- Seaborn – statistical graphics
- Chart.js – interactive web dashboard charts
- HTML / CSS / JS – dashboard interface

## How to Run

```bash
# 1. Clone or navigate to the project
cd retail-sales-analytics

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the full pipeline
python run_all.py
```

### Pipeline Execution Order

1. **Data Generation** – creates `data/ecommerce_sales.csv` if it does not exist
2. **Data Cleaning** – outputs `data/cleaned_sales_data.csv`
3. **Data Analysis** – generates `reports/sales_report.txt` with key metrics and recommendations
4. **Visualization Creation** – produces 11 charts in `visualizations/charts/`
5. **Project Completion** – outputs summary and next steps

### Individual Scripts

```bash
python data/generate_10k_data.py     # Generate synthetic data
python scripts/data_cleaning.py      # Clean and preprocess data
python scripts/analysis_functions.py # Run analysis and save report
python scripts/visualization.py      # Create all charts
```

### Web Dashboard

Open `web_dashboard/index.html` in any modern browser for an interactive exploration of the sales data.

## Sample Outputs

| Chart | Description |
| :---: | ----------- |
| ![](visualizations/charts/revenue_trend.png) | Daily revenue trend with 7-day and 30-day moving averages |
| ![](visualizations/charts/category_distribution.png) | Revenue by product category (horizontal bar chart) |
| ![](visualizations/charts/correlation_heatmap.png) | Correlation matrix of numeric variables |

**Key Metrics (from generated report):**
- **Total Orders:** 8,923
- **Total Revenue:** $3,180,955.57
- **Average Order Value:** $356.49
- **Total Customers:** 5,618
- **Total Products:** 50
- **Average Satisfaction:** 3.69/5.0
- **Average Discount:** 8.56%
- **Total Profit:** $954,286.67 (30% margin)

**Top 5 Products by Revenue:**
1. Floor Mat – $158,247.52
2. Modern Sofa – $155,868.47
3. Coffee Table – $148,553.06
4. Laptop Pro – $142,887.52
5. Curtain Set – $138,443.07

**Revenue Forecast (next 30 days):** $1,999,232.35

## Recommendations

1. Focus on the Electronics category – the highest revenue contributor
2. Target the Middle Age (35–49) and Young Adult (25–34) segments – the top revenue-driving groups
3. Run targeted Sunday promotions to lift the lowest-performing day of the week
4. Consider a 15% discount strategy for optimal revenue balance
5. Improve customer satisfaction in lower-rated products (current average: 3.69/5.0)