Electric Power Consumption Analysis – MySQL Project

Project Overview  
This project analyzes household electricity consumption using MySQL.  
It focuses on billing data, appliance usage, environmental impact, and calculated metrics.

The project demonstrates real-world SQL concepts such as transactions, window functions,
stored procedures, triggers, and advanced queries.

Tools and Technologies  
MySQL  
MySQL Workbench  
GitHub  

Database Details  
Database Name: Electric  

Tables Used  
billing_info  
household_info  
appliance_usage  
environmental_data  
calculated_metrics  

Key SQL Concepts Implemented  

Transactions  
Manual commit and rollback  
Safe updates using START TRANSACTION  

Conditional Logic  
CASE WHEN for payment status and usage levels  

Window Functions  
RANK() to rank households based on yearly electricity usage  

Aggregations  
Monthly and yearly electricity consumption  
Average monthly kWh per household  

Joins  
INNER JOIN between billing, household, appliance, and environmental tables  

Stored Procedures  
billing_region(region_name)  
calculate_total(household_id, total_kwh)  

Triggers  
Automatic cost calculation before insert  
Automatic metric calculation after insert  

Tasks Implemented  

1. Update billing payment status using transactions  
2. Rank household electricity usage year-wise  
3. Monthly cost analysis using conditional aggregation  
4. Average electricity usage per city  
5. Appliance usage comparison with outdoor temperature  
6. Stored procedure to fetch billing details by region  
7. Stored procedure to calculate total kWh per household  
8. Trigger to auto-calculate billing cost  
9. Trigger to auto-update calculated metrics  

How to Run This Project  

1. Open MySQL Workbench  
2. Create the database  

CREATE DATABASE Electric;  
USE Electric;  

3. Import the SQL file  
4. Execute queries task-wise  
5. Call stored procedures and test triggers  

Author  
Bharathan  
GitHub: https://github.com/Bharathan2611
