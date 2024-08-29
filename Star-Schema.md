# Star Schema

## Overview

A **Star Schema** is a type of database schema that is used in data warehousing and business intelligence applications. It is called a "star" schema because its structure resembles a star. In a star schema, data is organized into fact and dimension tables, which makes it easy to query large datasets, particularly for analytical purposes.

## Structure

1. **Fact Table**: 
   - The central table in a star schema is the **fact table**. It contains the measurable, quantitative data (metrics) of the business, such as sales revenue, quantities sold, etc.
   - The fact table typically has a large number of rows and stores historical data.
   - Each row in the fact table is uniquely identified by a composite key made up of foreign keys that reference the dimension tables.
   - Examples of measures in a fact table might include:
     - Sales amount
     - Number of units sold
     - Total revenue

2. **Dimension Tables**: 
   - Surrounding the fact table are the **dimension tables**. These tables contain descriptive attributes related to the fact data, such as product details, customer information, and date/time data.
   - Dimension tables usually have fewer rows than the fact table, but they store descriptive data that adds context to the facts.
   - Each dimension table is joined to the fact table by a primary key that is referenced as a foreign key in the fact table.
   - Examples of dimensions might include:
     - **Product Dimension**: Contains details like product ID, product name, product category, etc.
     - **Customer Dimension**: Contains details like customer ID, customer name, customer location, etc.
     - **Date Dimension**: Contains details like date ID, day, month, quarter, year, etc.

## Example Case Study

Imagine a retail company that wants to analyze its sales data. The company can design a star schema to store sales information, with a fact table called `Sales_Fact` and dimension tables such as `Product_Dimension`, `Customer_Dimension`, and `Date_Dimension`.

### Example Tables

1. **Fact Table: Sales_Fact**

| sale_id | product_id | customer_id | date_id | sales_amount | quantity_sold |
|---------|------------|-------------|---------|--------------|---------------|
| 1       | 101        | 1001        | 202301  | 500          | 2             |
| 2       | 102        | 1002        | 202302  | 1000         | 5             |

2. **Dimension Table: Product_Dimension**

| product_id | product_name | category    |
|------------|--------------|-------------|
| 101        | Laptop       | Electronics |
| 102        | Phone        | Electronics |

3. **Dimension Table: Customer_Dimension**

| customer_id | customer_name | location   |
|-------------|---------------|------------|
| 1001        | John Doe      | New York   |
| 1002        | Jane Smith    | California |

4. **Dimension Table: Date_Dimension**

| date_id | date       | month | quarter | year |
|---------|------------|-------|---------|------|
| 202301  | 2023-01-15 | 01    | Q1      | 2023 |
| 202302  | 2023-02-20 | 02    | Q1      | 2023 |

## Advantages

- **Simplicity**: The star schema is straightforward to understand and implement. Its clear structure makes it easy for end-users to write and understand queries.
- **Query Performance**: Because of the denormalized nature of dimension tables, star schemas are optimized for read-heavy operations and can provide fast query performance.
- **Scalability**: Star schemas can handle large volumes of data, making them suitable for data warehousing where historical data is stored for analysis.

## Disadvantages

- **Redundancy**: Due to the denormalized design, there may be redundancy in dimension tables, which can lead to increased storage requirements.
- **Maintenance**: If a dimension table is updated frequently, maintaining consistency across redundant data can become challenging.
- **Lack of Flexibility**: The star schema can become less flexible when there is a need to model complex relationships that require normalization.

## Use Cases

- **Retail and Sales Analysis**: For analyzing sales data, tracking customer purchases, and monitoring product performance.
- **Financial Reporting**: For generating financial reports, such as revenue analysis and profit calculations.
- **Supply Chain Management**: For analyzing inventory levels, supplier performance, and order fulfillment efficiency.

## How to Implement a Star Schema in Google BigQuery

1. **Create Fact and Dimension Tables**: Define your fact table and associated dimension tables in BigQuery.
2. **Populate Tables with Data**: Load your data into the respective tables.
3. **Run Analytical Queries**: Use SQL queries to analyze data by joining the fact table with dimension tables.

## SQL Queries to Create the Example Tables in BigQuery

```sql
-- Create Fact Table
CREATE TABLE Sales_Fact (
    sale_id INT64,
    product_id INT64,
    customer_id INT64,
    date_id INT64,
    sales_amount FLOAT64,
    quantity_sold INT64
);

-- Create Product Dimension Table
CREATE TABLE Product_Dimension (
    product_id INT64,
    product_name STRING,
    category STRING
);

-- Create Customer Dimension Table
CREATE TABLE Customer_Dimension (
    customer_id INT64,
    customer_name STRING,
    location STRING
);

-- Create Date Dimension Table
CREATE TABLE Date_Dimension (
    date_id INT64,
    date DATE,
    month STRING,
    quarter STRING,
    year INT64
);
