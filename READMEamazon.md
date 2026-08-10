# 📦 Amazon Sales Order Analysis (Python EDA)

An exploratory analysis of Amazon seller order data, focused on order fulfillment health — what share of orders actually ship vs. get cancelled or lost — and which categories/SKUs drive revenue.

---

## 🚀 Project Overview

Raw order exports came as multiple separate CSV files with inconsistent columns and mixed data types, making it impossible to answer basic questions (order status breakdown, top-selling SKUs) without first merging and cleaning everything into one usable table.

**Multiple Raw CSVs → Merge & Clean with Pandas → Order/Category Analysis → Visualizations**

---

## 🛠 Tools & Technologies

* **Python** – Pandas, NumPy
* **Visualization** – Matplotlib, Seaborn

---

## 🔄 Data Preparation

* Merged all CSV files in the source folder into a single DataFrame using `glob`
* Dropped irrelevant/redundant columns (`promotion-ids`, `ASIN`, `ship-service-level`, `SKU Code`, `Stock`, `Color`, unnamed index columns)
* Parsed and coerced the `Date` column, dropping rows with unparseable dates; derived `Month`/`Year` fields
* Coerced `Qty` and `Amount` to numeric, filling invalid entries with 0 rather than dropping rows outright

---

## 📈 Analysis Performed

* **Order Status Distribution** – Shipped, Pending, Cancelled, Returning/Rejected, Lost
* **Category Sales (Trailing 6 Months)** – revenue by category over the most recent 6-month window
* **Monthly Category Sales Trend** – how category revenue moved month-to-month within that window
* **Top 10 SKUs by Revenue**

---

## 💡 Key Insights

Order status breakdown across the dataset:

| Status | Count |
|---|---|
| Shipped | 107,589 |
| Cancelled | 18,332 |
| Returning/Rejected | 2,109 |
| Pending | 939 |
| Lost | 6 |

Cancelled orders made up a meaningful share of total order volume (~14%) — enough to be worth investigating as a fulfillment or listing-quality issue rather than background noise.

---

## 🔮 Future Improvements

* Build a classification model to predict cancellation/return risk at order time
* Break down cancellation rate by category/SKU to find where the problem concentrates

---

## 👤 Author

**Saad Jamil**
Aspiring Data Analyst | Python | Pandas | EDA
