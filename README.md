# Olist_E_Commerce_Analytics🛒 Olist E-Commerce Data Analysis | Power BI

📌 Project Overview

Interactive analysis of the Brazilian E-Commerce Public Dataset by Olist using Power BI.

🛠️ Tools & Technologies

* Power BI
* Power Query
* DAX
* Data Modeling
* Data Cleaning & Transformation
* Data Visualization

📊 Dashboard Screenshots

1. Overview Dashboard
![Overview](./first.png)
2. Orders & Delivery Analysis
![Customers](./second.png)

3. Products Analysis
![Products](./third.png)

4. Customers Analysis
![Orders & Delivery](./fourd.png)
📂 Dataset Source

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Download Power BI Dashboard

[Download Olist Power BI Dashboard (.pbix)](https://drive.google.com/file/d/1Qu7GObmY3gwGzn4QJ17__dIuxXVHiZCs/view?usp=sharing)

🧮 DAX Measures

The following DAX measures were created to calculate key business performance indicators.

1. Total Customers

Total Customers =
DISTINCTCOUNT('olist_customers_dataset'[customer_unique_id])

Calculates the total number of unique customers.

2. Total Products Sold

Total Products Sold =
COUNTROWS('olist_order_items_dataset')

Counts the total number of order item records.

3. Distinct Products Sold

Distinct Products Sold =
DISTINCTCOUNT('olist_order_items_dataset'[product_id])

Calculates the number of distinct products sold.

4. Average Review Score

Average Review Score =
AVERAGE('olist_order_reviews_dataset'[review_score])

Calculates the average customer review score.

5. Cancelled Orders

Cancelled Orders =
CALCULATE(
    [Total Orders],
    'olist_orders_dataset'[order_status] = "canceled"
)

Calculates the total number of cancelled orders.

6. Cancellation Rate

Cancellation Rate =
DIVIDE([Cancelled Orders], [Total Orders], 0)

Calculates the percentage of cancelled orders.

DAX Functions Used

* DISTINCTCOUNT
* COUNTROWS
* AVERAGE
* CALCULATE
* DIVIDE




👨‍💻 Author

Mohamed Tarek

Aspiring Data Analyst

Power BI | SQL | Excel | Python
