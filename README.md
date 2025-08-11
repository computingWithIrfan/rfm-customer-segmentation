# RFM Customer Segmentation Analysis  

## 📌 Project Overview  
This project performs **RFM (Recency, Frequency, Monetary)** analysis to segment customers based on their purchasing behavior.  
It was created as the **first task** of my 2-week internship at **Elevvo** and also marks my **first experience** working with RFM analysis.  

Through this project, I learned:  
- What **Recency**, **Frequency**, and **Monetary** mean in customer analytics.  
- How to calculate these metrics from raw retail transaction data.  
- How to use them for **customer segmentation**.  

---

## 📊 What is RFM Analysis?  
**RFM** stands for:  
- **Recency (R)** → How recently a customer made a purchase.  
- **Frequency (F)** → How often a customer makes purchases.  
- **Monetary (M)** → How much money a customer spends.  

These metrics help businesses identify and prioritize customers for targeted marketing, retention, and engagement strategies.  

---

## 🔧 Features of this Project  
- **Data Cleaning** → Handled missing values, converted data types.  
- **Metric Calculation** → Computed R, F, and M for each customer.  
- **Scoring** → Assigned scores (1–5) for R, F, and M using quantiles.  
- **Segmentation** → Classified customers into:  
  - Top Customer  
  - Loyal Customer  
  - Potential Loyalist  
  - At Risk  
  - Lost Customer  
  - Refunded Customer  
- **Visualizations** →  
  - Bar chart of customer segments.  
  - Pie chart showing segment distribution.  
  - Heatmap of average monetary value by R & F scores.  

---

## 📂 Dataset  
- **Source:** `online_retail_II.csv` (Retail transaction dataset)  
- **Size:** 1,067,371 rows × 8 columns  
- **Fields:** Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country  

---

## 🖥️ Technologies Used  
- **Python**  
- **Pandas** (data processing)  
- **Matplotlib & Seaborn** (visualization)  
- **Jupyter Notebook**  

---

## 📷 Results & Insights  
- **Top Customers** have high recency, high frequency, and high spend — VIP customers.  
- **Loyal Customers** purchase often and recently, but may not spend as much as top customers.  
- **Potential Loyalists** show promising activity and can be nurtured into loyal customers.  
- **At Risk** customers used to buy often but haven’t purchased recently.  
- **Lost Customers** are inactive with low purchase frequency.  
- **Refunded Customers** have negative monetary value due to returns/refunds.  

---

## 📊 Visual Outputs  
- **Bar Chart** – Count of customers in each segment.  
- **Pie Chart** – Percentage distribution of customer segments.  
- **Heatmap** – Average monetary value by R & F scores.  

---

## 🚀 How to Run  
1. Clone the repository:  
   ```bash
   git clone https://github.com/computingWithIrfan/rfm-customer-segmentation.git
   cd rfm-customer-segmentation
