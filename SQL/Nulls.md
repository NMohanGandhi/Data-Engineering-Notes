# NULL HANDLING IN SNOWFLAKE SQL — ZERO TO HERO

**Topic:** NULL Concepts, NULL Population, NULL Comparisons, NULL Handling, NULL Replacement and NULL Filling.

---

# 1. WHAT IS NULL?

NULL represents a missing, unknown, unavailable, unassigned or inapplicable value.

### What does NULL mean?

- NOTHING — No known value.
- UNDEFINED — Value is not defined.
- UNASSIGNED VALUE — No value has been assigned.
- UNKNOWN VALUE — Actual value is unknown.
- NO VALUE — No known value is available.

### NULL is NOT the same as:

| Value | Meaning |
|---|---|
| NULL | Missing or unknown value |
| 0 | Numeric zero |
| '' | Empty string |
| 'NULL' | String containing NULL |
| ' ' | Blank space |

**Example:**

| EMP_ID | EMP_NAME | SALARY | PHONE |
|---|---|---:|---|
| 1 | Arun | 30000 | 9876543210 |
| 2 | Praveen | NULL | 9876543211 |
| 3 | Raj | 40000 | NULL |

Here, we don't know the salary of employee 2 and phone number of employee 3.

**Remember:** NULL does not mean zero or an empty string. It represents a missing or unknown value.

---

# 2. HOW ARE NULL VALUES POPULATED IN A TABLE?

There are four common ways NULL values are populated.

## 2.1 Ignoring columns during INSERT

Suppose EMPLOYEE contains 10 columns.

But we insert values into only 3 columns.

```sql
INSERT INTO EMPLOYEE (EMP_ID, EMP_NAME, GENDER)
VALUES (5, 'PP', 'M');
```

What happens?

- 3 columns receive the supplied values.
- Remaining 7 columns receive their default values.
- If no default is specified and NULL is allowed, those columns receive NULL.

**Important:** Ignored columns do not always receive NULL. Default values and NOT NULL constraints matter.

## 2.2 Explicitly inserting NULL

We can explicitly mention NULL while inserting records.

```sql
INSERT INTO EMPLOYEE (EMP_ID, EMP_NAME, GENDER)
VALUES (8, 'PR', NULL);
```

Here, GENDER receives NULL.

## 2.3 Updating an existing column

We can update an existing column with NULL.

```sql
UPDATE EMPLOYEE
SET DOB = NULL
WHERE EMP_ID = 5;
```

This updates DOB to NULL only for employee 5.

**Without WHERE:**

```sql
UPDATE EMPLOYEE
SET DOB = NULL;
```

This updates DOB to NULL for ALL employees.

Be careful while executing UPDATE without WHERE.

## 2.4 Adding a new column using ALTER

```sql
ALTER TABLE EMPLOYEE
ADD COUNTRY VARCHAR(50);
```

Existing records receive NULL in COUNTRY if no default is specified.

---

# 3. WHY DO WE NEED TO HANDLE NULLS?

Suppose we have the following employee data:

| EMP_ID | EMP_NAME | SALARY |
|---|---|---:|
| 1 | Arun | 30000 |
| 2 | Raj | NULL |
| 3 | Kumar | 40000 |

If we perform salary calculations without handling NULL, the result can become NULL.

We handle NULL values for the following reasons:

1. To avoid missing calculation results.
2. To display meaningful values in reports.
3. To replace missing salary with zero when appropriate.
4. To display No Phone instead of NULL.
5. To perform business calculations.
6. To identify records with missing information.
7. To combine multiple columns without losing information.
8. To prepare clean data for reporting and analytics.

---

# 4. NULL BEHAVIOUR IN SQL OPERATIONS

## 4.1 Arithmetic operations

Whenever we perform arithmetic operations involving NULL, the result is generally NULL.

```sql
SELECT 10 + 20 + NULL;

SELECT 2 * 3 * NULL;

SELECT 10 - NULL;

SELECT 100 / NULL;

SELECT 0 * 2 * NULL;
```

Result: NULL for all expressions.

### Why?

SQL cannot calculate a complete result when one of the required values is unknown.

## 4.2 String concatenation

In Snowflake, CONCAT and || return NULL if any input is NULL.

```sql
SELECT 'P' || 'R' || NULL;

SELECT CONCAT('SREE', 'RAM', NULL);
```

Result: NULL.

### How to handle NULL during concatenation?

```sql
SELECT
    COALESCE('SREE', '') ||
    COALESCE(NULL, '') ||
    COALESCE('RAM', '') AS FULL_NAME;
```

Output:

```text
SREERAM
```

## 4.3 Difference between NULL and 'NULL'

```sql
SELECT NULL;       -- Actual NULL

SELECT 'NULL';     -- String value

SELECT 0;          -- Numeric zero

SELECT '';         -- Empty string
```

These are different values.

---

# 5. NULL COMPARISONS — THREE-VALUED LOGIC

## 5.1 What is three-valued logic?

Normally, we think SQL has two results:

- TRUE
- FALSE

But SQL has three logical outcomes.

| Result | Meaning |
|---|---|
| TRUE | Condition is correct |
| FALSE | Condition is incorrect |
| UNKNOWN | Cannot determine the answer |

This is called THREE-VALUED LOGIC.

**Important Snowflake point:**

When a Boolean expression evaluates to UNKNOWN, Snowflake displays the result as NULL.

Therefore:

- Logical result = UNKNOWN.
- Displayed result = NULL.

## 5.2 NULL comparison examples

```sql
SELECT NULL = NULL;

SELECT 1 = NULL;

SELECT 2 <> NULL;

SELECT NULL <> NULL;
```

All four expressions return UNKNOWN.

| Expression | Logical result | Display |
|---|---|---|
| NULL = NULL | UNKNOWN | NULL |
| 1 = NULL | UNKNOWN | NULL |
| 2 <> NULL | UNKNOWN | NULL |
| NULL <> NULL | UNKNOWN | NULL |

### Why does NULL = NULL return UNKNOWN?

Imagine two students.

Student A's age = Unknown.

Student B's age = Unknown.

Can we confirm that both ages are equal?

No. We don't know their actual ages.

SQL follows the same logic.

Therefore, NULL = NULL returns UNKNOWN.

## 5.3 Normal comparison examples

```sql
SELECT 10 = 10;      -- TRUE

SELECT 10 = 20;      -- FALSE

SELECT 20 <> 10;     -- TRUE

SELECT 20 <> 20;     -- FALSE
```

## 5.4 Difference between = NULL and IS NULL

**Incorrect:**

```sql
SELECT *
FROM EMPLOYEE
WHERE PHONE = NULL;
```

Why incorrect?

Because PHONE = NULL evaluates to UNKNOWN when checking a NULL value.

**Correct:**

```sql
SELECT *
FROM EMPLOYEE
WHERE PHONE IS NULL;
```

Find NOT NULL values:

```sql
SELECT *
FROM EMPLOYEE
WHERE PHONE IS NOT NULL;
```

### Understand the difference

```sql
SELECT NULL IS NULL;       -- TRUE

SELECT NULL IS NOT NULL;   -- FALSE
```

| Expression | Result |
|---|---|
| NULL = NULL | UNKNOWN |
| NULL <> NULL | UNKNOWN |
| NULL IS NULL | TRUE |
| NULL IS NOT NULL | FALSE |

**Remember:**

- `= NULL` → UNKNOWN
- `<> NULL` → UNKNOWN
- `IS NULL` → Checks NULL
- `IS NOT NULL` → Checks NOT NULL

Never use = NULL or <> NULL to identify NULL records.

---

# 6. HOW WHERE CLAUSE HANDLES NULL

This is very important for interviews.

WHERE selects only rows where the condition evaluates to TRUE.

- TRUE → Row is selected.
- FALSE → Row is rejected.
- UNKNOWN → Row is also rejected.

### Example

```sql
SELECT *
FROM EMPLOYEE
WHERE SALARY = NULL;
```

Result: No NULL salary records are selected.

Why?

Because the condition returns UNKNOWN, not TRUE.

### Example using normal conditions

```sql
SELECT * FROM DUAL WHERE 1 = 1;

SELECT * FROM DUAL WHERE 1 = 2;

SELECT * FROM DUAL WHERE 1 <> 2;
```

| Condition | Result | Rows returned |
|---|---|---:|
| 1 = 1 | TRUE | 1 |
| 1 = 2 | FALSE | 0 |
| 1 <> 2 | TRUE | 1 |

### NULL comparison using WHERE

```sql
SELECT * FROM DUAL WHERE NULL = NULL;

SELECT * FROM DUAL WHERE NULL <> NULL;

SELECT * FROM DUAL WHERE NULL != NULL;

SELECT * FROM DUAL WHERE NULL IS NULL;

SELECT * FROM DUAL WHERE NULL IS NOT NULL;

SELECT * FROM DUAL WHERE NULL = 0;

SELECT * FROM DUAL WHERE NULL = '';
```

| Condition | Logical result | Rows returned |
|---|---|---:|
| NULL = NULL | UNKNOWN | 0 |
| NULL <> NULL | UNKNOWN | 0 |
| NULL != NULL | UNKNOWN | 0 |
| NULL IS NULL | TRUE | 1 |
| NULL IS NOT NULL | FALSE | 0 |
| NULL = 0 | UNKNOWN | 0 |
| NULL = '' | UNKNOWN | 0 |

**Note:** DUAL is used in your teacher's examples. For ordinary Snowflake expression testing, you can also execute SELECT statements without FROM.

---

# 7. NVL() — TWO ARGUMENTS

## 7.1 What is NVL?

NVL checks the first expression.

- If the first expression is NOT NULL, it returns the first expression.
- If the first expression is NULL, it returns the second expression.

### Syntax

```sql
NVL(EXPR1, EXPR2)
```

Think like this:

First check EXPR1.

If a value is available, return it.

Otherwise, return EXPR2.

### Examples

```sql
SELECT
    NVL(1, 2),
    NVL(NULL, 2),
    NVL(NULL, NULL),
    NVL(0, NULL);
```

| Expression | Result |
|---|---|
| NVL(1,2) | 1 |
| NVL(NULL,2) | 2 |
| NVL(NULL,NULL) | NULL |
| NVL(0,NULL) | 0 |

### Practical example

```sql
SELECT
    SALARY,
    NVL(SALARY, 0) AS UPDATED_SALARY
FROM EMPLOYEE;
```

If SALARY is NULL, output will be 0.

**Remember:** NVL accepts exactly 2 arguments.

### Incorrect

```sql
SELECT NVL(NULL, NULL, 3);
```

This produces an error because NVL expects two arguments.

---

# 8. COALESCE() — N ARGUMENTS

## 8.1 What is COALESCE?

COALESCE checks multiple expressions from LEFT TO RIGHT.

It returns the FIRST NON-NULL value.

If all expressions are NULL, it returns NULL.

### Syntax

```sql
COALESCE(EXPR1, EXPR2, EXPR3, ..., EXPRN)
```

### Real-life example

Imagine you have three phone numbers:

1. Personal phone.
2. Office phone.
3. Alternative phone.

If personal phone is NULL, check office phone.

If office phone is also NULL, check alternative phone.

Return the first available phone number.

### Examples

```sql
SELECT
    COALESCE(1, 2, 3, 4),
    COALESCE(NULL, 2, 3, 4),
    COALESCE(NULL, NULL, 3, 4),
    COALESCE(NULL, NULL, NULL);
```

| Expression | Result |
|---|---|
| COALESCE(1,2,3,4) | 1 |
| COALESCE(NULL,2,3,4) | 2 |
| COALESCE(NULL,NULL,3,4) | 3 |
| COALESCE(NULL,NULL,NULL) | NULL |

### Practical example

```sql
SELECT
    EMP_ID,
    COALESCE(FIRST_NAME, MIDDLE_NAME, LAST_NAME) AS EMP_NAME
FROM EMPLOYEE;
```

It returns the first available name.

### Difference between NVL and COALESCE

| NVL | COALESCE |
|---|---|
| Exactly 2 arguments | 2 or more arguments |
| Checks two expressions | Checks multiple expressions |
| Returns first non-NULL of two | Returns first non-NULL of N |

Both can handle NULL values.

---

# 9. NVL2() — THREE ARGUMENTS

## 9.1 What is NVL2?

NVL2 checks whether the first expression is NULL or NOT NULL.

There are two possibilities:

- First expression is NOT NULL → Return second expression.
- First expression is NULL → Return third expression.

### Syntax

```sql
NVL2(EXPR1, EXPR2, EXPR3)
```

| Argument | Meaning |
|---|---|
| EXPR1 | Value to check |
| EXPR2 | Result when EXPR1 is NOT NULL |
| EXPR3 | Result when EXPR1 is NULL |

### Examples

```sql
SELECT
    NVL2(1, 2, 3),
    NVL2(NULL, 2, 3),
    NVL2(1, NULL, 3),
    NVL2(1, NULL, NULL),
    NVL2(NULL, NULL, NULL),
    NVL2(NULL, 10, 100);
```

| Expression | Result |
|---|---|
| NVL2(1,2,3) | 2 |
| NVL2(NULL,2,3) | 3 |
| NVL2(1,NULL,3) | NULL |
| NVL2(1,NULL,NULL) | NULL |
| NVL2(NULL,NULL,NULL) | NULL |
| NVL2(NULL,10,100) | 100 |

### Practical example

```sql
SELECT
    PHONE,
    NVL2(PHONE, 'Available', 'Not Available') AS PHONE_STATUS
FROM EMPLOYEE;
```

If PHONE has a value → Available.

If PHONE is NULL → Not Available.

### Mask phone numbers

```sql
SELECT
    PHONE,
    NVL2(
        PHONE,
        SUBSTR(TO_VARCHAR(PHONE), 1, 4) || 'XXXXXX',
        'No Phone'
    ) AS MASKED_PHONE
FROM EMPLOYEE;
```

---

# 10. CASE — CONDITIONAL LOGIC

## 10.1 What is CASE?

CASE is used when we want SQL to make decisions based on conditions.

Think about CASE like IF, ELSE IF and ELSE in programming languages.

### Real-life example

Suppose a teacher gives marks:

- Marks >= 90 → Excellent.
- Marks >= 75 → Good.
- Marks >= 50 → Average.
- Otherwise → Fail.

We can implement these decisions using CASE.

### Syntax

```sql
CASE
    WHEN CONDITION1 THEN RESULT1
    WHEN CONDITION2 THEN RESULT2
    WHEN CONDITION3 THEN RESULT3
    ELSE DEFAULT_RESULT
END
```

### Understand each keyword

| Keyword | Meaning |
|---|---|
| CASE | Start checking conditions |
| WHEN | Check a condition |
| THEN | Return this result if condition is TRUE |
| ELSE | Return default result if no condition matches |
| END | Finish CASE |

## 10.2 CASE practical example — Student marks

Input:

| STUDENT_NAME | MARKS |
|---|---:|
| Arun | 95 |
| Raj | 80 |
| Kumar | 60 |
| Ravi | 30 |

SQL:

```sql
SELECT
    STUDENT_NAME,
    MARKS,
    CASE
        WHEN MARKS >= 90 THEN 'Excellent'
        WHEN MARKS >= 75 THEN 'Good'
        WHEN MARKS >= 50 THEN 'Average'
        ELSE 'Fail'
    END AS RESULT
FROM STUDENT;
```

Expected output:

| STUDENT_NAME | MARKS | RESULT |
|---|---:|---|
| Arun | 95 | Excellent |
| Raj | 80 | Good |
| Kumar | 60 | Average |
| Ravi | 30 | Fail |

### How does SQL execute?

For Arun:

1. Check MARKS >= 90.
2. 95 >= 90 is TRUE.
3. Return Excellent.
4. Stop checking further conditions.

For Raj:

1. Check MARKS >= 90 → FALSE.
2. Check MARKS >= 75 → TRUE.
3. Return Good.

**Important:** CASE checks conditions from TOP TO BOTTOM and returns the first matching result.

## 10.3 CASE for NULL handling

Input:

| EMP_ID | EMP_NAME | SALARY |
|---|---|---:|
| 1 | Arun | 30000 |
| 2 | Raj | NULL |
| 3 | Kumar | 0 |
| 4 | Ravi | 50000 |

Requirement:

- NULL salary → No Salary.
- Zero salary → Zero Salary.
- Otherwise → Salary Available.

```sql
SELECT
    EMP_ID,
    EMP_NAME,
    SALARY,
    CASE
        WHEN SALARY IS NULL THEN 'No Salary'
        WHEN SALARY = 0 THEN 'Zero Salary'
        ELSE 'Salary Available'
    END AS SALARY_STATUS
FROM EMPLOYEE;
```

Expected output:

| EMP_ID | SALARY | SALARY_STATUS |
|---|---:|---|
| 1 | 30000 | Salary Available |
| 2 | NULL | No Salary |
| 3 | 0 | Zero Salary |
| 4 | 50000 | Salary Available |

**Important:** Always use IS NULL to check NULL inside CASE.

Incorrect:

```sql
WHEN SALARY = NULL THEN 'No Salary'
```

Correct:

```sql
WHEN SALARY IS NULL THEN 'No Salary'
```

## 10.4 CASE without ELSE

ELSE is optional.

```sql
SELECT
    EMP_ID,
    CASE
        WHEN SALARY >= 30000 THEN 'Good Salary'
    END AS SALARY_STATUS
FROM EMPLOYEE;
```

If no condition matches, CASE returns NULL.

## 10.5 Two types of CASE

Snowflake supports two types of CASE.

### Type 1: Searched CASE

Here, we write complete conditions after WHEN.

```sql
CASE
    WHEN SALARY IS NULL THEN 'No Salary'
    WHEN SALARY = 0 THEN 'Zero Salary'
    WHEN SALARY >= 50000 THEN 'High Salary'
    ELSE 'Normal Salary'
END
```

Use this when we have:

- Greater than or less than conditions.
- NULL conditions.
- AND / OR conditions.
- Multiple business conditions.

Example:

```sql
SELECT
    EMP_NAME,
    CASE
        WHEN SALARY >= 30000 AND GENDER = 'M'
            THEN 'Male High Salary'
        WHEN SALARY IS NULL
            THEN 'Salary Missing'
        ELSE 'Other'
    END AS RESULT
FROM EMPLOYEE;
```

### Type 2: Simple CASE

Here, we compare one expression against different values.

```sql
CASE GENDER
    WHEN 'M' THEN 'Male'
    WHEN 'F' THEN 'Female'
    ELSE 'Other'
END
```

Complete example:

```sql
SELECT
    EMP_NAME,
    GENDER,
    CASE GENDER
        WHEN 'M' THEN 'Male'
        WHEN 'F' THEN 'Female'
        ELSE 'Other'
    END AS GENDER_DESCRIPTION
FROM EMPLOYEE;
```

### Difference between two CASE types

| Searched CASE | Simple CASE |
|---|---|
| CASE followed by conditions | CASE followed by an expression |
| Supports complex conditions | Compares values for matching |
| Supports IS NULL | Cannot directly match NULL with WHEN NULL |
| Supports AND / OR | Does not directly support complex conditions |

**Remember:** Use searched CASE with IS NULL to check NULL values.

---

# 11. DECODE — VALUE MATCHING

## 11.1 What is DECODE?

DECODE is used to compare one expression against multiple possible values.

When a matching value is found, DECODE returns its corresponding result.

Think about student grades:

- A → Excellent.
- B → Good.
- C → Average.
- D → Fail.

We can use DECODE to convert these codes into descriptions.

### Syntax

```sql
DECODE(
    EXPRESSION,
    SEARCH1, RESULT1,
    SEARCH2, RESULT2,
    SEARCH3, RESULT3,
    DEFAULT_RESULT
)
```

### Understand each argument

| Argument | Meaning |
|---|---|
| EXPRESSION | Value we want to check |
| SEARCH1 | First value to compare |
| RESULT1 | Output if SEARCH1 matches |
| SEARCH2 | Second value to compare |
| RESULT2 | Output if SEARCH2 matches |
| DEFAULT_RESULT | Output if nothing matches |

## 11.2 DECODE practical example

```sql
SELECT
    DECODE(
        'A',
        'A', 'Excellent',
        'B', 'Good',
        'C', 'Average',
        'D', 'Fail',
        'Unknown Grade'
    ) AS GRADE_RESULT;
```

Output:

| GRADE_RESULT |
|---|
| Excellent |

### How does SQL execute?

Expression = A.

1. Compare A with A.
2. Match found.
3. Return Excellent.
4. Stop checking.

Another example:

```sql
SELECT
    DECODE(
        'B',
        'A', 'Excellent',
        'B', 'Good',
        'C', 'Average',
        'D', 'Fail',
        'Unknown Grade'
    ) AS GRADE_RESULT;
```

Output: Good.

### When no value matches

```sql
SELECT
    DECODE(
        'E',
        'A', 'Excellent',
        'B', 'Good',
        'C', 'Average',
        'D', 'Fail',
        'Unknown Grade'
    ) AS GRADE_RESULT;
```

Output: Unknown Grade.

If no value matches and no default is supplied, DECODE returns NULL.

## 11.3 DECODE for NULL handling

Input:

| EMP_ID | PHONE |
|---|---|
| 1 | 9876543210 |
| 2 | NULL |
| 3 | 9876543211 |
| 4 | NULL |

Requirement:

If PHONE is NULL, display No Phone.

Otherwise, display the actual phone number.

```sql
SELECT
    EMP_ID,
    PHONE,
    DECODE(
        PHONE,
        NULL, 'No Phone',
        TO_VARCHAR(PHONE)
    ) AS PHONE_STATUS
FROM EMPLOYEE;
```

Expected output:

| EMP_ID | PHONE | PHONE_STATUS |
|---|---|---|
| 1 | 9876543210 | 9876543210 |
| 2 | NULL | No Phone |
| 3 | 9876543211 | 9876543211 |
| 4 | NULL | No Phone |

### Why does this work?

Normally:

```sql
SELECT NULL = NULL;
```

Returns UNKNOWN.

But DECODE has special NULL matching behaviour.

When DECODE compares:

- Expression = NULL.
- Search value = NULL.

It considers them a match.

Therefore, it returns No Phone.

**Important:** DECODE is different from normal equality comparison.

---

# 12. CASE VS DECODE

This is an important SQL interview question.

| CASE | DECODE |
|---|---|
| Conditional expression | Value-matching function |
| Supports multiple conditions | Compares one expression against search values |
| Supports >, <, >=, <= | Primarily equality matching |
| Supports AND / OR | Does not directly support complex Boolean conditions |
| NULL checked using IS NULL | NULL can match NULL |
| Supports complex business logic | Useful for simple value mapping |

### Same requirement using CASE

```sql
SELECT
    EMP_ID,
    CASE
        WHEN PHONE IS NULL THEN 'No Phone'
        ELSE TO_VARCHAR(PHONE)
    END AS PHONE_STATUS
FROM EMPLOYEE;
```

### Same requirement using DECODE

```sql
SELECT
    EMP_ID,
    DECODE(
        PHONE,
        NULL, 'No Phone',
        TO_VARCHAR(PHONE)
    ) AS PHONE_STATUS
FROM EMPLOYEE;
```

Both achieve the same result.

### When should we use CASE?

Use CASE when:

- You have multiple conditions.
- You need salary classifications.
- You need greater-than or less-than comparisons.
- You need AND / OR conditions.
- You need to handle NULL and NOT NULL values.

### When should we use DECODE?

Use DECODE when:

- You want to compare one column against different values.
- You want to map codes into descriptions.
- You want to replace NULL using NULL matching.
- You have simple value-matching requirements.

**Recommendation:** Master CASE first because it is more flexible and useful in real-world SQL tasks.

---

# 13. HOW TO HANDLE AND FILL NULL VALUES

This is one of the most important sections.

First understand two different things:

**NULL HANDLING:** Replacing NULL in the output of a SELECT query.

**NULL FILLING:** Permanently updating NULL values inside the actual table.

These are NOT the same.

## 13.1 Method 1: Handle NULL using NVL

Suppose SALARY contains NULL.

```sql
SELECT
    SALARY,
    NVL(SALARY, 0) AS UPDATED_SALARY
FROM EMPLOYEE;
```

This displays 0 instead of NULL.

**Important:** It does NOT permanently update the table.

## 13.2 Method 2: Handle NULL using COALESCE

```sql
SELECT
    SALARY,
    COALESCE(SALARY, 0) AS UPDATED_SALARY
FROM EMPLOYEE;
```

It also displays 0 instead of NULL.

## 13.3 Method 3: Handle NULL using CASE

```sql
SELECT
    SALARY,
    CASE
        WHEN SALARY IS NULL THEN 0
        ELSE SALARY
    END AS UPDATED_SALARY
FROM EMPLOYEE;
```

## 13.4 Method 4: Handle NULL using NVL2

```sql
SELECT
    PHONE,
    NVL2(PHONE, PHONE, 0) AS UPDATED_PHONE
FROM EMPLOYEE;
```

If PHONE is NOT NULL, return PHONE.

If PHONE is NULL, return 0.

For a numeric PHONE column, both result expressions are numeric.

## 13.5 Method 5: Handle NULL using DECODE

```sql
SELECT
    PHONE,
    DECODE(
        PHONE,
        NULL, 0,
        PHONE
    ) AS UPDATED_PHONE
FROM EMPLOYEE;
```

If PHONE is NULL, return 0.

Otherwise, return PHONE.

## 13.6 Comparison of NULL handling methods

| Method | Purpose |
|---|---|
| NVL | Replace NULL |
| COALESCE | Return first available value |
| NVL2 | Check NULL or NOT NULL |
| CASE | Handle multiple conditions |
| DECODE | Match values including NULL |

---

# 14. HOW TO PERMANENTLY FILL NULL VALUES IN A TABLE

Now we will update the actual table.

Suppose EMPLOYEE contains:

| EMP_ID | EMP_NAME | SALARY |
|---|---|---:|
| 1 | Arun | 30000 |
| 2 | Raj | NULL |
| 3 | Kumar | NULL |
| 4 | Ravi | 50000 |

Requirement: Replace all NULL salaries with 0 permanently.

## 14.1 Step 1: Check existing NULL values

```sql
SELECT *
FROM EMPLOYEE
WHERE SALARY IS NULL;
```

## 14.2 Step 2: Update NULL values

```sql
UPDATE EMPLOYEE
SET SALARY = 0
WHERE SALARY IS NULL;
```

## 14.3 Step 3: Verify the result

```sql
SELECT *
FROM EMPLOYEE;
```

Expected output:

| EMP_ID | EMP_NAME | SALARY |
|---|---|---:|
| 1 | Arun | 30000 |
| 2 | Raj | 0 |
| 3 | Kumar | 0 |
| 4 | Ravi | 50000 |

Now NULL values have been replaced permanently in the table.

**Remember:** UPDATE changes actual table data.

## 14.4 Fill NULL phone values

If PHONE is a VARCHAR column:

```sql
UPDATE EMPLOYEE
SET PHONE = 'No Phone'
WHERE PHONE IS NULL;
```

If PHONE is a NUMBER column, you cannot store 'No Phone' in it without changing its data type.

You can use 0 instead, if that is the correct business rule:

```sql
UPDATE EMPLOYEE
SET PHONE = 0
WHERE PHONE IS NULL;
```

Do not replace missing phone numbers with 0 unless your business requirements permit it.

## 14.5 Fill NULL values in multiple columns

```sql
UPDATE EMPLOYEE
SET
    SALARY = COALESCE(SALARY, 0),
    GENDER = COALESCE(GENDER, 'Unknown')
WHERE
    SALARY IS NULL
    OR GENDER IS NULL;
```

This updates both columns only where at least one of them is NULL.

## 14.6 Fill NULL values using CASE in UPDATE

```sql
UPDATE EMPLOYEE
SET SALARY =
    CASE
        WHEN SALARY IS NULL THEN 0
        ELSE SALARY
    END
WHERE SALARY IS NULL;
```

## 14.7 Fill NULL values using NVL in UPDATE

```sql
UPDATE EMPLOYEE
SET SALARY = NVL(SALARY, 0)
WHERE SALARY IS NULL;
```

## 14.8 Important: Always verify after UPDATE

```sql
SELECT *
FROM EMPLOYEE
WHERE SALARY IS NULL;
```

If no records are returned, there are no remaining NULL salaries.

**Warning:** UPDATE without WHERE can affect every row. Always check your condition before executing it.

---

# 15. NULL HANDLING WITH DIFFERENT DATA TYPES

When using replacement values, pay attention to data types.

Snowflake performs implicit conversions in some cases, but incompatible conversions can fail.

## 15.1 Numeric replacement

```sql
SELECT
    SALARY,
    NVL(SALARY, 0)
FROM EMPLOYEE;
```

## 15.2 String replacement for numeric PHONE

```sql
SELECT
    PHONE,
    NVL(TO_VARCHAR(PHONE), 'No Phone')
FROM EMPLOYEE;
```

## 15.3 CAST examples

```sql
SELECT CAST(12345 AS VARCHAR);

SELECT CAST('5000' AS NUMBER);

SELECT TO_VARCHAR(12345);

SELECT TO_NUMBER('5000');
```

### Remember

| Function | Purpose |
|---|---|
| CAST | Convert data type |
| TO_VARCHAR | Convert to VARCHAR |
| TO_NUMBER | Convert to NUMBER |

**Important:** Use compatible data types in NVL, COALESCE and NVL2. Use explicit conversion when required.

---

# 16. ADDITIONAL NULL FUNCTIONS

These functions are useful to know after mastering the main five.

## 16.1 NULLIF()

NULLIF compares two expressions.

If both expressions are equal, it returns NULL.

Otherwise, it returns the first expression.

### Syntax

```sql
NULLIF(EXPR1, EXPR2)
```

Examples:

```sql
SELECT NULLIF(10, 10);  -- NULL

SELECT NULLIF(10, 20);  -- 10

SELECT NULLIF(0, 0);    -- NULL
```

Practical example:

```sql
SELECT
    EMP_ID,
    NULLIF(SALARY, 0) AS SALARY
FROM EMPLOYEE;
```

If SALARY is 0, the output becomes NULL.

## 16.2 ZEROIFNULL()

ZEROIFNULL replaces NULL with numeric zero.

### Syntax

```sql
ZEROIFNULL(EXPR)
```

Example:

```sql
SELECT ZEROIFNULL(NULL);  -- 0

SELECT ZEROIFNULL(100);   -- 100
```

Practical example:

```sql
SELECT
    SALARY,
    ZEROIFNULL(SALARY) AS UPDATED_SALARY
FROM EMPLOYEE;
```

## 16.3 NULLIFZERO()

NULLIFZERO replaces numeric zero with NULL.

### Syntax

```sql
NULLIFZERO(EXPR)
```

Examples:

```sql
SELECT NULLIFZERO(0);    -- NULL

SELECT NULLIFZERO(100);  -- 100
```

Practical example:

```sql
SELECT
    SALARY,
    NULLIFZERO(SALARY) AS UPDATED_SALARY
FROM EMPLOYEE;
```

## 16.4 EQUAL_NULL()

EQUAL_NULL performs a NULL-safe equality comparison.

Unlike normal equality, it considers two NULL values equal.

Examples:

```sql
SELECT EQUAL_NULL(NULL, NULL);  -- TRUE

SELECT EQUAL_NULL(10, 10);      -- TRUE

SELECT EQUAL_NULL(10, 20);      -- FALSE

SELECT EQUAL_NULL(NULL, 10);    -- FALSE
```

This is useful when we need to compare two values and treat NULL as equal to NULL.

---

# 17. DUAL TABLE — TEACHER'S PRACTICAL EXAMPLES

DUAL is a one-row dummy table traditionally used in Oracle SQL examples.

Your teacher uses it to demonstrate SQL expressions without creating an employee table.

For Snowflake, you can also execute these expressions directly using SELECT without FROM.

### Normal comparisons

```sql
SELECT * FROM DUAL;

SELECT * FROM DUAL WHERE 1 = 1;

SELECT * FROM DUAL WHERE 1 = 2;

SELECT * FROM DUAL WHERE 1 <> 2;
```

### NULL comparisons

```sql
SELECT * FROM DUAL WHERE NULL = NULL;

SELECT * FROM DUAL WHERE NULL <> NULL;

SELECT * FROM DUAL WHERE NULL != NULL;

SELECT * FROM DUAL WHERE NULL IS NULL;

SELECT * FROM DUAL WHERE NULL IS NOT NULL;

SELECT * FROM DUAL WHERE NULL = 0;

SELECT * FROM DUAL WHERE NULL = '';
```

### NULL handling using NVL

```sql
SELECT *
FROM DUAL
WHERE NVL(NULL, 0) = NVL(NULL, 0);
```

### Step-by-step execution

Step 1:

```sql
NVL(NULL, 0)
```

Returns 0.

Step 2:

```sql
WHERE 0 = 0;
```

Step 3:

0 = 0 is TRUE.

Result: 1 row returned.

### Example 2

```sql
SELECT *
FROM DUAL
WHERE NVL(NULL, NULL) = NVL(NULL, NULL);
```

Step 1:

Both NVL expressions return NULL.

Step 2:

```sql
WHERE NULL = NULL;
```

Step 3:

Comparison returns UNKNOWN.

Result: 0 rows returned.

### Example 3

```sql
SELECT *
FROM DUAL
WHERE NVL(NULL, 'PRAVEEN') =
      NVL(NULL, 'PRAVEEN');
```

Step 1:

Both NVL expressions return PRAVEEN.

Step 2:

```sql
WHERE 'PRAVEEN' = 'PRAVEEN';
```

Step 3:

Comparison returns TRUE.

Result: 1 row returned.

### Final comparison table

| Expression | After replacement | Result | Rows |
|---|---|---|---:|
| NVL(NULL,0) = NVL(NULL,0) | 0 = 0 | TRUE | 1 |
| NVL(NULL,NULL) = NVL(NULL,NULL) | NULL = NULL | UNKNOWN | 0 |
| NVL(NULL,'PRAVEEN') = NVL(NULL,'PRAVEEN') | PRAVEEN = PRAVEEN | TRUE | 1 |

**Important:** These examples demonstrate how NVL changes the comparison result by replacing NULL before the comparison.

---

# 18. COMPLETE PRACTICAL EMPLOYEE QUERIES

### Check database and schema

```sql
SELECT CURRENT_DATABASE(), CURRENT_SCHEMA();
```

### Show tables

```sql
SHOW TABLES LIKE 'E%E';
```

### Display employee records

```sql
SELECT *
FROM EMPLOYEE;
```

### Add a new column

```sql
ALTER TABLE EMPLOYEE
ADD COUNTRY VARCHAR(50);
```

### Insert without specifying all columns

```sql
INSERT INTO EMPLOYEE (EMP_ID, EMP_NAME, GENDER)
VALUES (9, 'ARUN', 'M');
```

### Explicitly insert NULL

```sql
INSERT INTO EMPLOYEE (EMP_ID, EMP_NAME, GENDER)
VALUES (10, 'THARUN', NULL);
```

### Update DOB to NULL

```sql
UPDATE EMPLOYEE
SET DOB = NULL
WHERE EMP_ID = 5;
```

### Find employees with NULL gender

```sql
SELECT *
FROM EMPLOYEE
WHERE GENDER IS NULL;
```

### Find employees with NOT NULL gender

```sql
SELECT *
FROM EMPLOYEE
WHERE GENDER IS NOT NULL;
```

### Replace NULL salary with 0 in output

```sql
SELECT
    SALARY,
    NVL(SALARY, 0) AS UPDATED_SALARY
FROM EMPLOYEE;
```

### Add 5000 after handling NULL

```sql
SELECT
    SALARY,
    NVL(SALARY, 0) + 5000 AS NEW_SALARY
FROM EMPLOYEE;
```

### Display No Phone

```sql
SELECT
    PHONE,
    NVL(TO_VARCHAR(PHONE), 'No Phone') AS PHONE_STATUS
FROM EMPLOYEE;
```

### Mask phone numbers

```sql
SELECT
    PHONE,
    NVL2(
        PHONE,
        SUBSTR(TO_VARCHAR(PHONE), 1, 4) || 'XXXXXX',
        'No Phone'
    ) AS MASKED_PHONE
FROM EMPLOYEE;
```

---

# 19. REAL-TIME SQL TASKS

## Task 1: Replace NULL with NA

Input:

| NAME |
|---|
| A |
| B |
| NULL |
| C |
| NULL |
| D |

Expected output:

| NAME |
|---|
| A |
| B |
| NA |
| C |
| NA |
| D |

```sql
SELECT NVL(NAME, 'NA') AS NAME
FROM SOURCE_TABLE;
```

Alternative:

```sql
SELECT COALESCE(NAME, 'NA') AS NAME
FROM SOURCE_TABLE;
```

## Task 2: Combine first available name

Input:

| ID | FIRSTNAME | MIDDLENAME | LASTNAME |
|---|---|---|---|
| 1 | Sam | NULL | NULL |
| 2 | NULL | Todd | Tanzan |
| 3 | NULL | NULL | Sara |
| 4 | Ben | Parker | NULL |
| 5 | James | Nick | Nancy |

Expected output:

| ID | NAME |
|---|---|
| 1 | Sam |
| 2 | Todd |
| 3 | Sara |
| 4 | Ben |
| 5 | James |

```sql
SELECT
    ID,
    COALESCE(FIRSTNAME, MIDDLENAME, LASTNAME) AS NAME
FROM EMPLOYEES;
```

Remember: COALESCE returns the first available name. It does not concatenate all names.

## Task 3: Concatenate names without NULL issues

```sql
SELECT
    COALESCE(FIRST_NAME, '') || ' ' ||
    COALESCE(MIDDLE_NAME, '') || ' ' ||
    COALESCE(LAST_NAME, '') AS FULL_NAME
FROM EMPLOYEE;
```

## Task 4: Update NULL service codes

Input:

| SR_NO | SERVICE_CODE |
|---:|---|
| 1 | NULL |
| 2 | 3 |
| 3 | 112 |
| 4 | 5 |
| 5 | 4 |
| 6 | 2 |

Expected output:

| SR_NO | SERVICE_CODE |
|---:|---|
| 1 | 1 |
| 2 | 3\|1 |
| 3 | 112\|1 |
| 4 | 5\|1 |
| 5 | 4\|1 |
| 6 | 2\|1 |

First ensure SERVICE_CODE is VARCHAR.

```sql
ALTER TABLE SERVICE_TABLE
ALTER COLUMN SERVICE_CODE SET DATA TYPE VARCHAR(50);
```

Then execute:

```sql
UPDATE SERVICE_TABLE
SET SERVICE_CODE =
    CASE
        WHEN SERVICE_CODE IS NULL THEN '1'
        ELSE SERVICE_CODE || '|1'
    END;
```

**Important:** This example updates every row. Run it only once on the intended data. Re-running it appends another `|1`.

## Task 5: Calculate salary after adding 5000

```sql
SELECT
    EMP_ID,
    SALARY,
    COALESCE(SALARY, 0) + 5000 AS NEW_SALARY
FROM EMPLOYEE;
```

## Task 6: Mask phone numbers

```sql
SELECT
    EMP_ID,
    NVL2(
        PHONE,
        SUBSTR(TO_VARCHAR(PHONE), 1, 4) || 'XXXXXX',
        'No Phone'
    ) AS MASKED_PHONE
FROM EMPLOYEE;
```

---

# 20. IMPORTANT INTERVIEW QUESTIONS

**Q1. What is NULL?**

NULL represents a missing, unknown, unavailable or inapplicable value.

**Q2. Is NULL equal to zero?**

No.

**Q3. Is NULL equal to an empty string?**

No.

**Q4. What happens when we perform arithmetic operations with NULL?**

The result is generally NULL.

**Q5. Why does NULL = NULL return UNKNOWN?**

SQL cannot determine whether two unknown values are equal.

**Q6. What is the difference between NULL and UNKNOWN?**

NULL is a missing or unknown data value. UNKNOWN is a logical result that cannot be determined. Snowflake displays UNKNOWN as NULL in Boolean expressions.

**Q7. How do we identify NULL records?**

```sql
WHERE COLUMN_NAME IS NULL;
```

**Q8. How do we identify NOT NULL records?**

```sql
WHERE COLUMN_NAME IS NOT NULL;
```

**Q9. What is the difference between NVL and COALESCE?**

NVL accepts exactly two arguments. COALESCE accepts two or more arguments and returns the first non-NULL value.

**Q10. What is the difference between NVL and NVL2?**

NVL replaces NULL. NVL2 returns different results depending on whether its first argument is NULL or NOT NULL.

**Q11. Can NVL accept three arguments?**

No. NVL accepts exactly two arguments.

**Q12. What is the purpose of CASE?**

CASE implements conditional logic, similar to IF, ELSE IF and ELSE.

**Q13. What is the difference between searched CASE and simple CASE?**

Searched CASE checks complete conditions. Simple CASE compares one expression against multiple values.

**Q14. What happens when CASE has no ELSE?**

If no condition matches, it returns NULL.

**Q15. What is DECODE?**

DECODE compares one expression against multiple search values and returns the corresponding result.

**Q16. What is the difference between CASE and DECODE?**

CASE supports complex conditions. DECODE is mainly used for value matching.

**Q17. Can DECODE compare NULL with NULL?**

Yes. Snowflake DECODE treats NULL as matching NULL.

**Q18. Can simple CASE match NULL with WHEN NULL?**

No. Use searched CASE with IS NULL.

**Q19. How do you permanently replace NULL salary with zero?**

```sql
UPDATE EMPLOYEE
SET SALARY = 0
WHERE SALARY IS NULL;
```

**Q20. What is the difference between NULL handling and NULL filling?**

NULL handling changes the query output. NULL filling permanently updates the actual table data.

**Q21. What is NULLIF?**

It returns NULL when two expressions are equal. Otherwise, it returns the first expression.

**Q22. What is ZEROIFNULL?**

It replaces NULL with numeric zero.

**Q23. What is NULLIFZERO?**

It replaces numeric zero with NULL.

**Q24. What is EQUAL_NULL?**

It performs NULL-safe equality comparison, treating two NULL values as equal.

---

# 21. PRACTICE EXERCISES — DO NOT SKIP

Try these yourself in Snowflake. Do not check answers until you attempt them.

## Beginner Level

1. Write NVL to replace NULL with 100.
2. Write COALESCE with four arguments.
3. Write NVL2 to return YES when a value exists and NO when it is NULL.
4. Find all employees whose PHONE is NULL.
5. Find all employees whose SALARY is NOT NULL.
6. Predict the result of NULL = NULL.
7. Predict the result of NULL IS NULL.
8. Predict the result of NVL(NULL, 100).

## Intermediate Level

9. Replace NULL salary with zero.
10. Add 5000 to salary after handling NULL.
11. Use CASE to identify NULL, zero and available salary.
12. Use DECODE to convert M into Male and F into Female.
13. Use CASE to classify salaries as High, Medium and Low.
14. Replace NULL phone numbers with No Phone.
15. Mask phone numbers using NVL2.
16. Use COALESCE to select the first available name.

## Advanced Level

17. Combine first, middle and last names without NULL destroying the result.
18. Use CASE to identify employees who have both salary and phone details.
19. Use DECODE to replace NULL phone numbers with No Phone.
20. Explain why WHERE COLUMN = NULL does not work.
21. Explain why WHERE filters out UNKNOWN.
22. Permanently update NULL salary values to zero.
23. Fill NULL values in multiple columns using UPDATE.
24. Explain the difference between NVL(NULL,0) = NVL(NULL,0) and NULL = NULL.
25. Use EQUAL_NULL to compare two columns safely.

---

# 22. FINAL REVISION — REMEMBER THESE RULES

| Topic | Remember |
|---|---|
| NULL | Missing or unknown value |
| TRUE | Condition is correct |
| FALSE | Condition is incorrect |
| UNKNOWN | Cannot determine condition |
| NULL comparison | Returns UNKNOWN |
| IS NULL | Find NULL values |
| IS NOT NULL | Find NOT NULL values |
| WHERE | Selects only TRUE conditions |
| NVL | Exactly 2 arguments |
| COALESCE | First non-NULL value |
| NVL2 | Exactly 3 arguments |
| CASE | Conditional logic |
| Searched CASE | Complete conditions after WHEN |
| Simple CASE | Compare one expression with values |
| DECODE | Match one expression against search values |
| DECODE NULL | NULL matches NULL |
| NULLIF | Returns NULL if expressions are equal |
| ZEROIFNULL | Replace NULL with 0 |
| NULLIFZERO | Replace 0 with NULL |
| EQUAL_NULL | NULL-safe equality |
| UPDATE | Permanently changes table data |
| CAST | Convert data type |
| TO_VARCHAR | Convert to VARCHAR |
| TO_NUMBER | Convert to NUMBER |

## THE MOST IMPORTANT FIVE TO MASTER FIRST

1. NVL — Replace NULL.
2. COALESCE — Find the first non-NULL value.
3. NVL2 — Check NULL and NOT NULL.
4. CASE — Apply multiple conditions.
5. DECODE — Match values and return results.

Then learn NULLIF, ZEROIFNULL, NULLIFZERO and EQUAL_NULL.

---

# 23. OFFICIAL SNOWFLAKE DOCUMENTATION

Study these official references:

- NVL: https://docs.snowflake.com/en/sql-reference/functions/nvl
- COALESCE: https://docs.snowflake.com/en/sql-reference/functions/coalesce
- NVL2: https://docs.snowflake.com/en/sql-reference/functions/nvl2
- CASE: https://docs.snowflake.com/en/sql-reference/functions/case
- DECODE: https://docs.snowflake.com/en/sql-reference/functions/decode
- NULLIF: https://docs.snowflake.com/en/sql-reference/functions/nullif
- ZEROIFNULL: https://docs.snowflake.com/en/sql-reference/functions/zeroifnull
- NULLIFZERO: https://docs.snowflake.com/en/sql-reference/functions/nullifzero
- EQUAL_NULL: https://docs.snowflake.com/en/sql-reference/functions/equal_null
- CAST: https://docs.snowflake.com/en/sql-reference/functions/cast
- CONCAT: https://docs.snowflake.com/en/sql-reference/functions/concat
- NULL comparisons: https://docs.snowflake.com/en/sql-reference/ternary-logic
- WHERE: https://docs.snowflake.com/en/sql-reference/constructs/where
- UPDATE: https://docs.snowflake.com/en/sql-reference/sql/update

---

# 24. PRAVEEN SIR — ORIGINAL INTERVIEW TASKS AND REAL-TIME SQL QUESTIONS

These tasks are based on the original NULLS task document.

## TASK 1: AADHAAR DETAILS UPDATE — NAME AND ADDRESS

**Requirement:**

Find the record using AADHAAR_NUMBER and update NAME and ADDRESS.

- AADHAAR_NUMBER = 123412341234
- NAME = Praveen Kumar
- ADDRESS = KADAPA

### SQL solution

```sql
UPDATE AADHAAR_DETAILS
SET
    NAME = 'Praveen Kumar',
    ADDRESS = 'KADAPA'
WHERE AADHAAR_NUMBER = '123412341234';
```

### Explanation

- UPDATE → Modify existing records.
- SET → Specify which columns to update.
- WHERE → Identify the required record.

**Important:** Without WHERE, all records will be updated.

---

## TASK 2: AADHAAR DETAILS UPDATE — ADDRESS AND EMAIL

**Requirement:**

- AADHAAR_NUMBER = 111122223333
- ADDRESS = hyderabad
- EMAIL = [kumar@yahoo.com](mailto\:kumar@yahoo.com)

### SQL solution

```sql
UPDATE AADHAAR_DETAILS
SET
    ADDRESS = 'hyderabad',
    EMAIL = 'kumar@yahoo.com'
WHERE AADHAAR_NUMBER = '111122223333';
```

### Explanation

We can update multiple columns in a single UPDATE statement.

---

## TASK 3: AADHAAR DETAILS UPDATE — MOBILE NUMBER

**Requirement:**

- AADHAAR_NUMBER = 333344445555
- MOBILE_NUMBER = 7777777777

### SQL solution

```sql
UPDATE AADHAAR_DETAILS
SET MOBILE_NUMBER = '7777777777'
WHERE AADHAAR_NUMBER = '333344445555';
```

---

## TASK 4: AADHAAR DETAILS DELETE

**Requirement:**

Delete the record where:

- AADHAAR_NUMBER = 666677776666

### SQL solution

```sql
DELETE FROM AADHAAR_DETAILS
WHERE AADHAAR_NUMBER = '666677776666';
```

### Explanation

- DELETE FROM → Delete existing records.
- WHERE → Identify which record to delete.

**Interview point:** DELETE without WHERE removes all records from the table.

---

# 25. INTERVIEW QUESTION — SALARY + COMMISSION WITH NULL

### Question

Suppose:

- SAL = 3000
- COMM = NULL
- EMPNO = 7654

What will be the output?

```sql
SELECT SAL + COMM
FROM EMP
WHERE EMPNO = 7654;
```

### Options

A. 3000

B. 7654

C. 0

D. NULL

\<details>
\<summary>Answer and explanation\</summary>

**Correct answer: D. NULL**

Step 1:

SAL = 3000

COMM = NULL

Step 2:

```sql
SELECT 3000 + NULL;
```

Step 3:

Arithmetic operation involving NULL returns NULL.

Therefore, output is NULL.

**How to handle it?**

```sql
SELECT
    SAL,
    COMM,
    NVL(COMM, 0) AS UPDATED_COMM,
    SAL + NVL(COMM, 0) AS TOTAL_SALARY
FROM EMP
WHERE EMPNO = 7654;
```

Output:

|  SAL | COMM | UPDATED_COMM | TOTAL_SALARY |
| ---: | ---: | -----------: | -----------: |
| 3000 | NULL |            0 |         3000 |

\</details>

---

# 26. INTERVIEW MCQ — WHICH STATEMENT IS FALSE ABOUT NULL?

### Question

Which of the following statements is FALSE about NULL?

**Option A:**

Arithmetic operations on a NULL value generally return a NULL result.

**Option B:**

NULL represents a value that is unavailable, unassigned, unknown or inapplicable.

**Option C:**

NULL is the same as zero or a blank space.

**Option D:**

Columns of different data types can contain NULL values.

\<details> \<summary>Answer and explanation\</summary>

**Correct answer: C**

NULL is NOT the same as zero or a blank space.

Remember:

| Value  | Meaning            |
| ------ | ------------------ |
| NULL   | Missing or unknown |
| 0      | Zero               |
| ''     | Empty string       |
| 'NULL' | String value       |

\</details>

---

# 27. INTERVIEW TASK — CONCAT WITH NULL

### Question

What is the output?

```sql
SELECT CONCAT('PRAVEEN', NULL, 'KUMAR');
```

### Answer

In Snowflake, the result is NULL.

Why?

Because CONCAT returns NULL when any input expression is NULL.

### Requirement: Produce Praveen B Kumar

If B is the intended middle initial, it must be supplied as a value.

```sql
SELECT CONCAT('PRAVEEN', ' B ', 'KUMAR');
```

Output:

```text
PRAVEEN B KUMAR
```

### Practical solution using COALESCE

Suppose FIRST_NAME, MIDDLE_NAME and LAST_NAME are separate columns.

```sql
SELECT
    CONCAT(
        FIRST_NAME,
        ' ',
        COALESCE(MIDDLE_NAME, 'B'),
        ' ',
        LAST_NAME
    ) AS FULL_NAME
FROM EMPLOYEE;
```

Here, B is a specified replacement for a missing middle name. Use it only when that is the required business rule.

### General solution: Handle NULL without inventing a middle name

```sql
SELECT
    COALESCE(FIRST_NAME, '') || ' ' ||
    COALESCE(MIDDLE_NAME, '') || ' ' ||
    COALESCE(LAST_NAME, '') AS FULL_NAME
FROM EMPLOYEE;
```

---

# 28. INTERVIEW TASK — REPLACE NULL WITH NA

### Input table

| NAME |
| ---- |
| A    |
| B    |
| NULL |
| C    |
| NULL |
| D    |

### Expected output

| NAME |
| ---- |
| A    |
| B    |
| NA   |
| C    |
| NA   |
| D    |

Requirement: Whenever NAME is NULL, display NA.

### Approach 1: NVL

```sql
SELECT
    NVL(NAME, 'NA') AS NAME
FROM SOURCE_TABLE;
```

### Approach 2: COALESCE

```sql
SELECT
    COALESCE(NAME, 'NA') AS NAME
FROM SOURCE_TABLE;
```

### Approach 3: CASE

```sql
SELECT
    CASE
        WHEN NAME IS NULL THEN 'NA'
        ELSE NAME
    END AS NAME
FROM SOURCE_TABLE;
```

### Approach 4: DECODE

```sql
SELECT
    DECODE(
        NAME,
        NULL, 'NA',
        NAME
    ) AS NAME
FROM SOURCE_TABLE;
```

### Compare all four approaches

| Function | How it works                 |
| -------- | ---------------------------- |
| NVL      | Replaces NULL with NA        |
| COALESCE | Returns first non-NULL value |
| CASE     | Checks whether NAME is NULL  |
| DECODE   | Matches NULL and returns NA  |

**Important:** All four queries display NA in place of NULL. They do not permanently update the table.

---

# 29. INTERVIEW TASK — COMBINE FIRSTNAME, MIDDLENAME AND LASTNAME

### Input table: EMPLOYEES

| ID | FIRSTNAME | MIDDLENAME | LASTNAME |
| -- | --------- | ---------- | -------- |
| 1  | Sam       | NULL       | NULL     |
| 2  | NULL      | Todd       | Tanzan   |
| 3  | NULL      | NULL       | Sara     |
| 4  | Ben       | Parker     | NULL     |
| 5  | James     | Nick       | Nancy    |

### Expected output

| ID | NAME  |
| -- | ----- |
| 1  | Sam   |
| 2  | Todd  |
| 3  | Sara  |
| 4  | Ben   |
| 5  | James |

### Requirement

Return the first available name.

Priority:

1. FIRSTNAME
2. MIDDLENAME
3. LASTNAME

### SQL solution using COALESCE

```sql
SELECT
    ID,
    COALESCE(
        FIRSTNAME,
        MIDDLENAME,
        LASTNAME
    ) AS NAME
FROM EMPLOYEES;
```

### Step-by-step explanation

For ID = 1:

- FIRSTNAME = Sam.
- Sam is NOT NULL.
- Return Sam.

For ID = 2:

- FIRSTNAME = NULL.
- MIDDLENAME = Todd.
- Return Todd.

For ID = 3:

- FIRSTNAME = NULL.
- MIDDLENAME = NULL.
- LASTNAME = Sara.
- Return Sara.

**Interview point:** COALESCE returns the first non-NULL value from left to right. It does not combine all three names.

---

# 30. INTERVIEW TASK — UPDATE SERVICE_CODE

### Input table

| SR_NO | SERVICE_CODE |
| ----: | ------------ |
|     1 | NULL         |
|     2 | 3            |
|     3 | 112          |
|     4 | 5            |
|     5 | 4            |
|     6 | 2            |

### Expected output

| SR_NO | SERVICE_CODE |
| ----: | ------------ |
|     1 | 1            |
|     2 | 3\|1         |
|     3 | 112\|1       |
|     4 | 5\|1         |
|     5 | 4\|1         |
|     6 | 2\|1         |

### Requirement

- If SERVICE_CODE is NULL, replace it with 1.
- If SERVICE_CODE is NOT NULL, append |1 to the existing value.

### Step 1: Check data type

SERVICE_CODE should be VARCHAR to store combined values.

If it is NUMBER, convert it first:

```sql
ALTER TABLE SERVICE_TABLE
ALTER COLUMN SERVICE_CODE SET DATA TYPE VARCHAR(50);
```

### Step 2: Update the records

```sql
UPDATE SERVICE_TABLE
SET SERVICE_CODE =
    CASE
        WHEN SERVICE_CODE IS NULL THEN '1'
        ELSE SERVICE_CODE || '|1'
    END;
```

### Step 3: Verify

```sql
SELECT *
FROM SERVICE_TABLE
ORDER BY SR_NO;
```

### Explanation

For SR_NO = 1:

- SERVICE_CODE = NULL.
- CASE checks IS NULL.
- Returns 1.

For SR_NO = 2:

- SERVICE_CODE = 3.
- It is NOT NULL.
- Append |1.
- Result = 3|1.

**Important:** This update is intended to run once. Running it repeatedly will append additional |1 values.

---

# 31. ADDITIONAL INTERVIEW QUESTIONS — QUICK REVISION

### Q1. What are the four ways NULL values can enter a table?

1. Ignoring columns during INSERT.
2. Explicitly inserting NULL.
3. Updating an existing column to NULL.
4. Adding a new column using ALTER TABLE.

### Q2. What happens when we add NULL to a number?

The result is NULL.

```sql
SELECT 100 + NULL;
```

### Q3. What happens when we concatenate NULL in Snowflake?

CONCAT and || return NULL if an input is NULL.

### Q4. Why does NULL = NULL return UNKNOWN?

Because SQL cannot determine whether two unknown values are equal.

### Q5. What is the difference between NULL and UNKNOWN?

NULL is a missing or unknown data value. UNKNOWN is the logical result of an expression that cannot be determined.

### Q6. What does WHERE do with UNKNOWN?

It rejects the row. WHERE selects only TRUE conditions.

### Q7. Can we permanently replace NULL using NVL?

No. NVL in a SELECT query changes the displayed result only.

To permanently fill NULL, use UPDATE.

### Q8. How do you replace all NULL salaries with zero permanently?

```sql
UPDATE EMPLOYEE
SET SALARY = 0
WHERE SALARY IS NULL;
```

### Q9. What is the difference between CASE and DECODE?

CASE supports complex conditions. DECODE is primarily used for matching values.

### Q10. What is the difference between NVL and COALESCE?

NVL takes two arguments. COALESCE takes multiple arguments and returns the first non-NULL expression.

### Q11. What happens when we update a table without WHERE?

All rows are affected.

### Q12. How do you identify NULL values?

```sql
WHERE COLUMN_NAME IS NULL;
```

### Q13. How do you identify NOT NULL values?

```sql
WHERE COLUMN_NAME IS NOT NULL;
```

### Q14. Can a numeric column store 'No Phone'?

Not as a numeric value. Convert it to VARCHAR in a SELECT expression, or change the column type if you need to store text permanently.

### Q15. Which function can compare NULL with NULL safely?

```sql
SELECT EQUAL_NULL(NULL, NULL);
```

Result: TRUE.

---

# 32. FINAL INTERVIEW PRACTICE CHECKLIST

Before completing the NULL chapter, make sure you can independently solve:

- [ ] Aadhaar UPDATE — Name and Address.
- [ ] Aadhaar UPDATE — Address and Email.
- [ ] Aadhaar UPDATE — Mobile Number.
- [ ] Aadhaar DELETE.
- [ ] Salary + Commission NULL question.
- [ ] NULL-related multiple-choice question.
- [ ] CONCAT with NULL.
- [ ] Replace NULL with NA using NVL.
- [ ] Replace NULL with NA using COALESCE.
- [ ] Replace NULL with NA using CASE.
- [ ] Replace NULL with NA using DECODE.
- [ ] Combine FIRSTNAME, MIDDLENAME and LASTNAME.
- [ ] Update SERVICE_CODE by appending |1.
- [ ] Explain TRUE, FALSE and UNKNOWN.
- [ ] Explain NULL handling versus permanent NULL filling.

33. COMMON SQL ERRORS AND MISTAKES IN NULL HANDLING

This section explains common mistakes beginners make while working with NULL values in Snowflake SQL.

For every mistake, understand:

1. What is wrong?
2. Why does it happen?
3. What is the correct query?

---

ERROR 1: Using = NULL instead of IS NULL

Incorrect query:

SELECT *
FROM EMPLOYEE
WHERE PHONE = NULL;

Problem:

Normal equality comparison with NULL returns UNKNOWN.

WHERE selects only TRUE conditions.

Correct query:

SELECT *
FROM EMPLOYEE
WHERE PHONE IS NULL;

Remember: Always use IS NULL to identify NULL records.

---

ERROR 2: Using <> NULL instead of IS NOT NULL

Incorrect query:

SELECT *
FROM EMPLOYEE
WHERE PHONE <> NULL;

Problem:

The comparison returns UNKNOWN.

Correct query:

SELECT *
FROM EMPLOYEE
WHERE PHONE IS NOT NULL;

---

ERROR 3: Giving THREE arguments to NVL

Incorrect query:

SELECT NVL(NULL, NULL, 100);

Error:

NVL expects exactly 2 arguments, but 3 were supplied.

Correct query:

SELECT COALESCE(NULL, NULL, 100);

Remember:

- NVL → 2 arguments.
- COALESCE → Multiple arguments.

---

ERROR 4: Confusing NVL and NVL2

Incorrect understanding:

Thinking NVL2 returns the first non-NULL value.

That is not how NVL2 works.

Correct syntax:

NVL2(EXPR1, EXPR2, EXPR3)

- EXPR1 NOT NULL → Return EXPR2.
- EXPR1 NULL → Return EXPR3.

Example:

SELECT
    NVL2(100, 'YES', 'NO'),
    NVL2(NULL, 'YES', 'NO');

Output:

Expression| Result
NVL2(100,'YES','NO')| YES
NVL2(NULL,'YES','NO')| NO

---

ERROR 5: Using incorrect data types in NULL handling

Suppose PHONE is a NUMBER column.

Potentially incorrect query:

SELECT NVL(PHONE, 'No Phone')
FROM EMPLOYEE;

Problem:

Snowflake may attempt an implicit conversion. If the replacement cannot be converted to a compatible type, the query fails.

Correct query:

SELECT
    NVL(TO_VARCHAR(PHONE), 'No Phone')
FROM EMPLOYEE;

Now both expressions return VARCHAR.

Remember: Always check the data type when using NVL, COALESCE and NVL2.

---

ERROR 6: Using WHEN COLUMN = NULL inside CASE

Incorrect query:

SELECT
    CASE
        WHEN SALARY = NULL THEN 'No Salary'
        ELSE 'Available'
    END
FROM EMPLOYEE;

Problem:

SALARY = NULL evaluates to UNKNOWN.

Therefore, the NULL condition does not match.

Correct query:

SELECT
    CASE
        WHEN SALARY IS NULL THEN 'No Salary'
        ELSE 'Available'
    END AS SALARY_STATUS
FROM EMPLOYEE;

---

ERROR 7: Using simple CASE to check NULL

Incorrect query:

SELECT
    CASE SALARY
        WHEN NULL THEN 'No Salary'
        ELSE 'Available'
    END
FROM EMPLOYEE;

Problem:

Simple CASE uses equality-style value matching. NULL does not match WHEN NULL.

Correct query:

SELECT
    CASE
        WHEN SALARY IS NULL THEN 'No Salary'
        ELSE 'Available'
    END
FROM EMPLOYEE;

Use searched CASE for NULL conditions.

---

ERROR 8: Forgetting ELSE in CASE

Query:

SELECT
    CASE
        WHEN SALARY >= 30000 THEN 'High Salary'
    END AS SALARY_STATUS
FROM EMPLOYEE;

Problem:

When the condition is not TRUE, CASE returns NULL because ELSE is missing.

Correct query:

SELECT
    CASE
        WHEN SALARY >= 30000 THEN 'High Salary'
        ELSE 'Low Salary'
    END AS SALARY_STATUS
FROM EMPLOYEE;

---

ERROR 9: Using CONCAT without handling NULL

Query:

SELECT CONCAT('PRAVEEN', NULL, 'KUMAR');

Result:

NULL.

Problem:

Snowflake CONCAT returns NULL if any input is NULL.

Correct query:

SELECT CONCAT(
    'PRAVEEN',
    COALESCE(NULL, ''),
    'KUMAR'
);

Output:

PRAVEENKUMAR

To include spaces:

SELECT
    'PRAVEEN' || ' ' ||
    COALESCE(NULL, '') || ' ' ||
    'KUMAR';

---

ERROR 10: Updating a table without WHERE

Dangerous query:

UPDATE EMPLOYEE
SET SALARY = 0;

Problem:

This updates SALARY for every employee.

Correct query:

UPDATE EMPLOYEE
SET SALARY = 0
WHERE SALARY IS NULL;

Remember: Always verify the WHERE condition before executing UPDATE.

---

ERROR 11: Confusing NULL handling with permanent NULL filling

Query:

SELECT
    NVL(SALARY, 0)
FROM EMPLOYEE;

Problem:

This only changes the displayed output.

It does not update the actual table.

Permanent solution:

UPDATE EMPLOYEE
SET SALARY = 0
WHERE SALARY IS NULL;

Remember:

- SELECT + NVL → Changes query output.
- UPDATE → Changes actual table data.

---

ERROR 12: Confusing COALESCE with concatenation

Incorrect understanding:

Thinking COALESCE combines FIRST_NAME, MIDDLE_NAME and LAST_NAME.

Example:

SELECT COALESCE(
    FIRST_NAME,
    MIDDLE_NAME,
    LAST_NAME
)
FROM EMPLOYEE;

Actual behaviour:

It returns only the first non-NULL value.

It does not combine the names.

Correct query to combine names:

SELECT
    COALESCE(FIRST_NAME, '') || ' ' ||
    COALESCE(MIDDLE_NAME, '') || ' ' ||
    COALESCE(LAST_NAME, '') AS FULL_NAME
FROM EMPLOYEE;

---

ERROR 13: Using incompatible CASE result data types

Potentially incorrect query:

SELECT
    CASE
        WHEN SALARY IS NULL THEN 'No Salary'
        ELSE SALARY
    END
FROM EMPLOYEE;

Problem:

One result is VARCHAR and the other is NUMBER. Snowflake needs compatible result types.

Correct query:

SELECT
    CASE
        WHEN SALARY IS NULL THEN 'No Salary'
        ELSE TO_VARCHAR(SALARY)
    END AS SALARY_STATUS
FROM EMPLOYEE;

Now both results are VARCHAR.

---

ERROR 14: Forgetting quotes around string values

Incorrect query:

SELECT NVL(NAME, NA)
FROM EMPLOYEE;

Problem:

NA is interpreted as an identifier, not a string literal.

Correct query:

SELECT NVL(NAME, 'NA')
FROM EMPLOYEE;

Remember:

- String values → Single quotes.
- Column names → No quotes normally.
- Numeric values → No quotes normally.

---

ERROR 15: Confusing NULL with empty string

Example:

SELECT
    NULL IS NULL,
    '' IS NULL,
    'NULL' IS NULL;

Results:

Expression| Result
NULL IS NULL| TRUE
'' IS NULL| FALSE
'NULL' IS NULL| FALSE

In Snowflake, an empty string and the string 'NULL' are different from actual SQL NULL.

---

ERROR 16: Forgetting DECODE's special NULL matching

Incorrect assumption:

Thinking DECODE(NULL, NULL, 'YES') returns NULL because NULL = NULL is UNKNOWN.

Correct query:

SELECT DECODE(NULL, NULL, 'YES', 'NO');

Output:

YES

Why?

DECODE has special NULL matching behaviour.

Two NULL values match inside DECODE.

This is different from a normal equality comparison.

---

ERROR 17: Repeatedly executing UPDATE on SERVICE_CODE

Query:

UPDATE SERVICE_TABLE
SET SERVICE_CODE =
    CASE
        WHEN SERVICE_CODE IS NULL THEN '1'
        ELSE SERVICE_CODE || '|1'
    END;

Problem:

If you execute this repeatedly:

First execution:

3 → 3|1

Second execution:

3|1 → 3|1|1

Third execution:

3|1|1 → 3|1|1|1

Solution:

Execute only once for the intended transformation, or add a suitable condition to prevent already-processed rows from being changed again.

---

34. COMMON MISTAKES — QUICK REVISION TABLE

No.| Common mistake| Correct approach
1| COLUMN = NULL| COLUMN IS NULL
2| COLUMN <> NULL| COLUMN IS NOT NULL
3| NVL with 3 arguments| Use COALESCE
4| Confusing NVL2 with NVL| Understand NVL2 argument order
5| Incompatible replacement types| Use explicit conversion
6| SALARY = NULL inside CASE| SALARY IS NULL
7| Simple CASE WHEN NULL| Use searched CASE
8| Forgetting ELSE| Add ELSE when needed
9| CONCAT with NULL| Use COALESCE
10| UPDATE without WHERE| Add appropriate WHERE
11| Thinking NVL updates table| Use UPDATE for permanent changes
12| Thinking COALESCE concatenates| Use
13| Incompatible CASE results| Convert to compatible types
14| Missing quotes around strings| Use single quotes
15| Treating empty string as NULL| Understand the difference
16| Assuming normal NULL equality in DECODE| Remember special NULL matching
17| Running UPDATE repeatedly| Prevent repeated transformations

---

35. ERROR-BASED INTERVIEW QUESTIONS

Try answering these without looking at the solutions.

Q1. Why does WHERE SALARY = NULL return no NULL records?

Q2. What happens if we execute UPDATE EMPLOYEE SET SALARY = 0 without WHERE?

Q3. Why does CONCAT('A', NULL, 'B') return NULL in Snowflake?

Q4. Why does NVL(NULL, 10, 20) produce an error?

Q5. Why should we use TO_VARCHAR when displaying No Phone for a numeric PHONE column?

Q6. Why does CASE WHEN SALARY = NULL fail to identify NULL records?

Q7. What happens if CASE has no ELSE and no WHEN condition matches?

Q8. Does COALESCE(FIRST_NAME, MIDDLE_NAME, LAST_NAME) combine all names?

Q9. Does SELECT NVL(SALARY, 0) permanently update the table?

Q10. Why does DECODE(NULL, NULL, 'YES', 'NO') return YES?

Q11. What is the difference between NULL and an empty string in Snowflake?

Q12. What happens if we execute the SERVICE_CODE UPDATE multiple times?

---

36. FINAL ERROR-CHECKING CHECKLIST

Before executing a NULL-related SQL query, ask yourself:

- [ ] Am I using IS NULL instead of = NULL?
- [ ] Am I using IS NOT NULL instead of <> NULL?
- [ ] Am I passing the correct number of arguments?
- [ ] Are the data types compatible?
- [ ] Am I using searched CASE for NULL conditions?
- [ ] Have I included ELSE when a default output is required?
- [ ] Am I handling NULL before concatenation?
- [ ] Am I using single quotes for string values?
- [ ] Have I included the correct WHERE condition in UPDATE?
- [ ] Do I want to change the displayed output or permanently update the table?
- [ ] Have I verified the output after executing UPDATE?
- [ ] Am I accidentally repeating an UPDATE transformation?

FINAL RULE: Don't just memorise the correct SQL query. Understand why the incorrect query fails. That is how you become good at SQL debugging and real-time interview problem solving.

END OF COMMON ERRORS AND MISTAKES — NULL HANDLING


# END OF NULL HANDLING — SNOWFLAKE SQL

**Learning rule:** Understand the concept → Learn the syntax → Execute examples → Predict outputs → Solve exercises independently.

Do not move to the next topic until you can handle NULL values without looking at these notes.
