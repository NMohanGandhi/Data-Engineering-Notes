
# Snowflake CREATE Command (DDL)

## 1. What is CREATE?

`CREATE` is a Data Definition Language (DDL) command used to create database objects in Snowflake.

Database objects include:

- Database
- Schema
- Table
- View
- Warehouse
- Stage
- File Format
- Sequence

**Real-time example:** A company wants to store employee information. First, it creates a database, then a schema, and finally an employee table.

## 2. Types of CREATE Commands

| Command | Purpose |
|---|---|
| CREATE DATABASE | Creates a database |
| CREATE SCHEMA | Creates a schema |
| CREATE TABLE | Creates a table |
| CREATE VIEW | Creates a view |
| CREATE WAREHOUSE | Creates a virtual warehouse |
| CREATE STAGE | Creates a stage |

## 3. General Syntax

```sql
CREATE OBJECT_TYPE OBJECT_NAME;
```

Example:

```sql
CREATE DATABASE SALES_DB;
```

## 4. CREATE DATABASE

**Definition:** Creates a new database in Snowflake.

### Syntax

```sql
CREATE DATABASE database_name;
```

### Example

```sql
CREATE DATABASE COMPANY_DB;
```

Check database:

```sql
SHOW DATABASES;
```

Use database:

```sql
USE DATABASE COMPANY_DB;
```

Create only if it doesn't exist:

```sql
CREATE DATABASE IF NOT EXISTS COMPANY_DB;
```

### Use Cases

- Creating a database for a new business application.
- Separating development, testing and production environments.
- Organizing business data.

## 5. CREATE SCHEMA

**Definition:** Creates a schema inside a database. A schema is a logical container for objects such as tables and views.

### Syntax

```sql
CREATE SCHEMA schema_name;
```

### Example

```sql
CREATE SCHEMA HR;
```

Check schemas:

```sql
SHOW SCHEMAS;
```

Use schema:

```sql
USE SCHEMA HR;
```

Create only if it doesn't exist:

```sql
CREATE SCHEMA IF NOT EXISTS HR;
```

### Use Cases

- Separating HR, Finance and Sales data.
- Organizing database objects by department.
- Keeping tables and views logically organized.

## 6. CREATE TABLE

**Definition:** Creates a table with columns and their respective data types.

### Syntax

```sql
CREATE TABLE table_name (
    column1 data_type,
    column2 data_type,
    column3 data_type
);
```

### Example

```sql
CREATE TABLE EMPLOYEES (
    EMP_ID NUMBER,
    EMP_NAME VARCHAR(100),
    SALARY NUMBER(10,2),
    JOINING_DATE DATE,
    IS_ACTIVE BOOLEAN
);
```

Check tables:

```sql
SHOW TABLES;
```

Describe table structure:

```sql
DESC TABLE EMPLOYEES;
```

### Use Cases

- Storing employee records.
- Storing customer information.
- Storing sales transactions.
- Storing product details.

## 7. Important CREATE Variations

### A. CREATE

Creates an object. Returns an error if an object with the same name already exists.

```sql
CREATE TABLE STUDENTS (
    STUDENT_ID NUMBER,
    STUDENT_NAME VARCHAR(100)
);
```

### B. CREATE IF NOT EXISTS

Creates the object only if it doesn't already exist.

If the object already exists, Snowflake leaves it unchanged.

```sql
CREATE TABLE IF NOT EXISTS STUDENTS (
    STUDENT_ID NUMBER,
    STUDENT_NAME VARCHAR(100)
);
```

### C. CREATE OR REPLACE

Replaces an existing object with a new object of the same name.

```sql
CREATE OR REPLACE TABLE STUDENTS (
    STUDENT_ID NUMBER,
    STUDENT_NAME VARCHAR(100),
    MARKS NUMBER(5,2)
);
```

**Important Warning:** CREATE OR REPLACE TABLE replaces the existing table. Existing data can be lost. Never use it casually on production tables.

## 8. Real-Time Business Example

A company wants to maintain employee records.

### Step 1: Create a Database

```sql
CREATE DATABASE COMPANY_DB;
```

### Step 2: Create a Schema

```sql
CREATE SCHEMA COMPANY_DB.HR;
```

### Step 3: Create an Employee Table

```sql
CREATE TABLE COMPANY_DB.HR.EMPLOYEES (
    EMP_ID NUMBER(10,0),
    EMP_NAME VARCHAR(100),
    DEPARTMENT VARCHAR(50),
    SALARY NUMBER(10,2),
    JOINING_DATE DATE,
    IS_ACTIVE BOOLEAN
);
```

### Step 4: Insert Sample Data

```sql
INSERT INTO COMPANY_DB.HR.EMPLOYEES
VALUES
(101, 'Rahul', 'IT', 45000.50, '2025-01-10', TRUE),
(102, 'Priya', 'HR', 55000.00, '2025-02-15', TRUE),
(103, 'Arun', 'Finance', 60000.00, '2025-03-20', FALSE);
```

### Step 5: Retrieve Records

```sql
SELECT *
FROM COMPANY_DB.HR.EMPLOYEES;
```

## 9. Common Errors and Solutions

| Error | Possible Reason | Solution |
|---|---|---|
| Object already exists | Duplicate object name | Use IF NOT EXISTS or choose another name |
| Insufficient privileges | Current role lacks permission | Check role privileges |
| Unsupported feature | Practice environment restriction | Check environment capabilities |
| Invalid identifier | Incorrect object or column name | Check spelling and quoting |
| No current database | No database selected | Use an existing database |

### Example Error

```sql
CREATE DATABASE COMPANY_DB;
```

Possible error:

```text
Unsupported feature 'CREATE DATABASE'.
```

**Explanation:** Some practice environments restrict database creation. This does not necessarily mean the SQL syntax is incorrect.

**Solution:** Try creating a schema or table inside the database and schema already available to you, provided your role has permission.

## 10. Interview Questions and Answers

### Q1. What is the CREATE command in Snowflake?

**Answer:**

CREATE is a DDL command used to create database objects such as databases, schemas, tables, views and stages in Snowflake.

### Q2. Why is CREATE classified as DDL?

**Answer:**

CREATE is classified as DDL because it defines the structure of database objects rather than manipulating the records stored inside them.

### Q3. What is the difference between CREATE and CREATE OR REPLACE?

**Answer:**

CREATE creates a new object and returns an error if the object already exists.

CREATE OR REPLACE replaces the existing object with a new one. Existing data or object properties may be lost.

### Q4. What is the purpose of IF NOT EXISTS?

**Answer:**

IF NOT EXISTS checks whether an object already exists. If it exists, Snowflake does not create another object and does not return a duplicate-object error.

### Q5. What is a database?

**Answer:**

A database is a logical container used to organize schemas and other database objects.

### Q6. What is a schema?

**Answer:**

A schema is a logical container inside a database. It organizes objects such as tables, views and stages.

### Q7. What is a table?

**Answer:**

A table is a database object that stores data in rows and columns. Each column has a defined data type.

### Q8. Can we create a table without selecting a database?

**Answer:**

Yes. We can use a fully qualified table name containing the database, schema and table name.

Example:

```sql
CREATE TABLE COMPANY_DB.HR.EMPLOYEES (
    EMP_ID NUMBER,
    EMP_NAME VARCHAR(100)
);
```

### Q9. How do you check whether a table exists?

**Answer:**

We can use SHOW TABLES to list tables in the current schema.

```sql
SHOW TABLES;
```

We can also use:

```sql
SHOW TABLES LIKE 'EMPLOYEES';
```

### Q10. What happens to existing data when a table is replaced?

**Answer:**

When we execute CREATE OR REPLACE TABLE, the existing table is replaced. Its existing data is not retained in the new table. Therefore, we should be careful when using this command in production.

### Q11. What is the difference between CREATE DATABASE and CREATE SCHEMA?

**Answer:**

CREATE DATABASE creates a database.

CREATE SCHEMA creates a logical container inside a database to organize tables, views and other objects.

### Q12. Which command is used to see table structure?

**Answer:**

We use DESC TABLE followed by the table name.

```sql
DESC TABLE EMPLOYEES;
```

### Q13. What is a fully qualified table name?

**Answer:**

A fully qualified table name contains three parts:

`DATABASE_NAME.SCHEMA_NAME.TABLE_NAME`

Example:

```sql
SELECT *
FROM COMPANY_DB.HR.EMPLOYEES;
```

### Q14. Can CREATE be used to create a virtual warehouse?

**Answer:**

Yes. CREATE WAREHOUSE is used to create a virtual warehouse in Snowflake.

Example:

```sql
CREATE WAREHOUSE COMPUTE_WH;
```

### Q15. What happens if we execute CREATE TABLE twice with the same name?

**Answer:**

The second CREATE TABLE statement returns an error because the table already exists, unless we use IF NOT EXISTS or OR REPLACE.

## 11. Practice Exercises

Try these exercises yourself.

### Beginner Level

1. Create a database called RETAIL_DB.
2. Create a schema called SALES.
3. Create a table called CUSTOMERS.
4. Include CUSTOMER_ID, CUSTOMER_NAME, EMAIL, REGISTRATION_DATE and IS_ACTIVE.
5. Display all tables.
6. Describe the CUSTOMERS table.

### Intermediate Level

1. Create a table called PRODUCTS.
2. Use appropriate data types for PRODUCT_ID, PRODUCT_NAME, PRICE and STOCK_QUANTITY.
3. Create the same table using IF NOT EXISTS.
4. Execute CREATE OR REPLACE TABLE and observe what happens.
5. Create a table using a fully qualified name.

### Advanced Level

1. Create a database for an online shopping application.
2. Create separate schemas for CUSTOMERS, ORDERS and PRODUCTS.
3. Create appropriate tables in each schema.
4. Use fully qualified names to create and query the tables.
5. Explain why you would avoid CREATE OR REPLACE on a production table containing important data.

## 12. Quick Revision

| Concept | Remember |
|---|---|
| CREATE | Creates a database object |
| DDL | Data Definition Language |
| CREATE DATABASE | Creates a database |
| CREATE SCHEMA | Creates a schema |
| CREATE TABLE | Creates a table |
| IF NOT EXISTS | Avoids duplicate-object creation errors |
| OR REPLACE | Replaces an existing object |
| SHOW | Lists database objects |
| DESC | Displays object structure |
| Fully qualified name | DATABASE.SCHEMA.OBJECT |

### Important Points to Remember

- CREATE belongs to DDL.
- A database contains schemas.
- A schema organizes database objects.
- A table stores records in rows and columns.
- IF NOT EXISTS does not replace an existing object.
- OR REPLACE can replace an existing object and its data.
- Always check the current role and privileges before creating objects.

## 13. Official Snowflake Documentation

- [CREATE Overview](https://docs.snowflake.com/en/sql-reference/sql/create)
- [CREATE DATABASE](https://docs.snowflake.com/en/sql-reference/sql/create-database)
- [CREATE SCHEMA](https://docs.snowflake.com/en/sql-reference/sql/create-schema)
- [CREATE TABLE](https://docs.snowflake.com/en/sql-reference/sql/create-table)
- [SHOW TABLES](https://docs.snowflake.com/en/sql-reference/sql/show-tables)
- [DESCRIBE TABLE](https://docs.snowflake.com/en/sql-reference/sql/desc-table)

## 14. Practical Execution Test

Run the following statements in your Snowflake worksheet, using a database and schema where you have permission.

```sql
CREATE TABLE EMPLOYEE_PRACTICE (
    EMP_ID NUMBER,
    EMP_NAME VARCHAR(100),
    SALARY NUMBER(10,2)
);
```

Check the table:

```sql
SHOW TABLES LIKE 'EMPLOYEE_PRACTICE';
```

Describe the table:

```sql
DESC TABLE EMPLOYEE_PRACTICE;
```

Insert a record:

```sql
INSERT INTO EMPLOYEE_PRACTICE
VALUES (101, 'Rahul', 45000.50);
```

Retrieve the record:

```sql
SELECT *
FROM EMPLOYEE_PRACTICE;
```

**Final Interview Practice Question:**

What is the difference between CREATE TABLE, CREATE TABLE IF NOT EXISTS and CREATE OR REPLACE TABLE? Explain with an example of each.
