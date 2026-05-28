# 🛒 E-Commerce Sales & Customer Analytics

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=python&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

End-to-end sales analytics project on a real UK e-commerce dataset — covering revenue trends, customer segmentation, product performance, repeat purchase behaviour, and a 3-month revenue forecast.

---

## 📊 Key Stats

| Metric | Value |
|---|---|
| 💰 Total Revenue | £8,911,407.90 |
| 👥 Unique Customers | 4,338 |
| 🧾 Total Transactions | 18,532 |
| 🌍 Top Market | United Kingdom |
| 🏆 Best Selling Product | PAPER CRAFT, LITTLE BIRDIE |
| 🔁 Repeat Customer Rate | 65.6% |

---

## 📈 Visualisations

### Monthly Revenue Trend
![Monthly Revenue](monthly_revenue.png)

Revenue shows strong seasonality with a significant spike towards Q4 — typical of retail e-commerce driven by holiday season demand.

---

### Customer Segmentation — RFM Analysis
![Customer Segments](customer_segments.png)

Customers segmented into 4 groups using Recency, Frequency, and Monetary (RFM) scoring:
- **Champions** — bought recently, buy often, spend the most
- **Loyal Customers** — regular buyers with strong monetary value
- **At Risk** — used to buy frequently but haven't recently
- **Lost** — low recency, frequency, and spend

With a **65.6% repeat customer rate**, retention is a major revenue driver for this business.

---

### Repeat vs One-time Customers
![Repeat Customers](repeat_customers.png)

Nearly two-thirds of customers return for more than one purchase — a strong signal of product-market fit and customer satisfaction.

---

### Top 10 Products by Revenue
![Top Products](top_products.png)

PAPER CRAFT, LITTLE BIRDIE leads revenue generation. The top 10 products are predominantly gift and novelty items — consistent with a UK seasonal retail business.

---

### Top 10 Countries by Revenue
![Top Countries](top_countries.png)

The United Kingdom dominates revenue by a significant margin. Netherlands, EIRE (Ireland), and Germany are the next strongest international markets — useful for targeted expansion strategy.

---

### Revenue Forecast — Next 3 Months
![Revenue Forecast](revenue_forecast.png)

Using a 3-month rolling average with ±15% confidence range. The forecast accounts for the upward seasonal trend observed in Q4 and projects continued growth into the next quarter.

---

## 🗂️ Project Structure

```
Ecommerce-Analytics/
│
├── Ecommerce_Analysis.ipynb    # Full analysis notebook
├── monthly_revenue.png         # Revenue trend chart
├── customer_segments.png       # RFM segmentation pie chart
├── repeat_customers.png        # Repeat vs one-time customers
├── top_products.png            # Top 10 products by revenue
├── top_countries.png           # Top 10 countries by revenue
└── revenue_forecast.png        # 3-month revenue forecast
> 📁 **Dataset:** Download `data.csv` from [Kaggle](https://www.kaggle.com/datasets/carrie1/ecommerce-data) and place it in the project root before running the notebook.

---

## ▶️ How to Run

1. Clone the repo:
```bash
git clone https://github.com/Harshiniradha/Ecommerce-Analytics.git
```

2. Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/carrie1/ecommerce-data) and place `data.csv` in the project folder

4. Open the notebook:
```bash
jupyter notebook Ecommerce_Analysis.ipynb
```

---

## 🔍 Analysis Breakdown

**Revenue Analysis**
- Monthly revenue trends across all periods
- Seasonal patterns and peak sales identification
- Day-of-week revenue distribution

**Customer Analytics**
- RFM scoring (Recency, Frequency, Monetary)
- 4-tier customer segmentation
- Repeat vs one-time customer breakdown

**Product & Regional Performance**
- Top 10 products by revenue and quantity
- Top 10 countries by total sales
- Regional revenue concentration analysis

**Forecasting**
- 3-month revenue forecast using rolling average
- Confidence interval projection
- Trend and seasonality decomposition

---

## 💡 Business Insights

- **Retention focus pays off** — 65.6% repeat rate means loyalty programmes would have outsized impact
- **Chase international markets** — Netherlands and Germany show strong potential beyond the UK
- **Seasonal inventory planning** — Q4 spike requires advance stock preparation
- **At Risk segment is recoverable** — targeted win-back campaigns for this RFM group could meaningfully lift revenue

---

## 📬 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/harshini-r-b9558a336)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Harshiniradha)
