this is documentation for SQL

# creating a DATABASE

```sql
CREATE DATABASE <name>
```

# use database

```sql
USE <name>
```

# Creating tables

```sql
CREATE TABLE <table_name> (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    gender ENUM('Male', 'Female', 'Other'),
    date_of_birth DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## constraints

# **SQL Constraints in MySQL**

Constraints are rules applied to database columns to enforce data integrity. Here's a list of all major SQL constraints supported in MySQL:

---

## **1. PRIMARY KEY**

-   Uniquely identifies each row in a table.
-   Cannot be `NULL`.
-   A table can have only one primary key (can be single or composite).

### **Example:**

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    username VARCHAR(50)
);
```

---

## **2. FOREIGN KEY**

-   Ensures referential integrity between two tables.
-   Links a column in one table to the primary key of another.

### **Example:**

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    user_id INT,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

---

## **3. UNIQUE**

-   Ensures all values in a column are unique.
-   Unlike `PRIMARY KEY`, it allows `NULL` values (but only one `NULL` if the column is `UNIQUE`).

### **Example:**

```sql
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE
);
```

---

## **4. NOT NULL**

-   Ensures a column cannot have `NULL` values.

### **Example:**

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL
);
```

---

## **5. CHECK**

-   Ensures that values in a column meet a specified condition.
-   MySQL 8.0+ enforces `CHECK` constraints (older versions parsed but ignored them).

### **Example:**

```sql
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    price DECIMAL(10,2) CHECK (price > 0),
    stock INT CHECK (stock >= 0)
);
```

---

## **6. DEFAULT**

-   Sets a default value for a column if no value is specified.

### **Example:**

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    order_date DATE DEFAULT CURRENT_DATE
);
```

---

## **7. AUTO_INCREMENT (MySQL-Specific)**

-   Automatically increments a numeric column (usually `INT`) when a new row is inserted.
-   Used with `PRIMARY KEY`.

### **Example:**

```sql
CREATE TABLE customers (
    customer_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50)
);
```

---

## **8. INDEX (Not a Constraint but Related)**

-   Improves query performance by speeding up data retrieval.
-   Can be applied to one or multiple columns.

### **Example:**

```sql
CREATE INDEX idx_username ON users(username);
```

---

## **9. ENUM (MySQL-Specific)**

-   Restricts a column to predefined values.

### **Example:**

```sql
CREATE TABLE shirts (
    shirt_id INT PRIMARY KEY,
    size ENUM('Small', 'Medium', 'Large')
);
```

---

## **10. Composite Constraints**

-   Constraints can be applied to multiple columns.

### **Example (Composite PRIMARY KEY):**

```sql
CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT,
    PRIMARY KEY (order_id, product_id)
);
```

### **Example (Composite UNIQUE):**

```sql
CREATE TABLE user_logins (
    user_id INT,
    login_time DATETIME,
    UNIQUE (user_id, login_time)
);
```

---

## **Summary Table of Constraints**

| Constraint       | Description                          | Example                                          |
| ---------------- | ------------------------------------ | ------------------------------------------------ |
| `PRIMARY KEY`    | Uniquely identifies a row            | `id INT PRIMARY KEY`                             |
| `FOREIGN KEY`    | Links to another table's primary key | `FOREIGN KEY (user_id) REFERENCES users(id)`     |
| `UNIQUE`         | Ensures all values are unique        | `email VARCHAR(100) UNIQUE`                      |
| `NOT NULL`       | Prevents `NULL` values               | `name VARCHAR(50) NOT NULL`                      |
| `CHECK`          | Validates data against a condition   | `age INT CHECK (age >= 18)`                      |
| `DEFAULT`        | Sets a default value                 | `created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP` |
| `AUTO_INCREMENT` | Auto-increments numeric IDs          | `id INT AUTO_INCREMENT PRIMARY KEY`              |
| `INDEX`          | Improves query speed                 | `CREATE INDEX idx_name ON users(name)`           |
| `ENUM`           | Restricts to predefined values       | `status ENUM('Active', 'Inactive')`              |

---

### **When to Use Which Constraint?**

-   Use **`PRIMARY KEY`** for unique row identification.
-   Use **`FOREIGN KEY`** for table relationships.
-   Use **`UNIQUE`** for columns like emails/usernames.
-   Use **`NOT NULL`** for mandatory fields.
-   Use **`CHECK`** for custom validation rules.
-   Use **`DEFAULT`** for automatic default values.
-   Use **`AUTO_INCREMENT`** for auto-generated IDs.

# selecting

```sql
SELECT * FROM users
```

## SELECT constraints:

| **Constraint/Clause**               | **Description**                                                         | **Example**                                                                                            |
| ----------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **WHERE**                           | Filters rows based on a condition.                                      | `SELECT * FROM users WHERE age > 18;`                                                                  |
| **GROUP BY**                        | Groups rows by one or more columns (used with aggregate functions).     | `SELECT department, COUNT(*) FROM employees GROUP BY department;`                                      |
| **HAVING**                          | Filters groups after `GROUP BY` (unlike `WHERE`, which filters before). | `SELECT department, COUNT(*) FROM employees GROUP BY department HAVING COUNT(*) > 5;`                  |
| **ORDER BY**                        | Sorts results in ascending (`ASC`) or descending (`DESC`) order.        | `SELECT * FROM products ORDER BY price DESC;`                                                          |
| **LIMIT**                           | Restricts the number of rows returned (often used for pagination).      | `SELECT * FROM orders LIMIT 10;`                                                                       |
| **OFFSET**                          | Skips a specified number of rows (used with `LIMIT`).                   | `SELECT * FROM orders LIMIT 10 OFFSET 20;`                                                             |
| **DISTINCT**                        | Returns only unique rows (removes duplicates).                          | `SELECT DISTINCT country FROM customers;`                                                              |
| **JOIN (INNER, LEFT, RIGHT, FULL)** | Combines rows from two or more tables based on a related column.        | `SELECT users.name, orders.amount FROM users INNER JOIN orders ON users.id = orders.user_id;`          |
| **UNION**                           | Combines results of two or more `SELECT` queries (removes duplicates).  | `SELECT name FROM employees UNION SELECT name FROM contractors;`                                       |
| **UNION ALL**                       | Combines results but keeps duplicates.                                  | `SELECT name FROM employees UNION ALL SELECT name FROM contractors;`                                   |
| **EXISTS**                          | Checks if a subquery returns any rows (boolean condition).              | `SELECT * FROM customers WHERE EXISTS (SELECT 1 FROM orders WHERE orders.customer_id = customers.id);` |
| **IN**                              | Checks if a value matches any value in a list or subquery.              | `SELECT * FROM products WHERE category_id IN (1, 2, 3);`                                               |
| **BETWEEN**                         | Checks if a value is within a range (inclusive).                        | `SELECT * FROM employees WHERE salary BETWEEN 30000 AND 50000;`                                        |
| **LIKE**                            | Searches for a pattern (wildcards: `%` = any chars, `_` = single char). | `SELECT * FROM users WHERE name LIKE 'J%';`                                                            |
| **IS NULL / IS NOT NULL**           | Checks for `NULL` values.                                               | `SELECT * FROM customers WHERE phone IS NOT NULL;`                                                     |
| **WITH (CTE)**                      | Defines a temporary result set (Common Table Expression).               | `WITH top_earners AS (SELECT * FROM employees WHERE salary > 100000) SELECT * FROM top_earners;`       |

### **Notes:**

-   **`WHERE` vs `HAVING`**:
    -   `WHERE` filters **before** grouping.
    -   `HAVING` filters **after** grouping (used with `GROUP BY`).
-   **`LIMIT` + `OFFSET`** is commonly used for pagination.
-   **`JOIN` types** (`INNER`, `LEFT`, `RIGHT`, `FULL`) control how tables are merged.

# Droping database

deletes all the database contents and removes it from the server

```sql

```

# Data Types

# **SQL Data Types (MySQL) in Table Format**

Here’s a comprehensive table of all major SQL data types supported in MySQL, categorized by their purpose:

| **Category**      | **Data Type**        | **Description**                                             | **Example Usage**                   |
| ----------------- | -------------------- | ----------------------------------------------------------- | ----------------------------------- |
| **Integer Types** | `TINYINT`            | 1-byte integer (-128 to 127 or 0 to 255)                    | `age TINYINT UNSIGNED`              |
|                   | `SMALLINT`           | 2-byte integer (-32,768 to 32,767 or 0 to 65,535)           | `quantity SMALLINT`                 |
|                   | `MEDIUMINT`          | 3-byte integer (-8,388,608 to 8,388,607 or 0 to 16,777,215) | `id MEDIUMINT AUTO_INCREMENT`       |
|                   | `INT` (or `INTEGER`) | 4-byte integer (-2.1B to 2.1B or 0 to 4.2B)                 | `user_id INT PRIMARY KEY`           |
|                   | `BIGINT`             | 8-byte integer (-9.2Q to 9.2Q or 0 to 18.4Q)                | `transaction_id BIGINT`             |
| **Float Types**   | `FLOAT`              | 4-byte floating-point (approximate)                         | `price FLOAT(7,2)`                  |
|                   | `DOUBLE`             | 8-byte floating-point (higher precision)                    | `scientific_value DOUBLE(15,10)`    |
|                   | `DECIMAL(p,s)`       | Exact fixed-point number (precision `p`, scale `s`)         | `salary DECIMAL(10,2)`              |
| **String Types**  | `CHAR(n)`            | Fixed-length string (padded with spaces, max 255 chars)     | `country_code CHAR(2)`              |
|                   | `VARCHAR(n)`         | Variable-length string (max 65,535 chars)                   | `username VARCHAR(50)`              |
|                   | `TINYTEXT`           | Max 255 characters                                          | `short_desc TINYTEXT`               |
|                   | `TEXT`               | Max 65,535 characters                                       | `article_content TEXT`              |
|                   | `MEDIUMTEXT`         | Max 16.7M characters                                        | `book MEDIUMTEXT`                   |
|                   | `LONGTEXT`           | Max 4.3B characters                                         | `log_data LONGTEXT`                 |
|                   | `BINARY(n)`          | Fixed-length binary data (like `CHAR` but binary)           | `hash BINARY(32)`                   |
|                   | `VARBINARY(n)`       | Variable-length binary data (like `VARCHAR` but binary)     | `encrypted_data VARBINARY(255)`     |
| **Date/Time**     | `DATE`               | Date (YYYY-MM-DD)                                           | `birth_date DATE`                   |
|                   | `TIME`               | Time (HH:MM:SS)                                             | `meeting_time TIME`                 |
|                   | `DATETIME`           | Date + time (YYYY-MM-DD HH:MM:SS)                           | `created_at DATETIME DEFAULT NOW()` |
|                   | `TIMESTAMP`          | Unix timestamp (auto-updates on row modification)           | `last_login TIMESTAMP`              |
|                   | `YEAR`               | Year (4-digit format)                                       | `graduation_year YEAR`              |
| **Boolean**       | `BOOLEAN`/`BOOL`     | Alias for `TINYINT(1)` (0 = false, 1 = true)                | `is_active BOOLEAN DEFAULT TRUE`    |
| **Binary Data**   | `TINYBLOB`           | Binary large object (max 255B)                              | `thumbnail TINYBLOB`                |
|                   | `BLOB`               | Binary large object (max 65KB)                              | `image BLOB`                        |
|                   | `MEDIUMBLOB`         | Binary large object (max 16MB)                              | `video MEDIUMBLOB`                  |
|                   | `LONGBLOB`           | Binary large object (max 4GB)                               | `zip_file LONGBLOB`                 |
| **Special Types** | `ENUM('val1',...)`   | String with predefined values                               | `size ENUM('S','M','L')`            |
|                   | `SET('val1',...)`    | String with multiple predefined values (stored as bitmask)  | `tags SET('red','green','blue')`    |
|                   | `JSON`               | Stores JSON data (MySQL 5.7+)                               | `metadata JSON`                     |
|                   | `GEOMETRY`           | Spatial data (points, polygons, etc.)                       | `location GEOMETRY`                 |

---

### **Key Notes:**

1. **Integer Types**: Use `UNSIGNED` to disallow negative values (e.g., `INT UNSIGNED`).
2. **Decimal vs Float**:
    - `DECIMAL` is exact (for money), while `FLOAT/DOUBLE` are approximate (for scientific data).
3. **String Types**:
    - `CHAR(n)` is faster for fixed-length strings (e.g., country codes).
    - `VARCHAR(n)` saves space for variable-length strings.
4. **Date/Time**:
    - `TIMESTAMP` auto-updates and uses the server’s timezone.
    - `DATETIME` doesn’t auto-update and has a wider range.
5. **JSON (MySQL 5.7+)**: Allows querying JSON fields directly (e.g., `WHERE metadata->'$.price' > 100`).

# Alter

## swap column position

```sql
ALTER Table users MODIFY COLUMN email VARCHAR(100) AFTER id
```

## updating constraints

```sql
ALTER TABLE users add constraint unique_email unique (email)
```

# Create/Insert

```sql
-- you can use this template where you put the column name followed by values
Insert into users (name, id, email) VALUES ('bois', 2, 'bois@gmail.com')
-- otherwise you have to follow the default layout of the table
INSERT INTO users VALUES(
    1,
    "boi@gmail.com",
    "boi",
    'Male',
    '28-01-05',
    DEFAULT
)
-- you can also do multiple insertions using comma seperator
INSERT INTO users VALUES
(
    1,
    "boi@gmail.com",
    "boi",
    'Male',
    '28-01-05',
    DEFAULT
),
(
    1,
    "boi2@gmail.com",
    "boi2",
    'Male',
    '28-01-05',
    DEFAULT
),
(
    1,
    "boi3@gmail.com",
    "boi3",
    'Male',
    '28-01-05',
    DEFAULT
),...
```

> remaining values will be populated as per the table rule as per default values

# Delete

```sql
DELETE FROM users where salary < 65000
```

# Functions in SQL

### **1. String Functions**

| Function                         | Description                         | Example                                                      |
| -------------------------------- | ----------------------------------- | ------------------------------------------------------------ |
| `CONCAT()`                       | Joins strings together              | `SELECT CONCAT(first_name, ' ', last_name) AS full_name;`    |
| `SUBSTRING()` / `SUBSTR()`       | Extracts part of a string           | `SELECT SUBSTRING('MySQL', 2, 3);` → `"ySQ"`                 |
| `LENGTH()` / `CHAR_LENGTH()`     | Returns string length (bytes/chars) | `SELECT LENGTH('Hello');` → `5`                              |
| `UPPER()` / `LOWER()`            | Converts case                       | `SELECT UPPER('hello');` → `"HELLO"`                         |
| `TRIM()` / `LTRIM()` / `RTRIM()` | Removes leading/trailing spaces     | `SELECT TRIM('  MySQL  ');` → `"MySQL"`                      |
| `REPLACE()`                      | Replaces substring                  | `SELECT REPLACE('foo bar', 'foo', 'hello');` → `"hello bar"` |
| `INSTR()` / `LOCATE()`           | Finds position of substring         | `SELECT INSTR('MySQL', 'SQL');` → `3`                        |
| `LPAD()` / `RPAD()`              | Pads string to a length             | `SELECT LPAD('7', 3, '0');` → `"007"`                        |
| `REVERSE()`                      | Reverses a string                   | `SELECT REVERSE('SQL');` → `"LQS"`                           |

---

### **2. Numeric Functions**

| Function               | Description         | Example                             |
| ---------------------- | ------------------- | ----------------------------------- |
| `ROUND()`              | Rounds a number     | `SELECT ROUND(3.1415, 2);` → `3.14` |
| `CEIL()` / `CEILING()` | Rounds up           | `SELECT CEIL(3.2);` → `4`           |
| `FLOOR()`              | Rounds down         | `SELECT FLOOR(3.9);` → `3`          |
| `ABS()`                | Absolute value      | `SELECT ABS(-5);` → `5`             |
| `POW()` / `POWER()`    | Raises to power     | `SELECT POW(2, 3);` → `8`           |
| `SQRT()`               | Square root         | `SELECT SQRT(16);` → `4`            |
| `MOD()`                | Remainder           | `SELECT MOD(10, 3);` → `1`          |
| `RAND()`               | Random number (0-1) | `SELECT RAND();` → `0.1234...`      |

---

### **3. Date & Time Functions**

| Function                        | Description              | Example                                                |
| ------------------------------- | ------------------------ | ------------------------------------------------------ |
| `NOW()` / `CURRENT_TIMESTAMP()` | Current datetime         | `SELECT NOW();` → `2024-05-20 14:30:00`                |
| `CURDATE()` / `CURRENT_DATE()`  | Current date             | `SELECT CURDATE();` → `2024-05-20`                     |
| `CURTIME()` / `CURRENT_TIME()`  | Current time             | `SELECT CURTIME();` → `14:30:00`                       |
| `DATE()`                        | Extracts date part       | `SELECT DATE('2024-05-20 14:30:00');` → `2024-05-20`   |
| `TIME()`                        | Extracts time part       | `SELECT TIME('2024-05-20 14:30:00');` → `14:30:00`     |
| `DATEDIFF()`                    | Difference between dates | `SELECT DATEDIFF('2024-12-31', '2024-05-20');` → `225` |
| `DATE_ADD()` / `DATE_SUB()`     | Adds/subtracts time      | `SELECT DATE_ADD(NOW(), INTERVAL 1 DAY);`              |
| `DAY()` / `MONTH()` / `YEAR()`  | Extracts date parts      | `SELECT MONTH('2024-05-20');` → `5`                    |
| `DAYNAME()` / `MONTHNAME()`     | Gets name of day/month   | `SELECT DAYNAME('2024-05-20');` → `"Monday"`           |

---

### **4. Aggregate Functions**

| Function          | Description                 | Example                                     |
| ----------------- | --------------------------- | ------------------------------------------- |
| `COUNT()`         | Counts rows                 | `SELECT COUNT(*) FROM users;`               |
| `SUM()`           | Sums values                 | `SELECT SUM(salary) FROM employees;`        |
| `AVG()`           | Averages values             | `SELECT AVG(price) FROM products;`          |
| `MIN()` / `MAX()` | Finds min/max               | `SELECT MAX(age) FROM customers;`           |
| `GROUP_CONCAT()`  | Concatenates grouped values | `SELECT GROUP_CONCAT(name) FROM employees;` |

---

### **5. Conditional Functions**

| Function     | Description                  | Example                                                    |
| ------------ | ---------------------------- | ---------------------------------------------------------- |
| `IF()`       | Ternary-like condition       | `SELECT IF(score > 50, 'Pass', 'Fail');`                   |
| `CASE WHEN`  | Switch-case logic            | `SELECT CASE WHEN age < 18 THEN 'Minor' ELSE 'Adult' END;` |
| `COALESCE()` | Returns first non-NULL value | `SELECT COALESCE(NULL, 'default');` → `"default"`          |
| `NULLIF()`   | Returns NULL if equal        | `SELECT NULLIF(5, 5);` → `NULL`                            |

---

### **6. JSON Functions (MySQL 5.7+)**

| Function         | Description         | Example                                                        |
| ---------------- | ------------------- | -------------------------------------------------------------- |
| `JSON_EXTRACT()` | Gets JSON value     | `SELECT JSON_EXTRACT('{"name":"John"}', '$.name');` → `"John"` |
| `JSON_OBJECT()`  | Creates JSON object | `SELECT JSON_OBJECT('id', 1, 'name', 'Alice');`                |
| `JSON_ARRAY()`   | Creates JSON array  | `SELECT JSON_ARRAY(1, 2, 3);`                                  |

---

### **7. Advanced Functions**

| Function                                  | Description                  | Example                                                                          |
| ----------------------------------------- | ---------------------------- | -------------------------------------------------------------------------------- |
| `WITH ROLLUP`                             | Adds subtotals in `GROUP BY` | `SELECT department, SUM(salary) FROM employees GROUP BY department WITH ROLLUP;` |
| `WINDOW FUNCTIONS` (e.g., `ROW_NUMBER()`) | Rank/partition rows          | `SELECT ROW_NUMBER() OVER (ORDER BY salary DESC) FROM employees;`                |

---

### **Key Notes:**

-   **String/Num/Date**: Used for data manipulation.
-   **Aggregate**: Requires `GROUP BY` for non-trivial use.
-   **Conditional**: Handles logic like `IF-ELSE`.
-   **JSON**: For modern MySQL versions.

# Commits in SQL

-   By default, MySQL operates in AutoCommit mode. This means that every SQL statement is treated as a transaction and is committed automatically. However, for more control over when changes are saved, you can turn AutoCommit off and manage transactions manually.

## disabling auto commit

```sql
SET autocommit = 0;
```

## Commit

```sql
COMMIT
--as simple as that
```

## RollBack

ROLLBACK — Revert Changes to the Last Safe Point

```sql
ROLLBACK
--as simple as that
```

# Foreign key

# Join

# Self Join

-   both tables are same

# Views

-   instead of making queries repeatedly you can make one
-   view changes when ref data changes
-   write view name as then the query to make a view
-   you can drop a view

# index

# subqueries

# group by

# Stored procedure

A stored procedure is a saved SQL block that can be executed later. It's useful when you want to encapsulate logic that can be reused multiple times — like queries, updates, or conditional operations.

# Like Keyword

# The `LIKE` Keyword in SQL

The `LIKE` keyword in SQL is used in a WHERE clause to search for a specified pattern in a column. It's commonly used with wildcard characters to perform pattern matching rather than exact matches.

## Basic Syntax

```sql
SELECT column1, column2, ...
FROM table_name
WHERE columnN LIKE pattern;
```

## Wildcard Characters

1. **Percent (`%`)**: Matches any sequence of characters (including zero characters)

    - `'a%'` finds values that start with "a"
    - `'%a'` finds values that end with "a"
    - `'%a%'` finds values that have "a" anywhere

2. **Underscore (`_`)**: Matches exactly one character
    - `'_r%'` finds values that have "r" as the second character
    - `'a__%'` finds values that start with "a" and are at least 3 characters long

## Examples

```sql
-- Find all customers with names starting with 'A'
SELECT * FROM Customers
WHERE CustomerName LIKE 'A%';

-- Find all products with 'apple' anywhere in the name
SELECT * FROM Products
WHERE ProductName LIKE '%apple%';

-- Find all employees with last names exactly 5 characters long
SELECT * FROM Employees
WHERE LastName LIKE '_____';
```

## ESCAPE Clause

To search for literal wildcard characters, use the ESCAPE clause:

```sql
-- Find values containing '_'
SELECT * FROM Products
WHERE ProductName LIKE '%\_%' ESCAPE '\';
```

## Performance Considerations

-   LIKE operations, especially with leading wildcards (`%value`), can be slow on large tables
-   Some databases support full-text search as a more efficient alternative for complex pattern matching
