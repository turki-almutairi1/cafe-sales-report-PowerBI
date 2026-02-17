# ☕ Cafe Sales Analytics (2023)

A comprehensive Business Intelligence project built in **Power BI** to analyze retail performance, product trends, and customer behavior for a cafe throughout the 2023 fiscal year.

## 📁 Dataset
The data used in this project is sourced from Kaggle:
* **Dataset Link:** [Cafe Sales Dataset (Clean)](http://kaggle.com/datasets/aramelheni/cafe-sales-dataset-clean)

## 📊 Dashboard Highlights

The report is structured into three distinct layers to serve both executive and operational needs:


### 1. Executive Overview
Provides a high-level summary of the business's health:
* **Total Revenue:** $83.29K.
* **Transaction Volume:** 9,741 total transactions analyzed.
* **Revenue Trend:** Highlights a significant performance spike in February, peaking over $10K.
* **Product Share:** Visualizes which items drive the most value, led by Sandwiches and Juice.

![Overview Page](images/overview.png)

### 2. Product Deep-Dive (Drill-Through)
A granular look at individual product performance (e.g., Salad, Coffee, Smoothies):
* **Category Metrics:** Detailed tracking of revenue contribution, such as Salad contributing 13.54% ($11,279) of total sales.
* **Day of Week Analysis:** Identifies peak sales days per product; for example, Monday is the leading day for Salad revenue ($1.9K).
* **Order Size Distribution:** Breaks down "Quantity per Transaction" to understand if customers buy in singles or bulk.

![Product Deep-Dive Page](images/product_deep_dive.png)

### 3. Date Deep-Dive
A specialized view for analyzing specific calendar days:
* **Daily Item Mix:** Breaks down the volume and revenue for specific dates (e.g., Friday, May 12, 2023, processed 47 transactions for $108).

![Month Deep-Dive Page](images/month_deep_dive.png)
## 🛠️ Technical Implementation

### Data Model
The analysis is based on a flat-file dataset featuring:
* **Transaction IDs** for volume tracking.
* **Quantity & Price Per Unit** to calculate total spend.
* **Timestamps** converted into Day Names and Months for trend analysis.

### Key DAX Measures
* **% of Total Revenue:** Uses `CALCULATE` and `ALL` to determine a product's impact on the total $83.29K.
* **Average Sold per Transaction:** Calculates the mean quantity per order to identify purchasing patterns.
* **Revenue by Day Name:** Categorizes and sorts dates to visualize weekly cycles.

## 💡 Key Business Insights
* **The Monday Peak:** Across multiple categories like Sandwiches and Salad, Monday consistently emerges as the highest revenue-generating day.
* **Inventory Planning:** Order size analysis shows that for items like Salad, nearly 26% of orders are for 3 units, suggesting group-buy behavior.
* **Revenue Concentration:** The top 3 items (Sandwich, Juice, Smoothie) account for nearly 48% of total cafe revenue.

---
*Developed with Power BI Desktop. Data reflects Jan 1, 2023 – Dec 31, 2023.*