•	Project Overview:

In e-commerce, analytics is essential for informed decision-making and strategy optimization. By analyzing data from website traffic, customer interactions, and transactions, businesses gain insights into consumer behavior and market trends. Metrics like CLV, conversion rates, AOV, and product performance help personalize marketing, optimize pricing, and streamline inventory. SQL analytics techniques identify demand patterns, cross-selling opportunities, and seller performance, driving operational efficiency and sustainable growth in a competitive market<img width="12808" height="105" alt="image" src="https://github.com/user-attachments/assets/27a6fcc0-d0b5-4e8f-9813-3adee15ab3be" />

• Objective:
This executive summary highlights key revenue, customer loyalty, product performance, and ratings impact, enabling stakeholders to make quick, data-driven decision making.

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


•  Tools
•	Microsoft Excel - Data Cleaning & Transformation
•	MySQL - Data Analysis
•	PowerBI- Creating Dashboards, Data Visualization

Process:
𖧹 Data Cleaning:
Ensured consistency in date formatting and checked for missing , NULL or duplicate entries.

𖧹 Data Preparation:
Created calculated fields for metrics like Total Revenue , Total orders , Avg rating , Avg order value 

𖧹 Exploratory Analysis:
Examined sales trends over time, identified top-performing products, and analyzed customer purchase patterns.




  

   
