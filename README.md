# Integrated Retail Analytics for Store Optimization and Demand Forecasting

## 📖 Project Overview
This project applies **machine learning** and **data analysis** techniques to optimize retail store performance, forecast demand, detect anomalies, and generate insights for segmentation and marketing strategies.  
The dataset is based on Walmart’s sales data, which includes store information, weekly sales, markdown events, and external economic indicators.

---

## 🎯 Objectives
- Detect anomalies in sales trends and clean the dataset for analysis.  
- Perform customer/store segmentation based on sales patterns and store features.  
- Conduct time-series analysis for sales forecasting (short-term and long-term).  
- Study the impact of external factors (CPI, fuel prices, unemployment) on sales.  
- Evaluate the effect of markdowns and holiday events on weekly sales.  
- Provide actionable recommendations for **store optimization, marketing, and inventory management**.  

---

## 📂 Dataset Description
The project uses **three datasets**:
1. **Sales Data** – Weekly sales by store and department, including holiday indicators.  
2. **Features Data** – Store-level factors (CPI, fuel prices, unemployment, markdowns).  
3. **Stores Data** – Metadata about store type and size.  

**Date Range:** `2010-02-05` to `2012-10-26`  
**Granularity:** Weekly sales  

---

## ⚙️ Project Components
1. **Data Preprocessing & Feature Engineering**
   - Handling missing values, holiday flags, and markdown features  
   - Adding temporal features (year, month, week)  

2. **Anomaly Detection**
   - Identifying unusual sales spikes/drops  
   - Understanding seasonal/holiday effects  

3. **Exploratory Data Analysis (EDA)**
   - Sales trends over time  
   - Store type and department-level insights  
   - Holiday vs non-holiday comparisons  
   - External factors vs sales relationships  
   - Seasonality analysis  

4. **Customer/Store Segmentation**
   - Clustering stores by sales behavior and attributes  

5. **Market Basket Analysis**
   - Identifying cross-department product associations  

6. **Demand Forecasting**
   - Time-series models for weekly sales forecasting  
   - Incorporating CPI, fuel price, and unemployment as regressors  

7. **Personalization & Strategy**
   - Markdown effect evaluation  
   - Marketing & inventory strategy formulation  

---

## 📊 Key Insights (from EDA)
- Sales peak around **holidays** (Nov–Dec) with significant spikes.  
- **Type A stores** generate the highest sales volume.  
- A few departments account for the **majority of sales**.  
- Unemployment negatively impacts sales; CPI has a mild positive correlation.  
- Markdowns slightly boost sales but effectiveness varies.  
- Strong **seasonal patterns** exist in sales behavior.  

---

## 🚀 Technologies Used
- **Languages:** Python  
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Statsmodels, XGBoost, LightGBM, MLxtend  
- **Tools:** Jupyter Notebook  

---

## 📦 Installation & Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/retail-analytics.git
   cd retail-analytics
