Project Overview
This project delivers a complete, production-style data analytics pipeline on a 3,900-record retail customer dataset. It covers every stage of the analytics workflow — from raw data ingestion and cleaning, through SQL-based business intelligence, to an interactive Power BI dashboard — simulating real-world work done by data analysts in retail and e-commerce environments.
Submitted as part of internship at Besant Technologies, Bengaluru | Academic Year 2025–26
Institution: AMC Engineering College, VTU

🎯 Business Questions Answered
#Business Question1Which gender drives more total revenue?2Do discount users still spend above average?3What are the top 5 products by customer review rating?4How does shipping type affect average purchase amount?5Do subscribed customers spend more than non-subscribed?6Which products have the highest discount application rates?7How are customers distributed across New / Returning / Loyal segments?8What are the top 3 products per category by purchase volume?9Do repeat buyers correlate with subscription status?10Which age groups contribute the most revenue?

📂 Project Structure
customer-shopping-behavior-analysis/
│
├── data/
│   └── customer_shopping_data.csv        # Raw dataset (3,900 records, 18 attributes)
│
├── python/
│   └── eda_analysis.ipynb                # Data cleaning + Exploratory Data Analysis
│
├── sql/
│   └── business_queries.sql              # 10 structured business intelligence queries
│
├── powerbi/
│   └── customer_behavior_dashboard.pbix  # Interactive Power BI dashboard
│
├── report/
│   └── Internship_Report_Pratik_Halder.pdf
│
└── README.md

🗂️ Dataset
AttributeDescriptionCustomer IDUnique identifierAgeCustomer age (18–70)GenderMale / FemaleItem PurchasedProduct nameCategoryClothing / Footwear / Accessories / OuterwearPurchase Amount (USD)Transaction value ($20–$100)LocationUS stateSeasonSummer / Fall / Winter / SpringReview Rating1–5 starsSubscription StatusYes / NoShipping TypeFree / Standard / Express / Next Day Air / 2-Day / Store PickupDiscount AppliedYes / NoPromo Code UsedYes / NoPrevious PurchasesCount of past transactionsPayment MethodCredit Card / Debit Card / PayPal / Cash / VenmoFrequency of PurchasesPurchase frequency label
Records: 3,900  |  Attributes: 18  |  Missing values in critical columns: 0

🐍 Phase 1 — Python EDA
Tools: Python 3.8+, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook
Steps Performed

Data loading via pandas.read_csv()
Initial inspection — .info(), .describe(), .shape
Missing value detection — df.isnull().sum() → 37 nulls in Review Rating only
Duplicate removal — df.drop_duplicates()
Data type standardisation — numeric and categorical columns
EDA visualisations:

Age distribution histogram
Purchase amount distribution (histogram + box plot)
Category-wise purchase bar chart
Gender-based revenue comparison
Seasonal purchase volume analysis
Subscription status vs previous purchases
Payment method distribution
Shipping type preference breakdown



Key Findings

Mean purchase amount: $59.76 (range $20–$100, uniform distribution)
Gender split: ~68% male customers, proportionally higher revenue
Top category: Clothing > Accessories > Footwear > Outerwear
Peak seasons: Summer and Fall show highest purchase volumes
Subscription insight: Subscribed customers have significantly higher previous purchase counts, indicating strong loyalty-subscription correlation
Shipping preference: Free Shipping is the most chosen option


🗄️ Phase 2 — SQL Analysis
Tools: PostgreSQL 13+, pgAdmin 4, SQLAlchemy (Python → PostgreSQL data load)
Data Load
pythonfrom sqlalchemy import create_engine
engine = create_engine("postgresql://user:password@localhost/shopping_db")
df.to_sql("customer", engine, if_exists="replace", index=False)
Query Highlights
Customer Segmentation (CTE + CASE)
sqlWITH purchase_counts AS (
    SELECT customer_id, previous_purchases
    FROM customer
)
SELECT
    CASE
        WHEN previous_purchases = 1 THEN 'New'
        WHEN previous_purchases BETWEEN 2 AND 10 THEN 'Returning'
        ELSE 'Loyal'
    END AS customer_segment,
    COUNT(*) AS customer_count,
    ROUND(AVG(purchase_amount), 2) AS avg_spend
FROM purchase_counts
GROUP BY customer_segment;
Top Products per Category (Window Function)
sqlSELECT category, item_purchased, total_purchases
FROM (
    SELECT
        category,
        item_purchased,
        COUNT(*) AS total_purchases,
        ROW_NUMBER() OVER (PARTITION BY category ORDER BY COUNT(*) DESC) AS rank
    FROM customer
    GROUP BY category, item_purchased
) ranked
WHERE rank <= 3;
SQL Results Summary
QueryKey FindingRevenue by GenderMale: ~68% of total revenueDiscount EffectivenessHigh-value buyers use discounts too — discounts convert, not just attractTop Products by RatingConsistent high-satisfaction SKUs identified for featured placementSubscription ImpactSubscribed customers spend more per transaction AND more frequentlyCustomer SegmentsLoyal customers (>10 purchases) drive disproportionate revenue shareTop Products per CategoryClothing: Blouses/Jeans · Footwear: Sandals/Boots · Accessories: Jewelry/Handbags

📊 Phase 3 — Power BI Dashboard
Tools: Power BI Desktop (latest), DAX, PostgreSQL native connector
Dashboard Pages
PageContentOverviewKPI cards — Total Customers (3.9K), Avg Purchase ($59.76), Avg Rating (3.75)Customer SegmentsPie chart (New/Returning/Loyal split), avg spend by segment bar chartProduct PerformanceTop-rated products, top 3 per category matrix, gender × category stacked barRevenue & DemographicsAge group revenue column chart, seasonal trend line, state-level revenue heat map
Interactive Slicers: Season · Gender · Category · Subscription Status
DAX Measures Used
daxTotal Revenue = SUM(customer[purchase_amount])
Avg Purchase = AVERAGE(customer[purchase_amount])
Subscribed Revenue % = 
    DIVIDE(
        CALCULATE([Total Revenue], customer[subscription_status] = "Yes"),
        [Total Revenue]
    )

📈 Key Business Insights

Subscribed customers spend more per transaction AND buy more frequently — subscription conversion is a top-priority retention lever
Ages 26–45 are the highest-revenue demographic — ideal for targeted digital marketing
Summer and Fall are peak seasons — inventory and promotions should align
Free Shipping is the dominant shipping choice — free shipping promotions directly influence purchase decisions
Loyal customers (>10 previous purchases) drive revenue disproportionate to their count — invest in loyalty programs
Discounts attract high-value buyers — not just price-sensitive customers


🛠️ Setup & Reproduction
Prerequisites
Python 3.8+
PostgreSQL 13+
Power BI Desktop (latest)
Jupyter Notebook (Anaconda recommended)
Installation
bash# Clone the repository
git clone https://github.com/pratikhalder/customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis

# Install Python dependencies
pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2 jupyter
Running the Project
bash# Step 1 — EDA
jupyter notebook python/eda_analysis.ipynb

# Step 2 — Load data to PostgreSQL (run inside notebook or separately)
# Update connection string in notebook with your DB credentials

# Step 3 — Run SQL queries
# Open sql/business_queries.sql in pgAdmin 4 or DBeaver

# Step 4 — Open dashboard
# Open powerbi/customer_behavior_dashboard.pbix in Power BI Desktop
# Update data source credentials to your PostgreSQL instance

💻 Hardware & Software Requirements
ComponentSpecificationProcessorIntel Core i5 / AMD Ryzen 5, 2.0 GHz+RAM8 GB minimum, 16 GB recommendedOSWindows 10/11 64-bit (Power BI Desktop requirement)Storage10 GB freePython3.8+ (Anaconda distribution recommended)DatabasePostgreSQL 13+BI ToolPower BI Desktop (free from Microsoft)

👤 Author
Pratik Halder
B.E. Computer Science & Engineering — AMC Engineering College, VTU (2022–2026)
📧 pratik.eduec@gmail.com
🔗 LinkedIn
Internship Guide (External): Mr. Ramesh S, Senior Manager, Besant Technologies
Internship Guide (Internal): Dr. Ramesh Shahabadkar, Professor & Chief Coordinator (I&E), Dept. of CSE, AMCEC
