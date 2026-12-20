CREATE DATABASE Banking_Analytics;
USE Banking_Analytics;
USE Banking_Analytics;
SHOW TABLES;
SELECT COUNT(*) 
FROM banking_customer_portfolio;
SELECT * 
FROM banking_customer_portfolio
LIMIT 5;
SELECT 
    MIN(Customer_ID),
    MAX(Customer_ID),
    COUNT(DISTINCT Customer_ID)
FROM banking_customer_portfolio;
DESCRIBE banking_customer_portfolio;
SHOW COLUMNS FROM banking_customer_portfolio;
USE Banking_Analytics;
SHOW TABLES;
SELECT DATABASE();
SHOW TABLES;
CREATE TABLE Banking_Customer_Portfolio_clean (
    Customer_ID VARCHAR(20),
    Customer_Name VARCHAR(100),
    Age INT,
    Gender VARCHAR(20),
    Branch_ID VARCHAR(20),
    Branch_Name VARCHAR(100),
    Customer_Segment VARCHAR(50),
    Account_Type VARCHAR(50),
    Account_Open_Date VARCHAR(20),
    Account_Balance_INR DECIMAL(15,2),
    FD_Amount_INR DECIMAL(15,2),
    Loan_Type VARCHAR(50),
    Loan_Amount_INR DECIMAL(15,2),
    Outstanding_Loan_INR DECIMAL(15,2),
    Loan_Status VARCHAR(50)
);
DESCRIBE Banking_Customer_Portfolio_clean;
SHOW VARIABLES LIKE 'local_infile';
SET GLOBAL local_infile = 1;
SHOW VARIABLES LIKE 'local_infile';
LOAD DATA LOCAL INFILE
'C:/Users/Subhamoy Chakraborty/Downloads/Banking_Customer_Portfolio_clean.csv'
INTO TABLE Banking_Customer_Portfolio_clean
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES
(
    Customer_ID,
    Customer_Name,
    Age,
    Gender,
    Branch_ID,
    Branch_Name,
    Customer_Segment,
    Account_Type,
    Account_Open_Date,
    Account_Balance_INR,
    FD_Amount_INR,
    Loan_Type,
    Loan_Amount_INR,
    Outstanding_Loan_INR,
    Loan_Status
);
SHOW VARIABLES LIKE 'secure_file_priv';
LOAD DATA INFILE
'C:/ProgramData/MySQL/MySQL Server 8.0/Uploads/Banking_Customer_Portfolio_clean.csv'
INTO TABLE Banking_Customer_Portfolio_clean
CHARACTER SET utf8mb4
FIELDS TERMINATED BY ','
OPTIONALLY ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES
(
    Customer_ID,
    Customer_Name,
    Age,
    Gender,
    Branch_ID,
    Branch_Name,
    Customer_Segment,
    Account_Type,
    Account_Open_Date,
    Account_Balance_INR,
    FD_Amount_INR,
    Loan_Type,
    Loan_Amount_INR,
    Outstanding_Loan_INR,
    Loan_Status
);
SELECT COUNT(*) 
FROM Banking_Customer_Portfolio_clean;
SELECT * 
FROM Banking_Customer_Portfolio_clean
LIMIT 5;
SELECT COUNT(DISTINCT Customer_ID) AS Total_Customers
FROM Banking_Customer_Portfolio_clean;
SELECT
    Customer_Segment,
    COUNT(*) AS Total_Customers
FROM Banking_Customer_Portfolio_clean
GROUP BY Customer_Segment
ORDER BY Total_Customers DESC;
SELECT
    Branch_Name,
    COUNT(*) AS Total_Customers
FROM Banking_Customer_Portfolio_clean
GROUP BY Branch_Name
ORDER BY Total_Customers DESC;
SELECT
    Account_Type,
    COUNT(*) AS Total_Customers
FROM Banking_Customer_Portfolio_clean
GROUP BY Account_Type
ORDER BY Total_Customers DESC;
SELECT
    SUM(Account_Balance_INR) AS Total_Account_Balance
FROM Banking_Customer_Portfolio_clean;
SELECT
    SUM(FD_Amount_INR) AS Total_FD_Amount
FROM Banking_Customer_Portfolio_clean;
SELECT
    SUM(Loan_Amount_INR) AS Total_Loan_Amount,
    SUM(Outstanding_Loan_INR) AS Total_Outstanding_Loan
FROM Banking_Customer_Portfolio_clean;
SELECT
    Loan_Status,
    COUNT(*) AS Total_Customers,
    SUM(Outstanding_Loan_INR) AS Total_Outstanding
FROM Banking_Customer_Portfolio_clean
GROUP BY Loan_Status
ORDER BY Total_Customers DESC;
SELECT
    Branch_Name,
    COUNT(CASE WHEN Loan_Amount_INR > 0 THEN 1 END) AS Loan_Customers,
    SUM(Loan_Amount_INR) AS Total_Loan_Amount,
    SUM(Outstanding_Loan_INR) AS Total_Outstanding
FROM Banking_Customer_Portfolio_clean
GROUP BY Branch_Name
ORDER BY Total_Outstanding DESC;
SELECT
    Branch_Name,
    COUNT(*) AS NPA_Customers,
    SUM(Outstanding_Loan_INR) AS NPA_Outstanding
FROM Banking_Customer_Portfolio_clean
WHERE Loan_Status = 'NPA'
GROUP BY Branch_Name
ORDER BY NPA_Outstanding DESC;
SELECT
    Branch_Name,
    COUNT(CASE WHEN Loan_Amount_INR > 0 THEN 1 END) AS Loan_Customers,
    COUNT(CASE WHEN Loan_Status = 'NPA' THEN 1 END) AS NPA_Customers,
    ROUND(
        COUNT(CASE WHEN Loan_Status = 'NPA' THEN 1 END) * 100.0 /
        COUNT(CASE WHEN Loan_Amount_INR > 0 THEN 1 END),
        2
    ) AS NPA_Percentage
FROM Banking_Customer_Portfolio_clean
GROUP BY Branch_Name
ORDER BY NPA_Percentage DESC;
SELECT
    Loan_Type,
    COUNT(*) AS Loan_Customers,
    SUM(Loan_Amount_INR) AS Total_Loan_Amount,
    SUM(Outstanding_Loan_INR) AS Total_Outstanding
FROM Banking_Customer_Portfolio_clean
WHERE Loan_Amount_INR > 0
GROUP BY Loan_Type
ORDER BY Total_Loan_Amount DESC;
SELECT
    Loan_Type,
    COUNT(*) AS Total_Loan_Customers,
    COUNT(CASE WHEN Loan_Status = 'NPA' THEN 1 END) AS NPA_Customers,
    SUM(CASE WHEN Loan_Status = 'NPA'
        THEN Outstanding_Loan_INR ELSE 0 END) AS NPA_Outstanding,
    ROUND(
        COUNT(CASE WHEN Loan_Status = 'NPA' THEN 1 END) * 100.0
        / COUNT(*), 2
    ) AS NPA_Percentage
FROM Banking_Customer_Portfolio_clean
WHERE Loan_Amount_INR > 0
GROUP BY Loan_Type
ORDER BY NPA_Percentage DESC;
SELECT
    Customer_Segment,
    COUNT(*) AS Total_Customers,
    SUM(Account_Balance_INR) AS Total_Account_Balance,
    SUM(FD_Amount_INR) AS Total_FD_Amount,
    ROUND(AVG(Account_Balance_INR), 2) AS Avg_Account_Balance
FROM Banking_Customer_Portfolio_clean
GROUP BY Customer_Segment
ORDER BY Total_Account_Balance DESC;
SELECT
    Account_Type,
    COUNT(*) AS Total_Customers,
    SUM(Account_Balance_INR) AS Total_Account_Balance,
    SUM(FD_Amount_INR) AS Total_FD_Amount,
    ROUND(AVG(Account_Balance_INR), 2) AS Avg_Account_Balance
FROM Banking_Customer_Portfolio_clean
GROUP BY Account_Type
ORDER BY Total_Account_Balance DESC;
SELECT
    CASE
        WHEN Age < 25 THEN 'Below 25'
        WHEN Age BETWEEN 25 AND 35 THEN '25-35'
        WHEN Age BETWEEN 36 AND 45 THEN '36-45'
        WHEN Age BETWEEN 46 AND 60 THEN '46-60'
        ELSE 'Above 60'
    END AS Age_Group,
    COUNT(*) AS Total_Customers,
    SUM(Account_Balance_INR) AS Total_Account_Balance,
    SUM(FD_Amount_INR) AS Total_FD_Amount,
    ROUND(AVG(Account_Balance_INR), 2) AS Avg_Account_Balance
FROM Banking_Customer_Portfolio_clean
GROUP BY Age_Group
ORDER BY MIN(Age);
SELECT
    CASE
        WHEN Age < 25 THEN 'Below 25'
        WHEN Age BETWEEN 25 AND 35 THEN '25-35'
        WHEN Age BETWEEN 36 AND 45 THEN '36-45'
        WHEN Age BETWEEN 46 AND 60 THEN '46-60'
        ELSE 'Above 60'
    END AS Age_Group,
    COUNT(*) AS Total_Customers,
    COUNT(CASE WHEN FD_Amount_INR > 0 THEN 1 END) AS FD_Customers,
    ROUND(
        COUNT(CASE WHEN FD_Amount_INR > 0 THEN 1 END) * 100.0
        / COUNT(*), 2
    ) AS FD_Holding_Percentage,
    ROUND(AVG(CASE WHEN FD_Amount_INR > 0
        THEN FD_Amount_INR END), 2) AS Avg_FD_Among_Holders
FROM Banking_Customer_Portfolio_clean
GROUP BY Age_Group
ORDER BY MIN(Age);
SELECT
    Customer_ID,
    Customer_Name,
    Age,
    Customer_Segment,
    Branch_Name,
    FD_Amount_INR
FROM Banking_Customer_Portfolio_clean
WHERE FD_Amount_INR > 0
ORDER BY FD_Amount_INR DESC
LIMIT 10;
SELECT
    Customer_ID,
    Customer_Name,
    Age,
    Customer_Segment,
    Branch_Name,
    Account_Balance_INR
FROM Banking_Customer_Portfolio_clean
ORDER BY Account_Balance_INR DESC
LIMIT 10;
SELECT
    Customer_ID,
    Customer_Name,
    Age,
    Customer_Segment,
    Branch_Name,
    Account_Balance_INR
FROM Banking_Customer_Portfolio_clean
ORDER BY Account_Balance_INR ASC
LIMIT 10;
SELECT
    Branch_Name,
    COUNT(*) AS Total_Customers,
    ROUND(AVG(Account_Balance_INR), 2) AS Avg_Account_Balance,
    SUM(Account_Balance_INR) AS Total_Account_Balance
FROM Banking_Customer_Portfolio_clean
GROUP BY Branch_Name
ORDER BY Avg_Account_Balance DESC;
SELECT
    Customer_ID,
    Customer_Name,
    Branch_Name,
    Account_Balance_INR,
    Loan_Type,
    Loan_Amount_INR,
    Outstanding_Loan_INR,
    Loan_Status
FROM Banking_Customer_Portfolio_clean
ORDER BY Account_Balance_INR ASC
LIMIT 10;
SELECT
    COUNT(*) AS Total_Customers,
    COUNT(CASE
        WHEN Account_Balance_INR < 50000
        AND Outstanding_Loan_INR > 0
        THEN 1 END) AS Low_Balance_Loan_Customers,
    SUM(CASE
        WHEN Account_Balance_INR < 50000
        THEN Outstanding_Loan_INR ELSE 0 END) AS Total_Outstanding
FROM Banking_Customer_Portfolio_clean;
SELECT
    Branch_Name,
    COUNT(*) AS Total_Customers,
    COUNT(CASE WHEN Loan_Amount_INR = 0 THEN 1 END) AS No_Loan_Customers,
    COUNT(CASE WHEN Loan_Amount_INR > 0 THEN 1 END) AS Existing_Loan_Customers
FROM Banking_Customer_Portfolio_clean
GROUP BY Branch_Name
ORDER BY No_Loan_Customers DESC;
SELECT
    Branch_Name,
    COUNT(*) AS Total_Customers,
    COUNT(CASE WHEN Loan_Amount_INR = 0 THEN 1 END) AS No_Loan_Customers,
    ROUND(
        COUNT(CASE WHEN Loan_Amount_INR = 0 THEN 1 END) * 100.0
        / COUNT(*), 2
    ) AS No_Loan_Percentage
FROM Banking_Customer_Portfolio_clean
GROUP BY Branch_Name
ORDER BY No_Loan_Percentage DESC;
SELECT
    Customer_Segment,
    COUNT(*) AS Total_Customers,
    COUNT(CASE WHEN Loan_Amount_INR > 0 THEN 1 END) AS Loan_Customers,
    SUM(Loan_Amount_INR) AS Total_Loan_Amount,
    SUM(Outstanding_Loan_INR) AS Total_Outstanding
FROM Banking_Customer_Portfolio_clean
GROUP BY Customer_Segment
ORDER BY Total_Loan_Amount DESC;
SELECT
    Loan_Type,
    COUNT(*) AS Loan_Customers,
    SUM(Loan_Amount_INR) AS Total_Loan_Amount,
    SUM(Outstanding_Loan_INR) AS Total_Outstanding,
    ROUND(
        SUM(Outstanding_Loan_INR) * 100.0 /
        NULLIF(SUM(Loan_Amount_INR), 0), 2
    ) AS Outstanding_Percentage
FROM Banking_Customer_Portfolio_clean
WHERE Loan_Amount_INR > 0
GROUP BY Loan_Type
ORDER BY Total_Outstanding DESC;
SELECT
    COUNT(*) AS Total_Customers,
    COUNT(CASE WHEN Loan_Amount_INR > 0 THEN 1 END) AS Loan_Customers,
    COUNT(CASE WHEN Loan_Amount_INR = 0 THEN 1 END) AS No_Loan_Customers,
    COUNT(CASE WHEN Loan_Status = 'NPA' THEN 1 END) AS NPA_Customers,
    COUNT(CASE WHEN Loan_Status = 'Overdue' THEN 1 END) AS Overdue_Customers,
    SUM(Account_Balance_INR) AS Total_Account_Balance,
    SUM(FD_Amount_INR) AS Total_FD,
    SUM(Loan_Amount_INR) AS Total_Loan_Amount,
    SUM(Outstanding_Loan_INR) AS Total_Outstanding
FROM Banking_Customer_Portfolio_clean;
