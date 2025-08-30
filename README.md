# Data-Science 
Used Kaggle databse to import the data 
That is orders.csv file 
Extracted the file 


Used Python for preprocessing of the data 
First removed the missing data
Second replace few characters like not available, and unknown with null 
Made the order date from string to date time format
Converted all the column names to snake case
Calculated the discount, sales and profit and added new columns for these
Removed the unwanted columns

Imported the sqlalchemy library and made connection with MYSQL
Sent the df to sql 


Created new table name df_orders in SQL and made the exact rows as order.csv file 
After that analysed the table 

-- Find top 10 highest revenue generating products
-- Find top 5 highest selling products in each region
-- Total sales by year and month
-- For each category, find the month with highest sales
-- which sub category had highest growth by profit in 2023 compare to 2022



