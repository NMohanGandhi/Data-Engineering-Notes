
# Snowflake SQL – LIKE Operator (Pattern Matching)

## 1. What is Pattern Matching?

**Definition:** Pattern matching is a technique used to search for data based on a particular character or word pattern instead of matching the complete value.

**Simple explanation:**

Suppose an employee table contains:

| ID | NAME |
|---:|---|
| 1 | PRAVEEN |
| 2 | KUMAR |
| 3 | Praveen |
| 4 | Ram |
| 5 | praveen |

If we want only names starting with P, we can use pattern matching.

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME LIKE 'P%';
```

We use pattern matching in real projects to:
- Search customer names.
- Filter product names.
- Search file names.
- Identify unwanted records.
- Validate data.
- Clean inconsistent source data.

**Important:** String comparisons using Snowflake's default LIKE behaviour are case-sensitive. ILIKE is case-insensitive.

---

# 2. Sample Dataset

We will use the same dataset throughout these notes.

### Create Table

```sql
CREATE OR REPLACE TABLE EMPLOYEES
(
    ID INT,
    NAME VARCHAR(100)
);
```

### Insert Records

```sql
INSERT INTO EMPLOYEES (ID, NAME)
VALUES
(1, 'PRAVEEN'),
(2, 'KUMAR'),
(3, 'Praveen'),
(4, 'Ram'),
(5, 'praveen'),
(6, ' praveen'),
(7, 'pra vee n'),
(8, 'kumar Praveen');
```

### Display Records

```sql
SELECT *
FROM EMPLOYEES;
```

| ID | NAME |
|---:|---|
| 1 | PRAVEEN |
| 2 | KUMAR |
| 3 | Praveen |
| 4 | Ram |
| 5 | praveen |
| 6 | ` praveen` |
| 7 | `pra vee n` |
| 8 | `kumar Praveen` |

---

# 3. LIKE Operator

**Definition:** LIKE is used for case-sensitive pattern matching.

**Simple explanation:** LIKE checks whether a column value matches the pattern we specify.

### Syntax

```sql
SELECT *
FROM table_name
WHERE column_name LIKE 'pattern';
```

## 3.1 Two Important Wildcards

| Wildcard | Meaning | Example |
|---|---|---|
| `%` | Zero or more characters | `P%` |
| `_` | Exactly one character | `P_` |

### Easy Analogy

- `%` = Empty bag. It can contain zero, one or many characters.
- `_` = One empty seat. Exactly one character must occupy it.

## 3.2 Understanding Different Patterns

| Pattern | Meaning |
|---|---|
| `'P%'` | P is mandatory at the beginning |
| `'%R'` | R is mandatory at the end |
| `'%A%'` | A must be present anywhere |
| `'P%N'` | P at the beginning and N at the end |
| `'P___'` | P followed by exactly three characters |
| `'_____'` | Exactly five characters |
| `'_A%'` | Second character must be A |
| `'%A_'` | A must be present, followed by exactly one character at the end |

**Remember:** Characters represented by `%` are optional. Characters represented by `_` are compulsory.

## 3.3 Practical Queries

### Names starting with P

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME LIKE 'P%';
```

Expected ID: 1, 3.

### Names ending with R

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME LIKE '%R';
```

Expected ID: 2.

### Names containing PRAVEEN

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME LIKE '%PRAVEEN%';
```

Expected ID: 1, 8.

### Names starting with P and ending with N

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME LIKE 'P%N';
```

Expected ID: 1.

### Names with exactly five characters

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME LIKE '_____';
```

There are five underscores, so five characters are compulsory.

---

# 4. NOT LIKE Operator

**Definition:** NOT LIKE retrieves records that do not match the specified pattern.

**Simple explanation:**

- LIKE = Find matching records.
- NOT LIKE = Find records that do not match.

### Syntax

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME NOT LIKE 'pattern';
```

### Example: Names not containing PRAVEEN

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME NOT LIKE '%PRAVEEN%';
```

Expected ID: 2, 3, 4, 5, 6, 7.

This is case-sensitive, so lowercase and mixed-case occurrences are not excluded.

To include NULL values, use:

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME NOT LIKE '%PRAVEEN%'
   OR NAME IS NULL;
```

---

# 5. ILIKE Operator

**Definition:** ILIKE performs case-insensitive pattern matching.

**Simple explanation:**

It treats uppercase and lowercase letters as equivalent for matching.

For example:

- PRAVEEN
- Praveen
- praveen

All three can match the same ILIKE pattern.

### Syntax

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME ILIKE 'pattern';
```

### Example 1: Find PRAVEEN regardless of case

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME ILIKE 'PRAVEEN';
```

Expected ID: 1, 3, 5.

### Example 2: Names starting with P

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME ILIKE 'P%';
```

Expected ID: 1, 3, 5, 7.

### Example 3: Names containing PRAVEEN

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME ILIKE '%PRAVEEN%';
```

Expected ID: 1, 3, 5, 6, 8.

**Important:** ILIKE ignores case, not spaces. ID 6 has a leading space, so it does not match the exact pattern `PRAVEEN`.

---

# 6. NOT ILIKE Operator

**Definition:** NOT ILIKE excludes matching records regardless of uppercase and lowercase.

### Example: Names not containing PRAVEEN

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME NOT ILIKE '%PRAVEEN%';
```

Expected ID: 2, 4, 7.

NULL is excluded because comparisons with NULL produce UNKNOWN.

To include NULL:

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME NOT ILIKE '%PRAVEEN%'
   OR NAME IS NULL;
```

---

# 7. LIKE vs ILIKE vs NOT LIKE vs NOT ILIKE

| Operator | Purpose |
|---|---|
| LIKE | Case-sensitive matching |
| NOT LIKE | Excludes case-sensitive matches |
| ILIKE | Case-insensitive matching |
| NOT ILIKE | Excludes case-insensitive matches |

---

# 8. SUBSTR() Function

**Definition:** SUBSTR extracts characters from a string using a specified starting position and length.

**Simple explanation:**

Suppose we have:

```text
PRAVEEN
```

| Character | Position |
|---|---:|
| P | 1 |
| R | 2 |
| A | 3 |
| V | 4 |
| E | 5 |
| E | 6 |
| N | 7 |

SUBSTR helps us extract characters from these positions.

### Syntax

```sql
SUBSTR(string, start_position, length);
```

| Argument | Meaning |
|---|---|
| string | Original column or value |
| start_position | Position from where extraction starts |
| length | Number of characters to extract |

### Examples

```sql
-- First character
SELECT SUBSTR('PRAVEEN', 1, 1);
```

Output: P

```sql
-- First three characters
SELECT SUBSTR('PRAVEEN', 1, 3);
```

Output: PRA

```sql
-- Second character
SELECT SUBSTR('PRAVEEN', 2, 1);
```

Output: R

```sql
-- Last character
SELECT SUBSTR('PRAVEEN', -1, 1);
```

Output: N

**Remember:**
- Positions start from 1.
- Negative positions count from the end.
- Length is optional.

---

# 9. Solve the Same Problems Using LIKE and SUBSTR

This is the most important practical section.

## Task 1: Names Starting with P

**Method 1 – LIKE**

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME ILIKE 'P%';
```

**Method 2 – SUBSTR**

```sql
SELECT *
FROM EMPLOYEES
WHERE UPPER(SUBSTR(NAME, 1, 1)) = 'P';
```

**Logic:**

- LIKE: P must be the first character.
- SUBSTR: Extract the first character and compare it with P.

## Task 2: Names Ending with R

**Method 1 – LIKE**

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME ILIKE '%R';
```

**Method 2 – SUBSTR**

```sql
SELECT *
FROM EMPLOYEES
WHERE UPPER(SUBSTR(NAME, -1, 1)) = 'R';
```

**Logic:** Extract the last character and check whether it is R.

## Task 3: Names Containing PRAVEEN

**Method 1 – LIKE**

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME ILIKE '%PRAVEEN%';
```

**Alternative – POSITION**

```sql
SELECT *
FROM EMPLOYEES
WHERE POSITION('PRAVEEN', UPPER(NAME)) > 0;
```

**Logic:** Find PRAVEEN anywhere inside the name.

SUBSTR is not the best choice for this requirement because the word can start at different positions.

## Task 4: Names Starting with P and Ending with R

**Method 1 – LIKE**

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME ILIKE 'P%R';
```

**Method 2 – SUBSTR**

```sql
SELECT *
FROM EMPLOYEES
WHERE UPPER(SUBSTR(NAME, 1, 1)) = 'P'
  AND UPPER(SUBSTR(NAME, -1, 1)) = 'R';
```

**Logic:** Both the first and last characters must satisfy the conditions.

## Task 5: Names with Exactly Five Characters

**Method 1 – LIKE**

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME LIKE '_____';
```

**Method 2 – LENGTH**

```sql
SELECT *
FROM EMPLOYEES
WHERE LENGTH(NAME) = 5;
```

LENGTH is the better alternative when the requirement is simply to count characters.

## Task 6: Second Character Must Be A

**Method 1 – LIKE**

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME ILIKE '_A%';
```

**Method 2 – SUBSTR**

```sql
SELECT *
FROM EMPLOYEES
WHERE UPPER(SUBSTR(NAME, 2, 1)) = 'A';
```

**Logic:** Extract the second character and compare it with A.

## Task 7: Names Starting with R and Total Length Exactly Four

**Method 1 – LIKE**

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME ILIKE 'R___';
```

**Method 2 – SUBSTR and LENGTH**

```sql
SELECT *
FROM EMPLOYEES
WHERE UPPER(SUBSTR(NAME, 1, 1)) = 'R'
  AND LENGTH(NAME) = 4;
```

**Logic:**
- First character must be R.
- Total number of characters must be four.

---

# 10. LOWER(), UPPER(), TRIM() and REPLACE()

These are important in real-time data-cleaning projects.

## 10.1 LOWER()

**Definition:** Converts a string into lowercase.

```sql
SELECT LOWER('PRAVEEN');
```

Output: `praveen`

Practical query:

```sql
SELECT *
FROM EMPLOYEES
WHERE LOWER(NAME) = 'praveen';
```

## 10.2 UPPER()

**Definition:** Converts a string into uppercase.

```sql
SELECT UPPER('praveen');
```

Output: `PRAVEEN`

Practical query:

```sql
SELECT *
FROM EMPLOYEES
WHERE UPPER(NAME) = 'PRAVEEN';
```

## 10.3 TRIM()

**Definition:** Removes spaces from the beginning and end of a string by default.

```sql
SELECT TRIM('  PRAVEEN  ');
```

Output: `PRAVEEN`

Practical query:

```sql
SELECT *
FROM EMPLOYEES
WHERE TRIM(NAME) ILIKE 'PRAVEEN';
```

**Important:** TRIM does not remove spaces between characters.

## 10.4 REPLACE()

**Definition:** Replaces a specified substring with another value.

Syntax:

```sql
REPLACE(subject, pattern, replacement);
```

Example:

```sql
SELECT REPLACE('pra vee n', ' ', '');
```

Output: `praveen`

Here, we replaced spaces with an empty string.

---

# 11. Your Five Praveen Sir Practical Tasks

These are based on the first practical dataset in your uploaded notes.

## Task 1: Extract Only PRAVEEN (ID 1)

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME = 'PRAVEEN';
```

Expected ID: 1.

## Task 2: Extract Only praveen (ID 5)

```sql
SELECT *
FROM EMPLOYEES
WHERE NAME = 'praveen';
```

Expected ID: 5.

## Task 3: Extract Praveen Regardless of Case or Extra Spaces

```sql
SELECT *
FROM EMPLOYEES
WHERE LOWER(REPLACE(TRIM(NAME), ' ', '')) = 'praveen';
```

Expected IDs: 1, 3, 5, 6, 7.

**Logic:**

1. TRIM removes leading and trailing spaces.
2. REPLACE removes internal spaces.
3. LOWER converts the result to lowercase.
4. `=` compares the cleaned name with praveen.

## Task 4: Wherever Praveen Is Present, Extract All Matching Records

```sql
SELECT *
FROM EMPLOYEES
WHERE LOWER(NAME) LIKE '%praveen%';
```

Expected IDs: 1, 3, 5, 6, 8.

This finds PRAVEEN anywhere, regardless of case.

To also recognize `pra vee n` as PRAVEEN:

```sql
SELECT *
FROM EMPLOYEES
WHERE LOWER(REPLACE(NAME, ' ', '')) LIKE '%praveen%';
```

Expected IDs: 1, 3, 5, 6, 7, 8.

## Task 5: Extract Remaining Records That Do Not Contain Praveen

```sql
SELECT *
FROM EMPLOYEES
WHERE LOWER(REPLACE(NAME, ' ', ''))
      NOT LIKE '%praveen%';
```

Expected IDs: 2, 4.

NULL values, if present, need separate handling.

---

# 12. Second Practical Dataset – EMP1

This is from your Praveen Sir notes.

### Create Table

```sql
CREATE OR REPLACE TABLE EMP1
(
    NAME VARCHAR(50)
);
```

### Insert Records

```sql
INSERT INTO EMP1 (NAME)
VALUES
('Praveen'),
('Raijuu'),
('Siva Kumar'),
('Rama');
```

### Display Records

```sql
SELECT *
FROM EMP1;
```

| NAME |
|---|
| Praveen |
| Raijuu |
| Siva Kumar |
| Rama |

## Question 1: Names Starting with S and Ending with R

**Method 1 – LIKE**

```sql
SELECT *
FROM EMP1
WHERE UPPER(NAME) LIKE 'S%R';
```

**Method 2 – SUBSTR**

```sql
SELECT *
FROM EMP1
WHERE UPPER(SUBSTR(NAME, 1, 1)) = 'S'
  AND UPPER(SUBSTR(NAME, -1, 1)) = 'R';
```

Expected output:

| NAME |
|---|
| Siva Kumar |

## Question 2: Second Character Must Be A

**Method 1 – LIKE**

```sql
SELECT *
FROM EMP1
WHERE NAME ILIKE '_A%';
```

**Method 2 – SUBSTR**

```sql
SELECT *
FROM EMP1
WHERE UPPER(SUBSTR(NAME, 2, 1)) = 'A';
```

Expected output:

| NAME |
|---|
| Raijuu |
| Rama |

## Question 3: Starting with R and Total Length Must Be Four

**Method 1 – LIKE**

```sql
SELECT *
FROM EMP1
WHERE NAME ILIKE 'R___';
```

**Method 2 – SUBSTR and LENGTH**

```sql
SELECT *
FROM EMP1
WHERE UPPER(SUBSTR(NAME, 1, 1)) = 'R'
  AND LENGTH(NAME) = 4;
```

Expected output:

| NAME |
|---|
| Rama |

---

# 13. Real-Time Examples – Flipkart and Amazon

These examples show how pattern matching can be used in actual data projects.

## Example 1: Flipkart – Find Mobile Products

Imagine a product table:

| PRODUCT_ID | PRODUCT_NAME |
|---:|---|
| 101 | Samsung Mobile |
| 102 | Apple iPhone |
| 103 | Dell Laptop |
| 104 | Redmi Mobile |

Find mobile products:

```sql
SELECT *
FROM PRODUCTS
WHERE PRODUCT_NAME ILIKE '%MOBILE%';
```

Expected:
- Samsung Mobile
- Redmi Mobile

## Example 2: Amazon – Find Products Starting with Samsung

```sql
SELECT *
FROM PRODUCTS
WHERE PRODUCT_NAME ILIKE 'SAMSUNG%';
```

This retrieves products whose names begin with Samsung.

## Example 3: Amazon – Search Products Containing iPhone

```sql
SELECT *
FROM PRODUCTS
WHERE PRODUCT_NAME ILIKE '%IPHONE%';
```

## Example 4: Jio – Search Applications

Imagine application names:

| APP_NAME |
|---|
| AJIO |
| JioMart |
| MyJio |
| JioCinema |

Find applications starting with Jio:

```sql
SELECT *
FROM APPLICATIONS
WHERE APP_NAME ILIKE 'JIO%';
```

Find applications containing Jio:

```sql
SELECT *
FROM APPLICATIONS
WHERE APP_NAME ILIKE '%JIO%';
```

## Example 5: Data Engineering – Find Customer Names with Extra Spaces

```sql
SELECT *
FROM CUSTOMERS
WHERE CUSTOMER_NAME <> TRIM(CUSTOMER_NAME);
```

This identifies leading or trailing spaces.

## Example 6: Data Engineering – Find Files Starting with CUSTOMER

```sql
SELECT *
FROM FILE_METADATA
WHERE FILE_NAME ILIKE 'CUSTOMER%';
```

Useful when filtering incoming source file names.

---

# 14. SHOW TABLES with LIKE

Snowflake also supports LIKE when listing database objects.

### Syntax

```sql
SHOW TABLES LIKE 'pattern';
```

Example:

```sql
SHOW TABLES LIKE 'EMP%';
```

This lists table names matching the specified pattern.

```sql
SHOW TABLES LIKE '%EMP';
```

This lists table names ending with EMP.

Remember: SHOW TABLES is a metadata command, not a SELECT query.

---

# 15. Important Differences for Interviews

| Function / Operator | Purpose |
|---|---|
| LIKE | Case-sensitive pattern matching |
| ILIKE | Case-insensitive pattern matching |
| NOT LIKE | Excludes matching patterns |
| NOT ILIKE | Excludes matching patterns regardless of case |
| SUBSTR | Extracts characters |
| POSITION | Finds substring position |
| LEFT | Extracts from the beginning |
| RIGHT | Extracts from the end |
| LENGTH | Counts characters |
| LOWER | Converts to lowercase |
| UPPER | Converts to uppercase |
| TRIM | Removes outer spaces |
| REPLACE | Replaces or removes specified text |

## LIKE vs SUBSTR

**LIKE:** Best for searching patterns.

**SUBSTR:** Best for checking characters at specific positions.

Example:

```sql
-- LIKE
WHERE NAME LIKE 'P%';

-- SUBSTR
WHERE SUBSTR(NAME, 1, 1) = 'P';
```

Both can solve the same starting-character requirement.

For fixed-length requirements, use LENGTH with SUBSTR.

---

# 16. Practical Interview Questions

**Q1. What is LIKE?**

LIKE is used to match string values against a specified pattern.

**Q2. What is the difference between % and _?**

% represents zero or more characters. _ represents exactly one character.

**Q3. What is the difference between LIKE and ILIKE?**

LIKE is case-sensitive by default. ILIKE is case-insensitive.

**Q4. How do you find names starting with P?**

```sql
WHERE NAME LIKE 'P%';
```

**Q5. How do you find names ending with R?**

```sql
WHERE NAME LIKE '%R';
```

**Q6. How do you find names whose second character is A?**

```sql
WHERE NAME LIKE '_A%';
```

**Q7. How do you find names with exactly four characters starting with R?**

```sql
WHERE NAME LIKE 'R___';
```

**Q8. What is the difference between TRIM and REPLACE?**

TRIM removes specified characters from the beginning and end. REPLACE can remove or replace text throughout a string.

**Q9. How do you find PRAVEEN regardless of case and spaces?**

```sql
WHERE LOWER(REPLACE(TRIM(NAME), ' ', '')) = 'praveen';
```

**Q10. What is the difference between LIKE and SUBSTR?**

LIKE matches a pattern. SUBSTR extracts characters from specified positions.

**Q11. Does ILIKE remove spaces?**

No. It only handles case-insensitive matching.

**Q12. Does TRIM remove spaces between characters?**

No. REPLACE is used for that.

---

# 17. Practice Questions

Try these yourself before checking the answers.

1. Find names starting with A.
2. Find names ending with R.
3. Find names containing RAM.
4. Find names whose second character is A.
5. Find names starting with R and having four characters.
6. Find names starting with S and ending with R.
7. Find names containing PRAVEEN regardless of case.
8. Find names not containing PRAVEEN.
9. Find names with exactly six characters.
10. Find names containing unwanted spaces.
11. Find names starting with P using SUBSTR.
12. Find names ending with R using SUBSTR.
13. Find names whose third character is A using SUBSTR.
14. Remove internal and external spaces from employee names.
15. Find products containing MOBILE regardless of case.

---

# 18. Quick Revision Sheet

| Pattern / Function | Meaning |
|---|---|
| `LIKE 'P%'` | Starts with P |
| `LIKE '%R'` | Ends with R |
| `LIKE '%A%'` | Contains A |
| `LIKE 'P%N'` | Starts with P and ends with N |
| `LIKE 'R___'` | Starts with R, exactly four characters |
| `LIKE '_A%'` | Second character is A |
| `LIKE '_____'` | Exactly five characters |
| `SUBSTR(NAME,1,1)` | First character |
| `SUBSTR(NAME,2,1)` | Second character |
| `SUBSTR(NAME,-1,1)` | Last character |
| `LENGTH(NAME)` | Total character count |
| `LOWER(NAME)` | Lowercase |
| `UPPER(NAME)` | Uppercase |
| `TRIM(NAME)` | Remove outer spaces |
| `REPLACE(NAME,' ','')` | Remove ordinary spaces throughout |

## Most Important Concepts to Master

1. LIKE and NOT LIKE.
2. ILIKE and NOT ILIKE.
3. Percentage (%) and underscore (_).
4. SUBSTR and LENGTH.
5. LOWER and UPPER.
6. TRIM and REPLACE.
7. Solving the same filtering requirement using LIKE and SUBSTR.

**End of Notes**
