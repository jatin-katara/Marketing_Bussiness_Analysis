# 📊 Marketing Analytics Portfolio Project

An end-to-end marketing analytics project that analyzes customer engagement, conversion rates, and customer satisfaction for an e-commerce brand (ShopEasy). The project covers the full data pipeline — from raw data cleaning in SQL Server, sentiment analysis in Python, DAX-based date modeling, to an interactive Power BI dashboard and a stakeholder-ready business presentation.

---

## 🧩 Business Problem

ShopEasy has been facing:
- **Reduced customer engagement** across site and marketing content
- **Decreased conversion rates** despite increased traffic
- **High marketing expenses** without proportional ROI
- **Unclear customer feedback signals** on product/service quality

The goal of this project is to uncover the drivers behind these trends and turn raw data into actionable business recommendations.

---

## 🎯 Key Performance Indicators (KPIs)

| KPI | Description |
|---|---|
| **Conversion Rate** | % of website visitors who complete a purchase |
| **Customer Engagement Rate** | Interaction level with marketing content (clicks, likes, comments) |
| **Average Order Value (AOV)** | Average spend per transaction |
| **Customer Feedback Score** | Average rating from customer reviews and surveys |

---

## 🛠️ Tools & Technologies

| Stage | Tool |
|---|---|
| Data Storage | SQL Server (`.bak` database backup) |
| Data Cleaning & Transformation | SQL (T-SQL) |
| Sentiment Analysis | Python (pandas, NLTK – VADER) |
| Data Modeling | Power BI (DAX) |
| Dashboarding & Visualization | Power BI (`.pbix`) |
| Business Reporting | PowerPoint |

---

## 🗂️ Project Structure

```
├── 1_-_Marketing_Analytics_Business_Case.pptx   # Business case & stakeholder presentation
├── 2_-_PortfolioProject_MarketingAnalytics.bak  # SQL Server database backup
├── 2_-_dim_customers.sql                        # Customer & geography data enrichment
├── 2_-_fact_customer_journey.sql                # Customer journey cleaning & deduplication
├── 3_-_customer_reviews_enrichment.py           # NLTK VADER sentiment analysis on reviews
├── 3_-_fact_customer_reviews_enrich.csv         # Enriched reviews with sentiment scores
├── 4_-_Calendar_DAX_Script.txt                  # DAX date/calendar table for Power BI
├── _4_-_Dashboard.pbix                           # Final interactive Power BI dashboard
└── README.md
```

---

## 🔍 Methodology

1. **Data Extraction & Cleaning (SQL)**
   - Joined `dim_customers` with `dim_geography` to enrich customer profiles with country/city data.
   - Identified and removed duplicate records in `fact_customer_journey` using `ROW_NUMBER()` window functions.
   - Handled missing `Duration` values by imputing the average duration per date.

2. **Sentiment Analysis (Python)**
   - Pulled `fact_customer_reviews` from SQL Server via `pyodbc`.
   - Applied NLTK's VADER model to generate a compound sentiment score per review.
   - Combined sentiment score with star rating to classify reviews into **Positive, Negative, Neutral, Mixed Positive, and Mixed Negative** categories.
   - Bucketed sentiment scores into defined ranges for easier trend analysis.

3. **Data Modeling (Power BI / DAX)**
   - Built a custom Calendar table (2023–2025) with Year, Quarter, Month, and Weekday attributes for time-intelligence analysis.

4. **Dashboarding (Power BI)**
   - Built an interactive dashboard tracking Conversion Rate, Views/Clicks/Likes, and Customer Ratings by month and product.

5. **Business Reporting (PowerPoint)**
   - Translated data findings into a stakeholder-facing presentation with KPIs, key findings, and a quarterly implementation roadmap.

---

## 📈 Key Findings

- Overall **conversion rate: 8.5%**, with a strong rebound to **10.2% in December**.
- **658K total social engagements** and **3M views** across marketing channels.
- **Customer rating stood at 3.7**, below the 4.0 target.
- **January (18.5%)** and **September** were the highest-converting months, driven by seasonal products like Ski Boots and Kayaks.
- **May (4.3%)** was the weakest month across all products.
- Content engagement (views) **declined from August onward**, while click-through rate remained healthy at **15.37%**.
- **275 positive reviews** vs. **82 negative reviews** — strong overall sentiment, but a clear opportunity to convert "mixed" reviews into positive ones.

---

## ✅ Recommendations

- **Conversion:** Run seasonal promotions for top-performing categories (Kayaks, Ski Boots, Baseball Gloves) in January and September; investigate root causes of the May slump.
- **Engagement:** Refresh content strategy with interactive video and user-generated content; strengthen CTA placement, especially Sep–Dec.
- **Customer Satisfaction:** Analyze recurring themes in negative/mixed reviews and launch a proactive follow-up program to lift the rating from 3.7 to 4.0+.

A full **Q1–Q4 implementation roadmap** is included in the presentation deck.
## 👤 Author

Feel free to connect if you have feedback or questions about this project.
