
# Snowflake Data Types — Complete Guide

## 1. What Are Data Types?

A data type defines what kind of information a column can store in a table.

For example:
- Employee ID → Number
- Employee Name → Text
- Salary → Decimal number
- Joining Date → Date
- Active Status → Boolean

When we create a table in Snowflake, we assign a data type to every column.

### Example

```sql
CREATE OR REPLACE TABLE EMPLOYEES (
    EMPLOYEE_ID NUMBER,
    EMPLOYEE_NAME VARCHAR(100),
    SALARY NUMBER(10,2),
    JOINING_DATE DATE,
    IS_ACTIVE BOOLEAN
);
```

Here:
- `EMPLOYEE_ID` stores numeric values.
- `EMPLOYEE_NAME` stores text.
- `SALARY` stores decimal values.
- `JOINING_DATE` stores dates.
- `IS_ACTIVE` stores TRUE or FALSE.

---

## 2. Why Are Data Types Important?

Data types are important because they:

1. Define what kind of data a column can store.
2. Help maintain data accuracy.
3. Control numeric precision and scale.
4. Help Snowflake process data correctly.
5. Support calculations and comparisons.
6. Help design efficient database tables.

**Real-time example:**

If salary is stored as `VARCHAR`, mathematical calculations become inconvenient and may require conversion.

Correct design:

```sql
SALARY NUMBER(10,2)
```

Instead of:

```sql
SALARY VARCHAR(50)
```

---

## 3. Categories of Snowflake Data Types

| Category | Purpose |
|---|---|
| Numeric | Store numbers |
| String | Store text |
| Binary | Store binary bytes |
| Logical | Store TRUE or FALSE |
| Date and Time | Store dates and time values |
| Semi-Structured | Store JSON and flexible data |
| Structured | Store typed collections |
| Geospatial | Store geographical information |
| Other specialized types | Store IP addresses, UUIDs, vectors and files |

---

# 4. Numeric Data Types

Numeric data types are used to store numbers, quantities, prices, salaries, percentages and measurements.

## 4.1 NUMBER

**Definition:** Stores fixed-point numeric values with optional precision and scale.

**Syntax:**

```sql
NUMBER(precision, scale)
```

- Precision: Total number of digits.
- Scale: Number of digits after the decimal point.

**Example:**

```sql
CREATE TABLE EMPLOYEE_SALARY (
    EMP_ID NUMBER(10,0),
    SALARY NUMBER(10,2)
);
```

Values:

```sql
INSERT INTO EMPLOYEE_SALARY
VALUES (101, 45000.75);
```

**Explanation:**

`NUMBER(10,2)` allows 10 total digits, with 2 digits after the decimal point.

For example:

`12345678.90`

**Use cases:**
- Employee salaries
- Product prices
- Account balances
- Sales amounts
- Financial transactions

**Important:** Snowflake supports up to 38 digits of precision. Default precision and scale are `NUMBER(38,0)`.

## 4.2 DECIMAL

**Definition:** DECIMAL is an alias of NUMBER.

**Syntax:**

```sql
DECIMAL(precision, scale)
```

**Example:**

```sql
CREATE TABLE PRODUCTS (
    PRODUCT_ID NUMBER,
    PRODUCT_PRICE DECIMAL(10,2)
);
```

**Use cases:**
- Product pricing
- Financial calculations
- Transaction amounts

**Important:** DECIMAL and NUMBER have the same underlying behavior in Snowflake.

## 4.3 NUMERIC

**Definition:** NUMERIC is also an alias of NUMBER.

**Syntax:**

```sql
NUMERIC(precision, scale)
```

**Example:**

```sql
CREATE TABLE SALES (
    SALES_AMOUNT NUMERIC(12,2)
);
```

**Use cases:**
- Revenue
- Sales amounts
- Financial values

## 4.4 INTEGER

**Definition:** Stores whole numbers without decimal places. INTEGER is an alias of NUMBER.

**Syntax:**

```sql
INTEGER
```

**Example:**

```sql
CREATE TABLE STUDENTS (
    STUDENT_ID INTEGER,
    AGE INTEGER
);
```

**Use cases:**
- IDs
- Counts
- Age
- Quantity

## 4.5 BIGINT

**Definition:** BIGINT is an alias of NUMBER in Snowflake.

**Syntax:**

```sql
BIGINT
```

**Example:**

```sql
CREATE TABLE TRANSACTIONS (
    TRANSACTION_ID BIGINT
);
```

**Use cases:**
- Large transaction identifiers
- Large numeric counts
- Migrating tables from other databases

**Important:** BIGINT does not have a separate smaller or larger storage range than NUMBER in Snowflake.

## 4.6 SMALLINT

**Definition:** SMALLINT is another alias of NUMBER.

**Syntax:**

```sql
SMALLINT
```

**Example:**

```sql
CREATE TABLE EMPLOYEE_DETAILS (
    EMPLOYEE_AGE SMALLINT
);
```

**Use cases:**
- Small whole-number values
- Age
- Status codes

**Important:** It does not impose the traditional smaller integer range in Snowflake.

## 4.7 FLOAT

**Definition:** FLOAT stores approximate floating-point numeric values.

**Syntax:**

```sql
FLOAT
```

**Example:**

```sql
CREATE TABLE MEASUREMENTS (
    TEMPERATURE FLOAT,
    DISTANCE FLOAT
);
```

**Use cases:**
- Scientific calculations
- Measurements
- Approximate decimal values
- Statistical calculations

**Important:** FLOAT is approximate. It is not the best choice when exact decimal precision is required, such as financial amounts.

## 4.8 DECFLOAT

**Definition:** DECFLOAT stores decimal floating-point numbers using a dynamic base-10 exponent.

**Syntax:**

```sql
DECFLOAT
```

**Example:**

```sql
CREATE TABLE DECIMAL_VALUES (
    MEASUREMENT DECFLOAT
);
```

**Use cases:**
- Calculations requiring decimal floating-point behavior
- Large or small decimal magnitudes
- Scientific and financial data where its specific behavior is suitable

**Important:** DECFLOAT supports up to 38 significant digits.

---

# 5. String Data Types

String data types are used to store text, names, descriptions, email addresses and other character information.

## 5.1 VARCHAR

**Definition:** Stores variable-length Unicode text.

**Syntax:**

```sql
VARCHAR(length)
```

**Example:**

```sql
CREATE TABLE CUSTOMERS (
    CUSTOMER_NAME VARCHAR(100),
    EMAIL VARCHAR(200)
);
```

**Use cases:**
- Customer names
- Email addresses
- Phone numbers
- Addresses
- Product descriptions

**Important:**
- Default maximum length is 16,777,216 bytes.
- Maximum length is 134,217,728 bytes.
- VARCHAR supports Unicode UTF-8 characters.

## 5.2 CHAR

**Definition:** CHAR is an alias of VARCHAR, with a default length of 1 when no length is specified.

**Syntax:**

```sql
CHAR(length)
```

**Example:**

```sql
CREATE TABLE EMPLOYEE_STATUS (
    STATUS_CODE CHAR(2)
);
```

**Use cases:**
- Short codes
- Country codes
- Small status values

**Important:** Snowflake does not automatically space-pad shorter CHAR values to the declared length.

## 5.3 STRING

**Definition:** STRING is an alias of VARCHAR.

**Syntax:**

```sql
STRING(length)
```

**Example:**

```sql
CREATE TABLE CUSTOMER_INFO (
    CUSTOMER_NAME STRING(100)
);
```

**Use cases:**
- Names
- Descriptions
- Text fields

## 5.4 TEXT

**Definition:** TEXT is another alias of VARCHAR.

**Syntax:**

```sql
TEXT(length)
```

**Example:**

```sql
CREATE TABLE PRODUCT_DETAILS (
    DESCRIPTION TEXT
);
```

**Use cases:**
- Product descriptions
- Comments
- Long text fields

**Important:** VARCHAR, STRING and TEXT are equivalent aliases in Snowflake.

---

# 6. Binary Data Type

## 6.1 BINARY

**Definition:** Stores a sequence of binary bytes rather than Unicode text.

**Syntax:**

```sql
BINARY(length)
```

**Example:**

```sql
CREATE TABLE BINARY_DATA (
    FILE_CONTENT BINARY
);
```

**Use cases:**
- Binary values
- Encoded data
- Binary payloads

**Important:**
- BINARY length is measured in bytes.
- Maximum length is 64 MB.
- VARBINARY is an alias of BINARY.

---

# 7. Logical Data Type

## 7.1 BOOLEAN

**Definition:** Stores logical values.

Possible values:
- TRUE
- FALSE
- NULL

**Syntax:**

```sql
BOOLEAN
```

**Example:**

```sql
CREATE TABLE EMPLOYEE_STATUS (
    EMPLOYEE_ID NUMBER,
    IS_ACTIVE BOOLEAN
);
```

Insert example:

```sql
INSERT INTO EMPLOYEE_STATUS
VALUES
(101, TRUE),
(102, FALSE);
```

**Use cases:**
- Active or inactive
- Payment completed or not
- Order delivered or not
- Customer verified or not

**Important:** NULL is not the same as FALSE. It represents an unknown or missing value.

---

# 8. Date and Time Data Types

These data types store dates, times and timestamps.

## 8.1 DATE

**Definition:** Stores calendar dates without a time component.

**Syntax:**

```sql
DATE
```

**Example:**

```sql
CREATE TABLE EMPLOYEE_JOINING (
    EMP_ID NUMBER,
    JOINING_DATE DATE
);
```

Insert:

```sql
INSERT INTO EMPLOYEE_JOINING
VALUES (101, '2026-01-15');
```

**Use cases:**
- Date of birth
- Joining date
- Order date
- Invoice date

## 8.2 TIME

**Definition:** Stores time of day without a date or time-zone component.

**Syntax:**

```sql
TIME
```

**Example:**

```sql
CREATE TABLE STORE_TIMINGS (
    STORE_ID NUMBER,
    OPEN_TIME TIME
);
```

Insert:

```sql
INSERT INTO STORE_TIMINGS
VALUES (1, '09:30:00');
```

**Use cases:**
- Store opening time
- Meeting time
- Shift start time

## 8.3 TIMESTAMP_NTZ

**Definition:** Stores date and time without time-zone information.

NTZ means No Time Zone.

**Syntax:**

```sql
TIMESTAMP_NTZ
```

**Example:**

```sql
CREATE TABLE ORDERS (
    ORDER_ID NUMBER,
    ORDER_CREATED_AT TIMESTAMP_NTZ
);
```

**Use cases:**
- Local date and time values
- Business event timestamps where time-zone conversion is not required

## 8.4 TIMESTAMP_LTZ

**Definition:** Stores a timestamp with local time-zone behavior.

LTZ means Local Time Zone.

**Syntax:**

```sql
TIMESTAMP_LTZ
```

**Example:**

```sql
CREATE TABLE LOGIN_HISTORY (
    USER_ID NUMBER,
    LOGIN_TIME TIMESTAMP_LTZ
);
```

**Use cases:**
- Login timestamps
- Event timestamps
- Applications that use the session time zone for display

**Important:** Snowflake stores the timestamp in UTC and uses the session time zone for operations and display.

## 8.5 TIMESTAMP_TZ

**Definition:** Stores a timestamp with time-zone offset information.

TZ means Time Zone.

**Syntax:**

```sql
TIMESTAMP_TZ
```

**Example:**

```sql
CREATE TABLE GLOBAL_ORDERS (
    ORDER_ID NUMBER,
    ORDER_TIME TIMESTAMP_TZ
);
```

**Use cases:**
- Global applications
- International transactions
- Events recorded with time-zone offsets

**Important:** TIMESTAMP_TZ stores the UTC timestamp and its offset. It does not preserve the original named time-zone identity.

---

# 9. Semi-Structured Data Types

Semi-structured data types are especially important in Snowflake Data Engineering.

They help work with JSON, nested objects, arrays and flexible data structures.

## 9.1 VARIANT

**Definition:** Stores semi-structured data and values of different underlying types.

**Syntax:**

```sql
VARIANT
```

**Example:**

```sql
CREATE TABLE CUSTOMER_JSON (
    CUSTOMER_ID NUMBER,
    CUSTOMER_DATA VARIANT
);
```

Insert:

```sql
INSERT INTO CUSTOMER_JSON
SELECT
    101,
    PARSE_JSON('{
        "name": "Rahul",
        "age": 28,
        "city": "Bengaluru"
    }');
```

Read data:

```sql
SELECT
    CUSTOMER_DATA:name::VARCHAR AS CUSTOMER_NAME,
    CUSTOMER_DATA:age::NUMBER AS AGE,
    CUSTOMER_DATA:city::VARCHAR AS CITY
FROM CUSTOMER_JSON;
```

**Use cases:**
- JSON files
- API responses
- Nested data
- Semi-structured ETL pipelines

## 9.2 OBJECT

**Definition:** Stores a collection of key-value pairs.

**Syntax:**

```sql
OBJECT
```

**Example:**

```sql
SELECT OBJECT_CONSTRUCT(
    'NAME', 'Rahul',
    'AGE', 28,
    'CITY', 'Bengaluru'
) AS EMPLOYEE_OBJECT;
```

**Use cases:**
- JSON objects
- Customer attributes
- API payloads
- Nested records

## 9.3 ARRAY

**Definition:** Stores an ordered collection of values.

**Syntax:**

```sql
ARRAY
```

**Example:**

```sql
SELECT ARRAY_CONSTRUCT(
    'SQL',
    'Python',
    'Snowflake'
) AS SKILLS;
```

Access an element:

```sql
SELECT
    SKILLS[0] AS FIRST_SKILL
FROM (
    SELECT ARRAY_CONSTRUCT(
        'SQL',
        'Python',
        'Snowflake'
    ) AS SKILLS
);
```

**Use cases:**
- Lists of product IDs
- Customer interests
- Multiple phone numbers
- Nested JSON arrays

---

# 10. Other Important Specialized Data Types

## 10.1 GEOGRAPHY

**Definition:** Stores geographical features on the Earth's surface using a spherical Earth model.

**Syntax:**

```sql
GEOGRAPHY
```

**Example:**

```sql
CREATE TABLE LOCATION_DATA (
    LOCATION_ID NUMBER,
    GEO_POINT GEOGRAPHY
);
```

**Use cases:**
- GPS locations
- Geographic mapping
- Distance calculations
- Location analytics

## 10.2 GEOMETRY

**Definition:** Stores geometric objects using a planar coordinate system.

**Syntax:**

```sql
GEOMETRY
```

**Example:**

```sql
CREATE TABLE MAP_DATA (
    AREA_ID NUMBER,
    SHAPE GEOMETRY
);
```

**Use cases:**
- Maps
- Land boundaries
- Spatial analysis
- Geometric calculations

## 10.3 UUID

**Definition:** Stores universally unique identifiers.

**Syntax:**

```sql
UUID
```

**Example:**

```sql
CREATE TABLE APPLICATION_USERS (
    USER_ID UUID,
    USER_NAME VARCHAR(100)
);
```

**Use cases:**
- Unique user identifiers
- Distributed applications
- System-generated IDs

## 10.4 IPADDRESS

**Definition:** Stores IPv4 or IPv6 IP address values.

**Syntax:**

```sql
IPADDRESS
```

**Example:**

```sql
CREATE TABLE SERVER_LOGS (
    SERVER_ID NUMBER,
    IP_ADDRESS IPADDRESS
);
```

**Use cases:**
- Network logs
- Server monitoring
- IP address analytics

## 10.5 VECTOR

**Definition:** Stores vectors containing elements of a specified numeric type and fixed dimensions.

**Syntax:**

```sql
VECTOR(FLOAT, dimension)
```

**Example:**

```sql
CREATE TABLE DOCUMENT_EMBEDDINGS (
    DOCUMENT_ID NUMBER,
    EMBEDDING VECTOR(FLOAT, 3)
);
```

Example value:

```sql
SELECT [0.12, 0.45, 0.78]::VECTOR(FLOAT, 3);
```

**Use cases:**
- Machine learning
- AI embeddings
- Similarity searches
- Semantic search applications

---

# 11. Quick Reference — 25 Data Type Names

The following list contains 25 commonly encountered Snowflake type names. Some are aliases rather than independent underlying types.

| No. | Data Type | Category | Purpose |
|---:|---|---|---|
| 1 | NUMBER | Numeric | Fixed-point numbers |
| 2 | DECIMAL | Numeric | Alias of NUMBER |
| 3 | NUMERIC | Numeric | Alias of NUMBER |
| 4 | INTEGER | Numeric | Whole numbers |
| 5 | BIGINT | Numeric | Alias of NUMBER |
| 6 | SMALLINT | Numeric | Alias of NUMBER |
| 7 | FLOAT | Numeric | Approximate numbers |
| 8 | DECFLOAT | Numeric | Decimal floating point |
| 9 | VARCHAR | String | Variable-length text |
| 10 | CHAR | String | Alias of VARCHAR |
| 11 | STRING | String | Alias of VARCHAR |
| 12 | TEXT | String | Alias of VARCHAR |
| 13 | BINARY | Binary | Binary bytes |
| 14 | BOOLEAN | Logical | TRUE/FALSE |
| 15 | DATE | Date/Time | Calendar date |
| 16 | TIME | Date/Time | Time of day |
| 17 | TIMESTAMP_NTZ | Date/Time | Timestamp without time zone |
| 18 | TIMESTAMP_LTZ | Date/Time | Local time-zone timestamp |
| 19 | TIMESTAMP_TZ | Date/Time | Timestamp with offset |
| 20 | VARIANT | Semi-structured | Flexible data |
| 21 | OBJECT | Semi-structured | Key-value pairs |
| 22 | ARRAY | Semi-structured | Ordered collection |
| 23 | GEOGRAPHY | Geospatial | Earth-based geography |
| 24 | GEOMETRY | Geospatial | Planar geometry |
| 25 | VECTOR | Specialized | Numeric vectors |

**Additional types worth learning:** MAP, FILE, UUID and IPADDRESS.

---

# 12. Choosing the Right Data Type

| Business Requirement | Recommended Type |
|---|---|
| Employee ID | NUMBER |
| Salary | NUMBER(10,2) |
| Employee Name | VARCHAR(100) |
| Email Address | VARCHAR(200) |
| Joining Date | DATE |
| Login Time | TIMESTAMP_LTZ |
| Store Opening Time | TIME |
| Active Status | BOOLEAN |
| JSON API Response | VARIANT |
| List of Skills | ARRAY |
| Customer JSON Object | OBJECT |
| AI Embedding | VECTOR |

### Practical Employee Table

```sql
CREATE OR REPLACE TABLE EMPLOYEES (
    EMPLOYEE_ID NUMBER(10,0),
    EMPLOYEE_NAME VARCHAR(100),
    EMAIL VARCHAR(200),
    AGE NUMBER(3,0),
    SALARY NUMBER(10,2),
    JOINING_DATE DATE,
    LOGIN_TIME TIMESTAMP_LTZ,
    IS_ACTIVE BOOLEAN,
    EMPLOYEE_DETAILS VARIANT
);
```

Check the table structure:

```sql
DESC TABLE EMPLOYEES;
```

---

# 13. Common Mistakes

1. Using VARCHAR for salary instead of NUMBER.
2. Using FLOAT when exact financial precision is required.
3. Confusing precision with scale.
4. Using VARCHAR to store dates instead of DATE.
5. Confusing TIMESTAMP_NTZ, TIMESTAMP_LTZ and TIMESTAMP_TZ.
6. Assuming BIGINT has a separate integer range in Snowflake.
7. Assuming CHAR automatically adds trailing spaces.
8. Treating NULL as FALSE.
9. Assuming VARIANT, OBJECT and ARRAY are interchangeable.

---

# 14. Interview Questions

**Q1. What is a data type?**

A data type defines the kind of values a column can store.

**Q2. What is the difference between NUMBER and FLOAT?**

NUMBER stores fixed-point values with defined precision and scale. FLOAT stores approximate floating-point values.

**Q3. What is precision?**

Precision is the total number of digits in a numeric value.

**Q4. What is scale?**

Scale is the number of digits after the decimal point.

**Q5. What is the difference between VARCHAR and CHAR?**

Both are aliases of VARCHAR in Snowflake. CHAR has a default length of 1 if no length is specified.

**Q6. What is VARIANT?**

VARIANT stores semi-structured data such as JSON.

**Q7. What is the difference between DATE and TIMESTAMP?**

DATE stores a calendar date. TIMESTAMP stores a date and time.

**Q8. What are the three timestamp variations?**

TIMESTAMP_NTZ, TIMESTAMP_LTZ and TIMESTAMP_TZ.

**Q9. What is BOOLEAN?**

BOOLEAN stores TRUE, FALSE or NULL.

**Q10. What is VECTOR used for?**

VECTOR is used to store numeric vectors, including AI embeddings.

---

# 15. Practice Exercises

Try these exercises in Snowflake.

### Exercise 1 — Basic Table

Create a table named STUDENTS with:

- STUDENT_ID — NUMBER
- STUDENT_NAME — VARCHAR(100)
- AGE — NUMBER
- MARKS — NUMBER(5,2)
- JOINING_DATE — DATE
- IS_ACTIVE — BOOLEAN

### Exercise 2 — Business Table

Create a table named SALES with:

- ORDER_ID
- CUSTOMER_NAME
- PRODUCT_NAME
- QUANTITY
- UNIT_PRICE
- ORDER_DATE
- PAYMENT_STATUS

Choose the correct data types yourself.

### Exercise 3 — Advanced Table

Create a table named API_CUSTOMERS with:

- CUSTOMER_ID
- CUSTOMER_DATA (JSON)
- CREATED_AT (timestamp)

Choose suitable Snowflake data types.

### Exercise 4 — Data Type Understanding

Answer these questions:

1. Why do we use NUMBER(10,2)?
2. Why is FLOAT not ideal for exact financial values?
3. When would you use VARIANT?
4. What is the difference between TIMESTAMP_NTZ and TIMESTAMP_TZ?
5. Why should dates not normally be stored as VARCHAR?

---

# 16. Quick Revision

- NUMBER → Fixed-point numbers.
- FLOAT → Approximate numbers.
- DECFLOAT → Decimal floating-point values.
- VARCHAR → Text.
- BINARY → Binary bytes.
- BOOLEAN → TRUE/FALSE/NULL.
- DATE → Calendar date.
- TIME → Time of day.
- TIMESTAMP → Date and time.
- VARIANT → Flexible semi-structured data.
- OBJECT → Key-value pairs.
- ARRAY → Ordered collection.
- GEOGRAPHY → Earth-based spatial data.
- GEOMETRY → Planar spatial data.
- VECTOR → Numeric vectors.

**Most important for Snowflake Data Engineering:** NUMBER, VARCHAR, DATE, TIMESTAMP, BOOLEAN, VARIANT, OBJECT and ARRAY.

---

## Official Snowflake Documentation

- [Snowflake Data Types Overview](https://docs.snowflake.com/en/sql-reference/data-types)
- [Numeric Data Types](https://docs.snowflake.com/en/sql-reference/data-types-numeric)
- [String and Binary Data Types](https://docs.snowflake.com/en/sql-reference/data-types-text)
- [Date and Time Data Types](https://docs.snowflake.com/en/sql-reference/data-types-datetime)
- [Summary of Data Types](https://docs.snowflake.com/en/sql-reference/intro-summary-data-types)
