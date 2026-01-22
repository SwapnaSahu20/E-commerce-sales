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

𖧹 Insights generated :
Track revenue growth & seasonality
High-performing categories and products
Spending behavior by payment mode
Identifies loyal customers driving revenue
Supports and provide actionable insights for data-driven marketing and retention strategies.Seller activity trends

Recommendation:
The analysis identified top revenue-generating categories, showed that higher-rated products sold better, and helped stakeholders to make better decisions on promotions, sellers, and product strategy.
Campaigns around seasonal peaks, ensuring inventory and budgets focus on high-demand periods.
Prioritize top categories/products with better placements and bundle offers to increase average order value. 
Tailor discounts by payment mode (e.g., UPI/cashback vs card offers) to improve conversion.
Run loyalty + win-back campaigns for repeat customers and align seller incentives to maintain consistent seller activity and availability


Role as a Data analyst :
•	To Extract and prepare the data for analysis.
•	To Perform  data analysis in SQL to  find out the revenue over time , identify top product categories , payment method , track active seller , relationship between rating and sales .
•	Build detailed reports in PowerBI to visualize revenue trends, product performance, seller activity, and the impact of customer reviews.
•	Derive insights that informed decision-making, such as identifying high-performing products and customers.

SQl Analysis :
1) How much total money has the platform made so far, and how has it changed over time?
 <img width="632" height="221" alt="image" src="https://github.com/user-attachments/assets/a04549ad-8607-4f8c-af01-2c74670f6d00" />

 <img width="1002" height="431" alt="image" src="https://github.com/user-attachments/assets/d27766e5-0396-4e79-9e7e-672541050ab6" />


2)  Which product categories are the most popular.

   <img width="1335" height="272" alt="image" src="https://github.com/user-attachments/assets/215ff24b-6ead-4a2f-86d5-33ee953f23aa" />

3)   What is the average amount spent per order.
    <img width="982" height="318" alt="image" src="https://github.com/user-attachments/assets/a73b9965-d08c-4a8c-8762-61b13f82d6c3" />

4)   How many active sellers are there on the platform.
     <img width="665" height="228" alt="image" src="https://github.com/user-attachments/assets/a4b54e1c-88cb-433d-937e-9974192420aa" />

5)   Which products sell the most, and how have their sales changed over time?
    <img width="1371" height="502" alt="image" src="https://github.com/user-attachments/assets/dbd33a96-1d82-4d61-b0d1-ea73f71e71d2" />

6)    Do customer reviews and ratings help products sell more or perform better on the platform?
      <img width="1432" height="458" alt="image" src="https://github.com/user-attachments/assets/b610eba2-d4a8-4c3b-a0e3-8873a72f8601" />


Power BI Dashboard 

<img width="1905" height="1025" alt="image" src="https://github.com/user-attachments/assets/305908b4-64fb-4973-8613-7461ba600272" />









  

   
