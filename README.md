# Olist Brazilian E-Commerce Analytics

Interactive sales analytics dashboard built with Tableau using the [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle.

🔗 **Live Dashboard:** [View on Tableau Public](https://public.tableau.com/views/olist-ecommerce-analytics/SellerProductAnalytics?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

---

## 📊 Dashboards

| Dashboard | Description |
|---|---|
| **Executive Overview** | High-level KPIs — revenue trend, top categories, customer segments |
| **Customer Analytics** | Geographic distribution, revenue YTD, revenue per customer |
| **Seller & Product Analytics** | Orders per seller by state, top 10 product categories |

---

## 🗂️ Data Model (Star Schema)

```
                         ┌─────────────────────┐
                         │  olist_orders        │  ← Fact Table
                         │  (order_id, dates,   │
                         │   customer_id,       │
                         │   order_status)      │
                         └──────────┬──────────┘
                                    │
     ┌──────────────┬───────────────┼───────────────┬──────────────┐
     │              │               │               │              │
┌────▼─────────┐ ┌──▼────────────┐ ┌▼────────────┐ ┌▼───────────┐ ┌▼──────────────┐
│olist_        │ │olist_order_   │ │olist_order_ │ │olist_order_│ │olist_order_   │
│customers     │ │items          │ │payments     │ │reviews     │ │(bridge table) │
│(customer_id, │ │(bridge table) │ │(payment_    │ │(review_    │ └───────────────┘
│ city, state) │ │               │ │ type/value) │ │ score)     │
└──────────────┘ └──────┬────────┘ └─────────────┘ └────────────┘
                        │
               ┌────────┴────────┐
               │                 │
     ┌─────────▼──────┐  ┌───────▼──────────┐
     │ olist_products │  │ olist_sellers    │
     │ (product_id,   │  │ (seller_id,      │
     │  category)     │  │  city, state)    │
     └────────────────┘  └──────────────────┘
```

---

## 🧠 Technical Highlights

### Calculated Fields
```
Order Year          = YEAR([Order Purchase Timestamp])
Order Month Name    = DATENAME('month', [Order Purchase Timestamp])
Delivery Days       = DATEDIFF('day', [Order Purchase Timestamp], [Order Delivered Customer Date])
Total Revenue       = SUM([price]) + SUM([freight_value])
Avg Order Value     = (SUM([price]) + SUM([freight_value])) / COUNTD([order_id])
Avg Review Score    = AVG([Review Score])
```

### LOD Expressions (Level of Detail)
```
Revenue per Customer  = { FIXED [customer_unique_id] : SUM([price]) }
Orders per Seller     = { FIXED [seller_id] : COUNTD([order_id]) }
Customer Segment      = IF { FIXED [customer_unique_id] : SUM([price]) } >= 500
                        THEN "High Value"
                        ELSEIF ... >= 200 THEN "Mid Value"
                        ELSE "Low Value" END
```

### Table Calculations
- **Running Total** — cumulative revenue by month (YTD)
- **Percent Difference** — year-over-year revenue growth

---

## 📁 Dataset Files

| File | Description | Rows |
|---|---|---|
| `olist_orders_dataset.csv` | Main fact table | ~100K |
| `olist_order_items_dataset.csv` | Bridge table (orders ↔ products/sellers) | ~112K |
| `olist_customers_dataset.csv` | Customer dimension | ~99K |
| `olist_products_dataset.csv` | Product dimension | ~33K |
| `olist_sellers_dataset.csv` | Seller dimension | ~3K |
| `olist_order_payments_dataset.csv` | Payment dimension | ~104K |
| `olist_order_reviews_dataset.csv` | Review dimension | ~100K |

> Dataset source: [Kaggle — Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

---

## 💡 Key Insights

- **São Paulo** accounts for ~40% of all customers — dominant market
- **Beleza & Saúde** (Beauty & Health) is the #1 revenue category
- Revenue grew ~**20% from 2017 to 2018**
- **Maranhão** sellers handle disproportionately more orders per seller (outlier worth investigating)
- Most customers fall in the **"Low Value"** segment (<R$200 lifetime spend)

---

## 🛠️ Tools & Skills

- **Tableau Desktop / Tableau Public**
- Star Schema / Dimensional Modeling
- LOD Expressions
- Calculated Fields & Date Intelligence
- Table Calculations
- Geographic Visualization
- Interactive Dashboard Filters (Action Filters)

---

## 👤 Author

**William Veleda**
- LinkedIn: [linkedin.com/in/williamveleda](https://linkedin.com/in/williamveleda)
- Tableau Public: [Olist E-Commerce Analytics](https://public.tableau.com/views/olist-ecommerce-analytics/SellerProductAnalytics?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
