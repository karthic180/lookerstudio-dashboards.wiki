---

# **Looker Studio Dashboards**
<p>
  <img src="https://img.shields.io/badge/Tool-Looker%20Studio-4285F4?style=flat-square&logo=googleanalytics&logoColor=white" />
  <img src="https://img.shields.io/badge/Data%20Warehouse-BigQuery-0F9D58?style=flat-square&logo=googlecloud&logoColor=white" />
  <img src="https://img.shields.io/badge/Focus-Interactive%20Dashboards-F4B400?style=flat-square" />
</p>


This section showcases **Looker Studio dashboards powered by BigQuery SQL models**, including business questions, insights, created measures, dataset links, and dashboard links.

---

#  **Orders Report — BigQuery + Looker Studio**
![Domain](https://img.shields.io/badge/Domain-Restaurant_Analytics-brown?style=flat-square)
![Tool](https://img.shields.io/badge/Looker_Studio-Reporting-4285F4?style=flat-square)
![Warehouse](https://img.shields.io/badge/BigQuery-SQL_Models-0F9D58?style=flat-square)
>

 **Dashboard Link:**  
[View in Looker Studio](https://lookerstudio.google.com/reporting/4a56b0e3-1907-4ca7-b145-97e62cbb5789/page/p_qdeft8ekzd)

 **Dataset:**  
[Restaurant Sales Data on Kaggle](https://www.kaggle.com/datasets/rohitgrewal/restaurant-sales-data)

---

## **Business Questions Answered**
- Which restaurants generate the highest revenue  
- How do sales vary across states and cities  
- What menu items drive the most revenue  
- How do order quantities and pricing impact total sales  
- What are the strongest geographic hotspots for demand  

---

## **Key Insights**
- Revenue is concentrated among a small group of high‑performing restaurants  
- Texas and California show the strongest demand hotspots  
- Entrée‑level analysis reveals clear high‑value menu items  
- Order values vary widely, indicating diverse customer segments  
- Monthly trends highlight seasonal demand patterns  

---

## **Created Measures**
```
Total Revenue = SUM(total_price)
Average Order Value = SUM(total_price) / COUNT(order_id)
Total Quantity Sold = SUM(quantity)
Revenue per Restaurant = SUM(total_price)
Revenue per State = SUM(total_price)
```

---

## **BigQuery View**
```sql
CREATE OR REPLACE VIEW restaurant_analytics.v_orders AS
SELECT
  order_id,
  order_date,
  restaurant_name,
  state,
  menu_item,
  quantity,
  price,
  quantity * price AS total_price
FROM restaurant_analytics.orders;
```

---

#  **Lego Sales Dashboard**
![Domain](https://img.shields.io/badge/Domain-Consumer_Products-E91E63?style=flat-square)
![Tool](https://img.shields.io/badge/Looker_Studio-Reporting-4285F4?style=flat-square)
![Warehouse](https://img.shields.io/badge/BigQuery-SQL_Models-0F9D58?style=flat-square)


 **Dashboard Link:**  
[View in Looker Studio](https://lookerstudio.google.com/reporting/72e2a5d2-8dfe-49be-8af6-7b34a97b2c15)

**Dataset:**  
[Lego Sets & Themes on Kaggle](https://www.kaggle.com/datasets/jkraak/lego-sets-and-themes-database)

---

## **Business Questions Answered**
- Which LEGO themes are most popular over time  
- How has set complexity evolved  
- What price categories dominate the market  
- Which themes produce the most sets  
- How do releases vary across decades  

---

## **Key Insights**
- Strong growth in LEGO set releases over time  
- Clear identification of top‑performing themes  
- Increasing set complexity reflects evolving consumer demand  
- Premium sets show higher engagement in recent years  
- Theme‑level segmentation reveals long‑term popularity cycles  

---

## **Created Measures**
```
Avg Pieces per Set = AVG(pieces)
Avg Minifigs per Set = AVG(minifigs)
Total Sets Released = COUNT(set_id)
Premium Set Ratio = COUNTIF(price_category = "Premium") / COUNT(set_id)
```

---

## **BigQuery View**
```sql
CREATE OR REPLACE VIEW lego_analytics.v_lego_sales AS
SELECT
  set_id,
  theme,
  year,
  pieces,
  minifigs,
  price,
  CASE
    WHEN price < 50 THEN 'Budget'
    WHEN price BETWEEN 50 AND 150 THEN 'Midrange'
    ELSE 'Premium'
  END AS price_category
FROM lego_analytics.lego_sets;
```

---

#  **Walmart Sales Dashboard**
![Domain](https://img.shields.io/badge/Domain-Retail-1976D2?style=flat-square)
![Tool](https://img.shields.io/badge/Looker_Studio-Reporting-4285F4?style=flat-square)
![Warehouse](https://img.shields.io/badge/BigQuery-SQL_Models-0F9D58?style=flat-square)

 **Dashboard Link:**  
[View in Looker Studio](https://lookerstudio.google.com/reporting/1e7c3468-5b4d-45e6-9a52-ca4d4dd99357)

 **Dataset:**  
[Walmart Sales Dataset on Kaggle](https://www.kaggle.com/datasets/yasserh/walmart-dataset)

---

## **Business Questions Answered**
- Which stores generate the highest weekly sales  
- How do customer counts influence revenue  
- Which departments perform best  
- What seasonal patterns exist  
- How does store performance vary geographically  

---

## **Key Insights**
- Certain stores consistently outperform others  
- Customer volume strongly correlates with weekly sales  
- Department‑level analysis reveals clear top performers  
- Seasonal spikes occur around holidays  
- Some stores achieve higher sales efficiency per customer  

---

## **Created Measures**
```
Total Weekly Sales = SUM(weekly_sales)
Total Customers = SUM(customers)
Avg Sale per Customer = SUM(weekly_sales) / SUM(customers)
Weekly Sales YoY Growth = (SUM(weekly_sales) - LAG(SUM(weekly_sales))) / LAG(SUM(weekly_sales))
```

---

## **BigQuery View**
```sql
CREATE OR REPLACE VIEW walmart_analytics.v_sales AS
SELECT
  store_id,
  date,
  department,
  weekly_sales,
  customers,
  weekly_sales / customers AS avg_sale_per_customer
FROM walmart_analytics.sales;
```

---

#  **Telco Customer Churn Dashboard**
![Domain](https://img.shields.io/badge/Domain-Telecom-9C27B0?style=flat-square)
![Tool](https://img.shields.io/badge/Looker_Studio-Reporting-4285F4?style=flat-square)
![Warehouse](https://img.shields.io/badge/BigQuery-SQL_Models-0F9D58?style=flat-square)


 **Dashboard Link:**  
[View in Looker Studio](https://lookerstudio.google.com/reporting/91948544-0cf8-45cd-b611-700cea9301fe)

 **Dataset:**  
[Telco Customer Churn Dataset on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

---

## **Business Questions Answered**
- Which customer segments have the highest churn risk  
- How do contract types influence churn  
- What demographic factors correlate with churn  
- How do monthly charges and tenure impact churn  
- Which services drive retention  

---

## **Key Insights**
- Month‑to‑month contracts show the highest churn  
- Fibre internet customers churn more frequently  
- Higher monthly charges correlate with churn  
- Long‑tenure customers show strong retention  
- Senior citizens and single customers churn more  

---

## **Created Measures**
```
Churn Rate = SUM(churn_flag) / COUNT(customerID)
Avg Monthly Charges = AVG(monthlyCharges)
Avg Tenure = AVG(tenure)
Churn by Contract Type = SUM(churn_flag)
```

---

## **BigQuery View**
```sql
CREATE OR REPLACE VIEW telco_analytics.v_customer_churn AS
SELECT
  customerID,
  gender,
  seniorCitizen,
  partner,
  dependents,
  tenure,
  phoneService,
  multipleLines,
  internetService,
  contract,
  monthlyCharges,
  totalCharges,
  CASE
    WHEN churn = 'Yes' THEN 1
    ELSE 0
  END AS churn_flag
FROM telco_analytics.customers;
```

---

#  **Pizza Sales Dashboard — BigQuery + Looker Studio**
![Domain](https://img.shields.io/badge/Domain-Food_&_Beverage-FF7043?style=flat-square)
![Tool](https://img.shields.io/badge/Looker_Studio-Reporting-4285F4?style=flat-square)
![Warehouse](https://img.shields.io/badge/BigQuery-SQL_Models-0F9D58?style=flat-square)

 **Dashboard Link:**  
[View in Looker Studio](https://lookerstudio.google.com/reporting/091d19b3-4f7a-458b-8fd3-c2dc5ee18819)

 **Dataset:**  
[Pizza Sales Dataset on Kaggle](https://www.kaggle.com/search?q=Pizza+Sales+in%3Adatasets)

---

## **Business Questions Answered**
- Which pizza categories and sizes generate the most revenue  
- What are the busiest hours for orders  
- Which pizzas are most frequently ordered  
- How do order patterns vary by time of day  
- Which chains (mapped via category) perform best  

---

## **Key Insights**
- Classic pizzas dominate both order volume and revenue  
- Peak ordering hours occur between 6 PM and 9 PM  
- Large pizzas generate the highest revenue  
- Chicken and Veggie pizzas show strong niche demand  
- Category‑to‑chain mapping reveals clear brand performance differences  

---

## **Created Measures**
```
Total Revenue = SUM(total_price)
Total Pizzas Sold = SUM(quantity)
Avg Order Value = SUM(total_price) / COUNT(order_id)
Orders by Hour = COUNT(order_id)
Revenue by Pizza Category = SUM(total_price)
```

---

## **BigQuery View**
```sql
CREATE OR REPLACE VIEW pizza_analytics.v_pizza_sales AS
SELECT
  order_id,
  order_date,
  order_time,
  pizza_name,
  pizza_category,
  pizza_size,
  quantity,
  total_price,
  CASE
    WHEN pizza_category = 'Classic' THEN 'Dominos'
    WHEN pizza_category = 'Chicken' THEN 'Pizza Hut'
    WHEN pizza_category = 'Veggie' THEN 'Papa Johns'
    ELSE 'Local Pizzeria'
  END AS chain_name,
  EXTRACT(HOUR FROM order_time) AS order_hour
FROM pizza_analytics.pizza_sales;
```

---


