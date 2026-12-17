
# ALTER Command in Snowflake – Beginner to Intermediate

> **Category:** DDL (Data Definition Language)  
> **Platform:** Snowflake  
> **Level:** Beginner to Intermediate  
> **Focus:** Daily-use ALTER operations in real-time Data Engineering projects.

---

# 1. What is ALTER?

`ALTER` is a DDL command used to modify an existing database object.

Using ALTER, we can:

- Rename a database.
- Rename a schema.
- Rename a table.
- Add new columns.
- Add multiple columns.
- Drop existing columns.
- Rename columns.
- Change column data types.
- Set or remove default values.
- Set or remove NOT NULL.
- Modify supported object properties.

**Important:** ALTER modifies an existing object. It does not create a new object.

---

# 2. CREATE vs ALTER vs DROP vs TRUNCATE

| Command | Purpose |
|---|---|
| CREATE | Creates a new object |
| ALTER | Modifies an existing object |
| DROP | Removes an object |
| TRUNCATE | Removes all rows from a table |

Example:

```sql
CREATE TABLE EMPLOYEES (
    EMP_ID NUMBER,
    EMP_NAME VARCHAR(100)
);

ALTER TABLE EMPLOYEES
ADD COLUMN SALARY NUMBER(10,2);

TRUNCATE TABLE EMPLOYEES;

DROP TABLE EMPLOYEES;
```

---

# 3. Practice Setup

We will use this employee table for all examples.

## Step 1: Create database

```sql
CREATE DATABASE ALTER_PRACTICE_DB;
```

## Step 2: Use database

```sql
USE DATABASE ALTER_PRACTICE_DB;
```

## Step 3: Create schema

```sql
CREATE SCHEMA HR;
```

## Step 4: Use schema

```sql
USE SCHEMA HR;
```

## Step 5: Create employee table

```sql
CREATE TABLE EMPLOYEES (
    EMP_ID NUMBER(10),
    EMP_NAME VARCHAR(100),
    SALARY NUMBER(10,2),
    DEPARTMENT VARCHAR(50)
);
```

## Step 6: Insert sample records

```sql
INSERT INTO EMPLOYEES
VALUES
    (101, 'RAVI', 30000, 'IT'),
    (102, 'KUMAR', 40000, 'HR'),
    (103, 'PRIYA', 50000, 'FINANCE'),
    (104, 'SNEHA', 35000, 'IT');
```

## Step 7: Verify data

```sql
SELECT * FROM EMPLOYEES;
```

To check the table structure:

```sql
DESC TABLE EMPLOYEES;
```

---

# 4. ALTER DATABASE

`ALTER DATABASE` is used to modify an existing database.

## 4.1 Rename Database

### Syntax

```sql
ALTER DATABASE OLD_DATABASE_NAME
RENAME TO NEW_DATABASE_NAME;
```

### Example

```sql
ALTER DATABASE ALTER_PRACTICE_DB
RENAME TO DATA_ENGINEERING_DB;
```

### Verify

```sql
SHOW DATABASES;
```

**Important:** The new database name must be available. You also need the appropriate privileges.

---

# 5. ALTER SCHEMA

`ALTER SCHEMA` is used to modify an existing schema.

## 5.1 Rename Schema

### Syntax

```sql
ALTER SCHEMA OLD_SCHEMA_NAME
RENAME TO NEW_SCHEMA_NAME;
```

### Example

```sql
ALTER SCHEMA HR
RENAME TO HUMAN_RESOURCES;
```

### Verify

```sql
SHOW SCHEMAS;
```

---

# 6. ALTER TABLE

`ALTER TABLE` is one of the most frequently used ALTER operations in Snowflake projects.

It is used to modify an existing table's structure and supported properties.

---

## 6.1 ADD COLUMN

Adds a new column to an existing table.

### Syntax

```sql
ALTER TABLE TABLE_NAME
ADD COLUMN COLUMN_NAME DATA_TYPE;
```

### Example

```sql
ALTER TABLE EMPLOYEES
ADD COLUMN EMAIL VARCHAR(150);
```

### Verify

```sql
DESC TABLE EMPLOYEES;
```

---

## 6.2 ADD MULTIPLE COLUMNS

Adds more than one column in a single statement.

### Syntax

```sql
ALTER TABLE TABLE_NAME
ADD COLUMN COLUMN1 DATA_TYPE,
ADD COLUMN COLUMN2 DATA_TYPE;
```

### Example

```sql
ALTER TABLE EMPLOYEES
ADD COLUMN CITY VARCHAR(100),
ADD COLUMN PHONE_NUMBER VARCHAR(20),
ADD COLUMN JOINING_DATE DATE;
```

### Verify

```sql
DESC TABLE EMPLOYEES;
```

---

## 6.3 DROP COLUMN

Removes an existing column from a table.

### Syntax

```sql
ALTER TABLE TABLE_NAME
DROP COLUMN COLUMN_NAME;
```

### Example

```sql
ALTER TABLE EMPLOYEES
DROP COLUMN PHONE_NUMBER;
```

### Drop multiple columns

```sql
ALTER TABLE EMPLOYEES
DROP COLUMN CITY,
DROP COLUMN JOINING_DATE;
```

### Verify

```sql
DESC TABLE EMPLOYEES;
```

**Important:** Dropping a column removes its stored values. Check dependent reports, views, and pipelines before doing this in production.

---

## 6.4 RENAME COLUMN

Changes the name of an existing column.

### Syntax

```sql
ALTER TABLE TABLE_NAME
RENAME COLUMN OLD_COLUMN_NAME TO NEW_COLUMN_NAME;
```

### Example

```sql
ALTER TABLE EMPLOYEES
RENAME COLUMN EMP_NAME TO EMPLOYEE_NAME;
```

### Another example

```sql
ALTER TABLE EMPLOYEES
RENAME COLUMN DEPARTMENT TO DEPT_NAME;
```

### Verify

```sql
DESC TABLE EMPLOYEES;
```

**Important:** Renaming a column does not remove its existing data.

---

## 6.5 RENAME TABLE

Changes the name of an existing table.

### Syntax

```sql
ALTER TABLE OLD_TABLE_NAME
RENAME TO NEW_TABLE_NAME;
```

### Example

```sql
ALTER TABLE EMPLOYEES
RENAME TO EMPLOYEE_DETAILS;
```

### Verify

```sql
SHOW TABLES;
```

To check the data:

```sql
SELECT * FROM EMPLOYEE_DETAILS;
```

**Important:** Renaming a table does not remove its data.

---

## 6.6 CHANGE ONLY THE DATA TYPE

Changes the data type of an existing column.

### Syntax

```sql
ALTER TABLE TABLE_NAME
ALTER COLUMN COLUMN_NAME
SET DATA TYPE NEW_DATA_TYPE;
```

### Example 1: Increase VARCHAR length

```sql
ALTER TABLE EMPLOYEE_DETAILS
ALTER COLUMN EMPLOYEE_NAME
SET DATA TYPE VARCHAR(200);
```

### Example 2: Change NUMBER precision

```sql
ALTER TABLE EMPLOYEE_DETAILS
ALTER COLUMN SALARY
SET DATA TYPE NUMBER(12,2);
```

### Example 3: Change a supported compatible data type

```sql
ALTER TABLE EMPLOYEE_DETAILS
ALTER COLUMN JOINING_DATE
SET DATA TYPE TIMESTAMP_NTZ;
```

### Verify

```sql
DESC TABLE EMPLOYEE_DETAILS;
```

**Important points:**

- Not every data type conversion is supported.
- Existing data must be compatible with the new type.
- Changing precision or scale can affect stored values.
- Test conversions before applying them to production tables.

---

## 6.7 SET DEFAULT

Sets a default value for a column.

The default is used when an INSERT statement does not provide a value for that column.

### Syntax

```sql
ALTER TABLE TABLE_NAME
ALTER COLUMN COLUMN_NAME
SET DEFAULT DEFAULT_VALUE;
```

### Example

```sql
ALTER TABLE EMPLOYEE_DETAILS
ALTER COLUMN DEPT_NAME
SET DEFAULT 'GENERAL';
```

### Test

```sql
INSERT INTO EMPLOYEE_DETAILS
    (EMP_ID, EMPLOYEE_NAME, SALARY)
VALUES
    (105, 'RAHUL', 45000);
```

### Verify

```sql
SELECT *
FROM EMPLOYEE_DETAILS
WHERE EMP_ID = 105;
```

**Important:** Setting a default does not automatically update existing rows.

---

## 6.8 DROP DEFAULT

Removes the default value from a column.

### Syntax

```sql
ALTER TABLE TABLE_NAME
ALTER COLUMN COLUMN_NAME
DROP DEFAULT;
```

### Example

```sql
ALTER TABLE EMPLOYEE_DETAILS
ALTER COLUMN DEPT_NAME
DROP DEFAULT;
```

---

## 6.9 SET NOT NULL

Prevents a column from accepting NULL values.

### Syntax

```sql
ALTER TABLE TABLE_NAME
ALTER COLUMN COLUMN_NAME
SET NOT NULL;
```

### Example

```sql
ALTER TABLE EMPLOYEE_DETAILS
ALTER COLUMN EMPLOYEE_NAME
SET NOT NULL;
```

### Check for NULL values first

```sql
SELECT *
FROM EMPLOYEE_DETAILS
WHERE EMPLOYEE_NAME IS NULL;
```

If NULL values exist, correct them before setting NOT NULL.

Example:

```sql
UPDATE EMPLOYEE_DETAILS
SET EMPLOYEE_NAME = 'UNKNOWN'
WHERE EMPLOYEE_NAME IS NULL;
```

Then execute:

```sql
ALTER TABLE EMPLOYEE_DETAILS
ALTER COLUMN EMPLOYEE_NAME
SET NOT NULL;
```

---

## 6.10 DROP NOT NULL

Removes the NOT NULL property and allows NULL values.

### Syntax

```sql
ALTER TABLE TABLE_NAME
ALTER COLUMN COLUMN_NAME
DROP NOT NULL;
```

### Example

```sql
ALTER TABLE EMPLOYEE_DETAILS
ALTER COLUMN EMPLOYEE_NAME
DROP NOT NULL;
```

---

# 7. IF EXISTS and IF NOT EXISTS

These clauses help avoid errors when an object or column may be missing or already present.

## 7.1 ADD COLUMN IF NOT EXISTS

```sql
ALTER TABLE EMPLOYEE_DETAILS
ADD COLUMN IF NOT EXISTS EMAIL VARCHAR(150);
```

If the column already exists, Snowflake does not add it again.

## 7.2 DROP COLUMN IF EXISTS

```sql
ALTER TABLE EMPLOYEE_DETAILS
DROP COLUMN IF EXISTS EMAIL;
```

If the column does not exist, the statement does not fail merely because it is missing.

## 7.3 ALTER TABLE IF EXISTS

```sql
ALTER TABLE IF EXISTS EMPLOYEE_DETAILS
ADD COLUMN IF NOT EXISTS CITY VARCHAR(100);
```

## 7.4 ALTER DATABASE IF EXISTS

```sql
ALTER DATABASE IF EXISTS DATA_ENGINEERING_DB
SET DATA_RETENTION_TIME_IN_DAYS = 1;
```

**Remember:**

- IF EXISTS checks whether the object exists.
- IF NOT EXISTS checks whether the object does not already exist.
- These clauses do not bypass permission or validation errors.

---

# 8. SET and UNSET – Basic Object Properties

Snowflake supports SET and UNSET for various object properties.

## 8.1 Set a table comment

```sql
ALTER TABLE EMPLOYEE_DETAILS
SET COMMENT = 'Employee master data table';
```

## 8.2 Remove a table comment

```sql
ALTER TABLE EMPLOYEE_DETAILS
UNSET COMMENT;
```

These operations modify table metadata rather than changing the actual row values.

---

# 9. ALTER Operations – Quick Syntax Reference

| Requirement | Syntax |
|---|---|
| Rename database | ALTER DATABASE ... RENAME TO |
| Rename schema | ALTER SCHEMA ... RENAME TO |
| Rename table | ALTER TABLE ... RENAME TO |
| Add column | ALTER TABLE ... ADD COLUMN |
| Add multiple columns | ALTER TABLE ... ADD COLUMN |
| Drop column | ALTER TABLE ... DROP COLUMN |
| Rename column | ALTER TABLE ... RENAME COLUMN |
| Change data type | ALTER TABLE ... ALTER COLUMN ... SET DATA TYPE |
| Set default | ALTER TABLE ... SET DEFAULT |
| Remove default | ALTER TABLE ... DROP DEFAULT |
| Set NOT NULL | ALTER TABLE ... SET NOT NULL |
| Remove NOT NULL | ALTER TABLE ... DROP NOT NULL |
| Set comment | ALTER TABLE ... SET COMMENT |
| Remove comment | ALTER TABLE ... UNSET COMMENT |

---

# 10. Real-Time Data Engineering Scenario

## Business requirement

An organization has an employee table.

Initially, it contains:

```sql
CREATE TABLE EMPLOYEES (
    EMP_ID NUMBER,
    EMP_NAME VARCHAR(50),
    SALARY NUMBER(8,0)
);
```

The HR team introduces new requirements:

1. Change the column name `EMP_NAME` to `EMPLOYEE_NAME`.
2. Add an EMAIL column.
3. Add a DEPARTMENT column.
4. Increase the SALARY precision.
5. Add a JOINING_DATE column.
6. Set EMPLOYEE_NAME as NOT NULL.
7. Rename the table to EMPLOYEE_MASTER.

### Step 1: Rename column

```sql
ALTER TABLE EMPLOYEES
RENAME COLUMN EMP_NAME TO EMPLOYEE_NAME;
```

### Step 2: Add email

```sql
ALTER TABLE EMPLOYEES
ADD COLUMN EMAIL VARCHAR(150);
```

### Step 3: Add department

```sql
ALTER TABLE EMPLOYEES
ADD COLUMN DEPARTMENT VARCHAR(100);
```

### Step 4: Change salary data type

```sql
ALTER TABLE EMPLOYEES
ALTER COLUMN SALARY
SET DATA TYPE NUMBER(12,2);
```

### Step 5: Add joining date

```sql
ALTER TABLE EMPLOYEES
ADD COLUMN JOINING_DATE DATE;
```

### Step 6: Check NULL values

```sql
SELECT *
FROM EMPLOYEES
WHERE EMPLOYEE_NAME IS NULL;
```

### Step 7: Set NOT NULL

```sql
ALTER TABLE EMPLOYEES
ALTER COLUMN EMPLOYEE_NAME
SET NOT NULL;
```

### Step 8: Rename table

```sql
ALTER TABLE EMPLOYEES
RENAME TO EMPLOYEE_MASTER;
```

### Step 9: Verify final structure

```sql
DESC TABLE EMPLOYEE_MASTER;
```

### Step 10: Verify data

```sql
SELECT *
FROM EMPLOYEE_MASTER;
```

This is called schema evolution: modifying an existing table structure as business requirements change.

---

# 11. Common Errors and Solutions

## Error 1: Table does not exist

Possible reason:
- Incorrect table name.
- Wrong database or schema.
- Table was renamed or dropped.

Check:

```sql
SHOW TABLES;
```

Also check your current database and schema:

```sql
SELECT CURRENT_DATABASE(), CURRENT_SCHEMA();
```

## Error 2: Column already exists

Possible reason:
- The column was already created.

Check:

```sql
DESC TABLE EMPLOYEE_DETAILS;
```

Use:

```sql
ALTER TABLE EMPLOYEE_DETAILS
ADD COLUMN IF NOT EXISTS EMAIL VARCHAR(150);
```

## Error 3: Column does not exist

Possible reason:
- Incorrect column name.
- Column was already renamed or dropped.

Check:

```sql
DESC TABLE EMPLOYEE_DETAILS;
```

## Error 4: Cannot set NOT NULL

Possible reason:
- Existing rows contain NULL values.

Check:

```sql
SELECT *
FROM EMPLOYEE_DETAILS
WHERE EMPLOYEE_NAME IS NULL;
```

Correct the data before applying NOT NULL.

## Error 5: Unsupported data type conversion

Possible reason:
- The conversion is not supported.
- Existing data is incompatible with the target data type.

Solution:
- Check the current data type.
- Check the target data type.
- Validate existing values.
- Test the conversion before changing a production table.

## Error 6: Insufficient privileges

Possible reason:
- Your active role does not have the required permissions.

Check:

```sql
SELECT CURRENT_ROLE();
```

Use an authorized role or request the required privileges from your administrator.

---

# 12. Interview Questions and Answers

### Q1. What is ALTER in Snowflake?

ALTER is a DDL command used to modify existing database objects, such as databases, schemas, tables, and columns.

### Q2. How do you rename a database?

```sql
ALTER DATABASE OLD_DB
RENAME TO NEW_DB;
```

### Q3. How do you rename a schema?

```sql
ALTER SCHEMA OLD_SCHEMA
RENAME TO NEW_SCHEMA;
```

### Q4. How do you rename a table?

```sql
ALTER TABLE OLD_TABLE
RENAME TO NEW_TABLE;
```

### Q5. How do you add a column?

```sql
ALTER TABLE EMPLOYEES
ADD COLUMN CITY VARCHAR(100);
```

### Q6. How do you add multiple columns?

```sql
ALTER TABLE EMPLOYEES
ADD COLUMN EMAIL VARCHAR(150),
ADD COLUMN PHONE VARCHAR(20);
```

### Q7. How do you drop a column?

```sql
ALTER TABLE EMPLOYEES
DROP COLUMN CITY;
```

### Q8. How do you rename a column?

```sql
ALTER TABLE EMPLOYEES
RENAME COLUMN EMP_NAME TO EMPLOYEE_NAME;
```

### Q9. How do you change only the data type?

```sql
ALTER TABLE EMPLOYEES
ALTER COLUMN SALARY
SET DATA TYPE NUMBER(12,2);
```

### Q10. What is the difference between ADD COLUMN and RENAME COLUMN?

ADD COLUMN creates a new column in the table. RENAME COLUMN changes the name of an existing column.

### Q11. What happens to existing data when we add a new column?

The table structure changes, but existing rows do not automatically receive arbitrary business values. A default or separate UPDATE may be needed.

### Q12. What is the difference between ALTER and UPDATE?

ALTER modifies table structure or supported properties. UPDATE modifies existing row values.

### Q13. What happens when we drop a column?

The column and its stored values are removed from the table definition. Check dependencies before dropping production columns.

### Q14. Why do we use IF NOT EXISTS?

It prevents an error when the specified object or column already exists.

### Q15. Why do we use IF EXISTS?

It prevents an error merely because the specified object or column is missing.

### Q16. Can we change the data type of every column directly?

No. Snowflake supports specific conversions and restrictions. Existing data must be compatible.

### Q17. Does changing a default value update existing records?

No. A default is applied when a new row is inserted without supplying a value for that column.

### Q18. Why is ALTER important in data engineering?

Source systems and business requirements change over time. ALTER helps data engineers modify target table structures without rebuilding the entire table.

---

# 13. Practical Exercises

**Try these yourself in Snowflake. Do not look for solutions until you have attempted them.**

## Beginner Level

1. Create a table called CUSTOMERS with CUSTOMER_ID, CUSTOMER_NAME, and CITY.
2. Add an EMAIL column.
3. Add a PHONE_NUMBER column.
4. Rename CUSTOMER_NAME to FULL_NAME.
5. Drop the PHONE_NUMBER column.
6. Rename the table to CUSTOMER_DETAILS.
7. Verify the final table structure.

## Intermediate Level

8. Create an ORDERS table with ORDER_ID, CUSTOMER_ID, and ORDER_AMOUNT.
9. Change ORDER_AMOUNT to NUMBER(12,2).
10. Add an ORDER_STATUS column.
11. Set its default value to 'PENDING'.
12. Remove the default value.
13. Rename the table to CUSTOMER_ORDERS.
14. Verify the structure and data.

## Real-Time Project Tasks

15. Rename an existing database.
16. Rename an existing schema.
17. Add three columns to an existing table in one statement.
18. Rename two columns.
19. Change the data type of two columns.
20. Set NOT NULL on a column after checking existing data.
21. Remove NOT NULL from a column.
22. Use IF NOT EXISTS to add a column safely.
23. Use IF EXISTS to drop a column safely.
24. Add a table comment and remove it.

---

# 14. Quick Revision

| Operation | Remember |
|---|---|
| ALTER DATABASE | Modify database |
| ALTER SCHEMA | Modify schema |
| ALTER TABLE | Modify table |
| ADD COLUMN | Add a column |
| DROP COLUMN | Remove a column |
| RENAME COLUMN | Change column name |
| RENAME TO | Change object name |
| SET DATA TYPE | Change data type |
| SET DEFAULT | Set default value |
| DROP DEFAULT | Remove default |
| SET NOT NULL | Prevent NULL |
| DROP NOT NULL | Allow NULL |
| IF EXISTS | Check whether it exists |
| IF NOT EXISTS | Check whether it does not exist |
| SET COMMENT | Add comment |
| UNSET COMMENT | Remove comment |

## Five Important Points

1. ALTER is a DDL command.
2. ALTER modifies existing objects.
3. ALTER TABLE is commonly used in data engineering projects.
4. Always verify changes using DESC, SHOW, and SELECT.
5. Check dependencies and existing data before making production changes.

---

# 15. Official Snowflake Documentation

- [ALTER TABLE](https://docs.snowflake.com/en/sql-reference/sql/alter-table)
- [ALTER TABLE – ALTER COLUMN](https://docs.snowflake.com/en/sql-reference/sql/alter-table-alter-column)
- [ALTER DATABASE](https://docs.snowflake.com/en/sql-reference/sql/alter-database)
- [ALTER SCHEMA](https://docs.snowflake.com/en/sql-reference/sql/alter-schema)

---

# 16. Completion Checklist

- [ ] Understand ALTER command.
- [ ] Rename a database.
- [ ] Rename a schema.
- [ ] Rename a table.
- [ ] Add one column.
- [ ] Add multiple columns.
- [ ] Drop a column.
- [ ] Rename a column.
- [ ] Change only the data type.
- [ ] Set a default value.
- [ ] Remove a default value.
- [ ] Set NOT NULL.
- [ ] Remove NOT NULL.
- [ ] Understand IF EXISTS.
- [ ] Understand IF NOT EXISTS.
- [ ] Complete the practical exercises.
- [ ] Complete the real-time project tasks.

**You are ready to move to the next DDL command when you can perform these operations independently and explain why you used each one.**
