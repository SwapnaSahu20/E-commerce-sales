•	Project Overview:

• Problem statement: 
In e-commerce, analytics is essential for informed decision-making and strategy optimization. By analyzing data from website traffic, customer interactions, and transactions, businesses gain insights into consumer behavior and market trends. Metrics like CLV, conversion rates, AOV, and product performance help personalize marketing, optimize pricing, and streamline inventory. SQL analytics techniques identify demand patterns, cross-selling opportunities, and seller performance, driving operational efficiency and sustainable growth in a competitive market<img .

• Objective:
This project serves as a comprehensive introduction to SQL for data analysts, covering database setup, data cleaning, exploratory data analysis, and business-driven SQL queries. The findings from this project can help drive business decisions by understanding sales patterns, customer behavior, and product performance.

• Project Structure:

1. Database Setup:
   •	Database Creation: The project starts by creating a database named DEMODB .

   •	Table Creation: A table named  is created to store the sales data.
   The dataset consisted of 5,50,686 entries with the following features:
   Customers : Customer id , customer unique id , customer zip code , customer city , customer state
   
  • Order_Items : orderid , order item id , product id , seller id , shipping date , price
   
  • Orders : orderid , customerid , orderstatus, orderpurchasetimestamp, orderapprovedtime, orderdelivereddate
   
  • Payments : orderid , payment type, payment installment , payment value
   
  • Products : product id , product_category_name,product_name_lenght,product_description_lenght
   
  • Reviews : review_id ,order_id,review_score,review_creation_date,review_answer_timestamp
   
  • Sellers : seller_id ,seller_zip_code_prefix ,seller_city , seller_state


•  Tools : 
•	Microsoft Excel - Data Cleaning & Transformation
•	MySQL - Data Analysis
•	PowerBI- Creating Dashboards, Data Visualization

Data Preparation :
𖧹 Data Loading : Data has been loaded in Power BI .

𖧹 Data Cleaning:
Ensured consistency in date formatting and checked for missing , NULL or duplicate entries.

𖧹 Data Preparation:
Created calculated fields for metrics like Total Revenue , Total orders , Avg rating , Avg order value 

𖧹 Exploratory Analysis:
Examined sales trends over time, identified top-performing products, and analyzed customer purchase patterns.


Project dashboard :

Role as a Data analyst :
•	To Extract and prepare the data for analysis.
•	To Perform  data analysis in SQL to  find out the revenue over time , identify top product categories , payment method , track active seller , relationship between rating and sales .
•	Build detailed reports in PowerBI to visualize revenue trends, product performance, seller activity, and the impact of customer reviews.
•	Derive insights that informed decision-making, such as identifying high-performing products and customers.

SQl Analysis :
1) How much total money has the platform made so far, and how has it changed over time?
2)  Which product categories are the most popular, and how do their sales numbers compare?
3)   What is the average amount spent per order
4)   How many active sellers are there on the platform, and does this number go up or down over time?
5)   Which products sell the most, and how have their sales changed over time?
6)    Do customer reviews and ratings help products sell more or perform better on the platform?










  

   
