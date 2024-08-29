# Slowly Changing Dimensions (SCD)

Slowly Changing Dimensions (SCD) refer to methods for managing and tracking changes in dimension data within a data warehouse. Dimension data often changes slowly over time, unlike fact data, which changes more frequently. Properly managing these changes is crucial to ensure the accuracy and reliability of data over time.

SCDs are important in scenarios where historical accuracy and tracking of changes in dimension data are required. Several types of SCDs exist, each serving different business needs.

## Types of Slowly Changing Dimensions

### Type 0 (Fixed Dimension)

- **Description**: Does not track changes at all. Once a value is set, it remains fixed, and changes are not recorded.
- **Use Case**: Useful for dimensions that are considered constant and do not change over time, like birthdate.

### Type 1 (Overwrite)

- **Description**: Overwrites old data with new data, effectively losing the historical data.
- **Use Case**: Ideal when historical accuracy is not required, such as correcting errors in data or when only the most current data is relevant.
- **Example**: A customer’s address is updated directly when they move to a new location.
- **Implementation**: Update the dimension table row with the new value.

    ```sql
    UPDATE Customer_Dimension 
    SET address = 'New Address'
    WHERE customer_id = 1;
    ```

### Type 2 (Add Row)

- **Description**: Keeps a full history of changes by adding a new row for each change in the dimension. Each row represents a version of the dimension.
- **Use Case**: Used when it's important to retain the full history of changes.
- **Example**: Tracking a customer’s address changes over time.
- **Implementation**: The dimension table will have additional columns to indicate the start and end dates of each record's validity or a flag to denote the current record.

    ```sql
    INSERT INTO Customer_Dimension (customer_id, customer_name, address, start_date, end_date, is_current)
    VALUES (1, 'John Doe', 'Old Address', '2020-01-01', '2021-01-01', FALSE);

    INSERT INTO Customer_Dimension (customer_id, customer_name, address, start_date, end_date, is_current)
    VALUES (1, 'John Doe', 'New Address', '2021-01-02', NULL, TRUE);
    ```

### Type 3 (Add Column)

- **Description**: Maintains only the current and previous values in the dimension table by adding extra columns for the previous values.
- **Use Case**: Useful when you need to track the old and current data but do not require a full historical record.
- **Example**: Tracking a customer's last address change.
- **Implementation**: Add additional columns to store the previous values.

    ```sql
    ALTER TABLE Customer_Dimension
    ADD COLUMN previous_address VARCHAR(255);

    UPDATE Customer_Dimension 
    SET previous_address = address, address = 'New Address'
    WHERE customer_id = 1;
    ```

### Type 4 (History Table)

- **Description**: Keeps the current data in the main dimension table and stores the historical data in a separate history table.
- **Use Case**: Efficient for managing history without impacting the performance of the main dimension table.
- **Example**: Current data in `Customer_Dimension` and historical data in `Customer_Dimension_History`.
- **Implementation**: Insert a copy of the old row into the history table before updating the main table.

    ```sql
    INSERT INTO Customer_Dimension_History (customer_id, customer_name, address, start_date, end_date)
    SELECT customer_id, customer_name, address, start_date, end_date 
    FROM Customer_Dimension 
    WHERE customer_id = 1;

    UPDATE Customer_Dimension 
    SET address = 'New Address', start_date = '2021-01-02', end_date = NULL 
    WHERE customer_id = 1;
    ```

### Type 6 (Hybrid - Type 1 + Type 2 + Type 3)

- **Description**: Combines aspects of Type 1, Type 2, and Type 3 to provide flexibility and capture both the current state and history.
- **Use Case**: When business requirements need both the current state, historical changes, and an easy way to track recent changes.
- **Example**: A combination of overwriting, adding rows, and adding columns.
- **Implementation**: Uses a combination of techniques from Type 1, Type 2, and Type 3.

    ```sql
    -- Insert old data into history table
    INSERT INTO Customer_Dimension_History (customer_id, customer_name, address, start_date, end_date)
    SELECT customer_id, customer_name, address, start_date, end_date 
    FROM Customer_Dimension 
    WHERE customer_id = 1;

    -- Update main table with new data and maintain previous value
    UPDATE Customer_Dimension 
    SET previous_address = address, address = 'New Address', start_date = '2021-01-02', end_date = NULL 
    WHERE customer_id = 1;
    ```

## Advantages and Disadvantages

**Advantages:**

- **Maintains Historical Data**: Types 2, 4, and 6 preserve historical data, allowing for accurate reporting and analysis over time.
- **Data Integrity**: Type 0 ensures no data is inadvertently changed.
- **Flexibility**: Different types provide flexibility to meet various business requirements for data tracking and history.

**Disadvantages:**

- **Increased Complexity**: Managing historical data can make ETL processes more complex.
- **Storage Requirements**: Types that maintain history (Type 2, 4, 6) can increase storage needs due to the additional rows or tables.
- **Performance Impact**: More complex queries may be needed to fetch historical data, potentially impacting performance.

## Use Cases

- **Customer Relationship Management (CRM)**: Tracking changes in customer information (addresses, contact details).
- **Human Resources (HR)**: Monitoring changes in employee roles, departments, and salaries.
- **Retail and Sales**: Keeping track of product pricing changes, inventory levels over time, and promotional periods.

Understanding SCDs and their types is crucial for designing a data warehouse that meets specific business needs for data accuracy, reporting, and historical analysis.
