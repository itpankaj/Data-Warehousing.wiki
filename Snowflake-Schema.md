# Snowflake Schema

## Overview

The **Snowflake Schema** is a logical arrangement of tables in a multidimensional database that represents a normalized data model. Unlike the **Star Schema**, where the dimension tables are denormalized, the Snowflake Schema's dimension tables are normalized into multiple related tables. This normalization reduces redundancy and ensures data integrity but can make the schema more complex and queries slower due to the need for multiple joins.

## Structure of the Snowflake Schema

1. **Fact Table**:
   - The central table in the Snowflake Schema is the **fact table**, similar to the Star Schema.
   - It contains the measurable, quantitative data (metrics) of the business, such as sales revenue, quantities sold, etc.
   - Each row in the fact table is uniquely identified by a composite key made up of foreign keys that reference the dimension tables.

2. **Dimension Tables**:
   - In the Snowflake Schema, dimensions are normalized into multiple related tables.
   - This means that the attributes of a dimension are split into separate tables rather than being stored in a single table.
   - For example, a "Customer" dimension might be split into "Customer", "Customer Location", and "Customer Demographics" tables.

## Example Case Study: Online Retail Sales

Consider an online retail company that wants to analyze its sales data. The company can design a Snowflake Schema to store sales information, where the fact table is called `Sales_Fact` and the dimension tables are split into normalized structures like `Product_Dimension`, `Category_Dimension`, `Customer_Dimension`, `Location_Dimension`, and `Date_Dimension`.

### Example Tables

1. **Fact Table: Sales_Fact**

| sale_id | product_id | customer_id | date_id | sales_amount | quantity_sold |
|---------|------------|-------------|---------|--------------|---------------|
| 1       | 101        | 1001        | 202301  | 500          | 2             |
| 2       | 102        | 1002        | 202302  | 1000         | 5             |

2. **Dimension Table: Product_Dimension**

| product_id | product_name | category_id |
|------------|--------------|-------------|
| 101        | Laptop       | 1           |
| 102        | Phone        | 1           |

3. **Dimension Table: Category_Dimension**

| category_id | category_name |
|-------------|---------------|
| 1           | Electronics   |

4. **Dimension Table: Customer_Dimension**

| customer_id | customer_name | location_id |
|-------------|---------------|-------------|
| 1001        | John Doe      | 201         |
| 1002        | Jane Smith    | 202         |

5. **Dimension Table: Location_Dimension**

| location_id | city       | state        |
|-------------|------------|--------------|
| 201         | New York   | New York     |
| 202         | Los Angeles| California   |

6. **Dimension Table: Date_Dimension**

| date_id | date       | month | quarter | year |
|---------|------------|-------|---------|------|
| 202301  | 2023-01-15 | 01    | Q1      | 2023 |
| 202302  | 2023-02-20 | 02    | Q1      | 2023 |

## Advantages of Snowflake Schema

1. **Reduced Data Redundancy**: The Snowflake Schema normalizes data to minimize redundancy and maintain data integrity.
2. **Improved Data Integrity**: Changes or updates to the data only need to be made in one place, reducing the risk of data inconsistencies.
3. **Efficient Use of Storage**: By avoiding data duplication, the Snowflake Schema can be more efficient in terms of storage space.

## Disadvantages of Snowflake Schema

1. **Complexity**: The Snowflake Schema is more complex due to its normalization, which can make it harder to design, understand, and manage.
2. **Performance**: Queries in a Snowflake Schema often require more joins between tables, which can result in slower query performance.
3. **Maintenance**: Maintaining a normalized schema can require more effort, particularly when there are changes in the business requirements.

## Use Cases

- **Financial Reporting**: Ideal for accuracy and consistency.
- **Regulated Industries**: Used where strict data integrity and auditing are required.
- **Complex Data Models**: Helpful for organizing complex data models with many-to-many relationships.

## Implementing a Snowflake Schema in Google BigQuery

To implement a Snowflake Schema in Google BigQuery:

1. **Create Fact and Dimension Tables**: Define the fact table and normalized dimension tables in BigQuery.
2. **Populate Tables with Data**: Load your data into the respective tables.
3. **Run Analytical Queries**: Use SQL queries to analyze data by joining the fact table with the normalized dimension tables.

### SQL Queries to Create Example Tables in BigQuery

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
    category_id INT64
);

-- Create Category Dimension Table
CREATE TABLE Category_Dimension (
    category_id INT64,
    category_name STRING
);

-- Create Customer Dimension Table
CREATE TABLE Customer_Dimension (
    customer_id INT64,
    customer_name STRING,
    location_id INT64
);

-- Create Location Dimension Table
CREATE TABLE Location_Dimension (
    location_id INT64,
    city STRING,
    state STRING
);

-- Create Date Dimension Table
CREATE TABLE Date_Dimension (
    date_id INT64,
    date DATE,
    month STRING,
    quarter STRING,
    year INT64
);
