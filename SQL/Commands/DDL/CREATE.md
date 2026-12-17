

# CREATE Statement

## 1. Introduction

The CREATE statement is used to create database objects such as databases, schemas and tables.

## 2. Syntax

```sql
CREATE TABLE table_name (
    column1 datatype,
    column2 datatype
);
```

## 3. Example

```sql
CREATE TABLE EMPLOYEES (
    EMP_ID NUMBER,
    EMP_NAME VARCHAR(100),
    SALARY NUMBER
);
```

## 4. Explanation

| Keyword | Purpose |
|---|---|
| CREATE TABLE | Creates a new table |
| EMPLOYEES | Table name |
| EMP_ID | Column name |
| NUMBER | Data type |
| VARCHAR(100) | Text data type |

## 5. Real-Time Example

Create an employee table to store employee details.

```sql
INSERT INTO EMPLOYEES
VALUES (101, 'Rahul', 45000);
```

## 6. Interview Questions

1. What is the CREATE statement?
2. What is the difference between CREATE and ALTER?
3. Can we create a table without specifying columns?

## 7. Practice Task

Create a table named STUDENTS with:

- STUDENT_ID
- STUDENT_NAME
- COURSE
- MARKS

## 8. Quick Revision

- CREATE is a DDL command.
- CREATE TABLE creates a new table.
- Each column must have a data type.
